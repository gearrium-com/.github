# Security Policy

Gearrium Community is distributed as a self-hosted container image
(`ghcr.io/gearrium-com/gearrium-community-distroless`) plus the packaging in
[this organization](https://github.com/gearrium-com).

## Supported versions

| Version | Supported |
|---|---|
| latest release | ✅ |
| previous minor | ⚠️ best effort |
| older | ❌ |

## Reporting a vulnerability

Use the **"Report a vulnerability"** form on the repository's *Security* tab
(private disclosure), or open a draft under Discussions only if the issue is
already publicly known.

Please do **not** file public issues for vulnerabilities.

We aim to acknowledge within 5 business days and ship a fix in the next image
release when feasible. Self-hosters are responsible for their deployment
network boundaries (see the packaging repo's hardening notes).
