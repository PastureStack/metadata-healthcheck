# Metadata Healthcheck

Linux runtime **`v0.3.23`** includes Ubuntu 26.04 HAProxy `3.2.25-0ubuntu0.26.04.2` for [USN-8972-1](https://ubuntu.com/security/notices/USN-8972-1) and Ubuntu's Perl base fix for [CVE-2026-82560](https://ubuntu.com/security/CVE-2026-82560). The build bootstraps with the fixed APT packages from [USN-8996-1](https://ubuntu.com/security/notices/USN-8996-1). It also includes the CA package update from [USN-9001-1](https://ubuntu.com/security/notices/USN-9001-1) and includes the official Ubuntu glibc 2.43-2ubuntu2.7 replacement from [USN-9065-1](https://ubuntu.com/security/notices/USN-9065-1).

The final image installs Canonical's Ubuntu 26.04 package `libbrotli1 1.2.0-3ubuntu0.1` from the signed `20261107T200000Z` security snapshot for [USN-8956-1](https://ubuntu.com/security/notices/USN-8956-1).

The image retains bundle manifests, source inputs and installation receipts under `/usr/share/pasturestack/security/ubuntu-backports/`.

Metadata Healthcheck is a node-side agent that converts metadata healthcheck declarations into HAProxy probes and reports stable state changes to a compatible control API.

PastureStack is an independent community effort to preserve, audit, and modernize the Rancher 1.6 ecosystem. It is not affiliated with or endorsed by Rancher Labs or SUSE.

**Upstream:** [`rancher/healthcheck`](https://github.com/rancher/healthcheck). This GitHub fork retains the upstream Git history, authorship, dates, and license notices unchanged; PastureStack maintenance is consolidated into one commit after the preserved upstream boundary.

## Runtime contract

The default metadata endpoint is the control plane's link-local endpoint, `http://169.254.169.250/2015-12-19`. This avoids depending on a deployment-specific DNS alias during system-stack upgrades. Override it with `--metadata-url` only when the compatible metadata service is exposed elsewhere.

Control API reporting requires:

- `PLATFORM_URL`
- `PLATFORM_ACCESS_KEY`
- `PLATFORM_SECRET_KEY`

The agent reads `/services`, `/containers`, `/self/host`, and the long-polling `/version` endpoint. It creates `serviceEvents` with `healthcheckUuid`, `reportedHealth`, and `externalTimestamp` fields.

The release container runs the agent and its private HAProxy process. It does not require a Docker socket or additional Linux capabilities, but it currently runs as root inside the container so it can validate, install, and reload HAProxy configuration before HAProxy drops privileges.

For managed system stacks, the container includes a narrow compatibility adapter for the per-instance credential names emitted by the compatible control plane. Operators should continue to configure `PLATFORM_*`; explicit neutral values take precedence. TCP 42 is used only as an un-published container readiness endpoint for the system-stack health monitor.

Routine startup, configuration, monitoring, and state-change messages are
written to standard output. Metadata, HAProxy, and control API failures are
written to standard error so log viewers can distinguish operational
information from actionable errors.

```sh
docker run --rm \
  --network platform-system \
  -e PLATFORM_URL=https://control.example \
  -e PLATFORM_ACCESS_KEY=replace-me \
  -e PLATFORM_SECRET_KEY=replace-me \
  ghcr.io/pasturestack/metadata-healthcheck:v0.3.23 \
  --metadata-url http://169.254.169.250/2015-12-19
```

Use scoped runtime credentials and route the link-local metadata address only inside the managed host network. Do not place credentials in an image, Compose file committed to Git, or command history.

## Local checks

```sh
make test
make validate
make build
IMAGE=ghcr.io/pasturestack/metadata-healthcheck:v0.3.23 make integration
```

The integration target verifies the HAProxy process and Unix socket, metadata long polling, authenticated service-event reporting, and the container argument contract on an isolated Docker network.

## Security

Do not use production credentials for development. See [SECURITY.md](SECURITY.md) for reporting guidance and [COMPATIBILITY.md](COMPATIBILITY.md) for the preserved protocol boundary.

## License and provenance

This project is distributed under the Apache License 2.0. See [LICENSE](LICENSE), [ORIGIN.md](ORIGIN.md), and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Security micro-updates are constrained by `security/ubuntu-security-packages.lock` to the signed Ubuntu 26.04 snapshot of 2026-10-23; the general package snapshot remains unchanged. Builds record the resulting package versions in `/usr/share/pasturestack/ubuntu-security-packages.tsv`. Existing runtime and firewall contracts are unchanged.

The runtime consumes Ubuntu 26.04 signed Kerberos security packages
`1.22.1-2ubuntu4.3` (USN-9202-1). Only installed packages are upgraded;
service arguments, network ownership and persistent data contracts are unchanged.
