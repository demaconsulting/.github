# Security Policy

This policy applies to every public repository in the
[DEMA Consulting](https://github.com/demaconsulting) organization that does not define its own.

## Reporting a Vulnerability

Report vulnerabilities **privately** using GitHub private vulnerability reporting. Open the repository's **Security**
tab, select **Report a vulnerability**, and complete the form. Private vulnerability reporting is enabled in every
public repository.

**Never report a vulnerability in a public issue, discussion, or pull request.**

Please include as much of the following as you can:

- The affected project and version.
- A description of the vulnerability and its potential impact.
- Steps to reproduce the issue, or a proof of concept.
- Any known workarounds or mitigations.
- Your environment, such as the operating system and .NET version.

## What to Expect

We handle reports as follows:

1. We acknowledge the report as soon as practical.
2. We assess the report and may ask you for more information.
3. If the issue is confirmed, we develop a fix and release it in a new version.
4. We publish a GitHub security advisory describing the issue and the fixed version, and credit the reporter if they
   wish.

We do not commit to fixed response times; we work to resolve confirmed vulnerabilities as soon as practical.

## Supported Versions

Only the latest release of each project receives security fixes. Earlier versions are not patched; upgrade to the
latest release. See [SUPPORT.md](SUPPORT.md) for the full support policy.

## Supply Chain

Packages are published to [nuget.org](https://www.nuget.org). Packages built from this organization's source
code embed an SPDX software bill of materials (SBOM) at `_manifest/spdx_2.2/manifest.spdx.json`.
