# snreg-deploy

Everything for installing and running SNReg: the server (systemd, Docker Compose, Helm, Ansible, Terraform) and the zero-touch installer ISO that enrolls new devices on first boot. The `.deb`/`.rpm` package is the main path; the rest is optional.

SNReg is a self-hosted IT operations platform for Linux fleets: identity, device management, assets and ticketing on one data model, shipped as one Rust server binary plus PostgreSQL. The full set of repositories is listed in [snreg-docs](https://github.com/SNReg/snreg-docs).

## Quick start (Docker Compose)

```sh
cd compose
cp .env.example .env            # set POSTGRES_PASSWORD and SNREG_PUBLIC_URL
mkdir -p snreg && cp /path/to/tls.crt /path/to/tls.key snreg/
docker compose up -d
docker compose logs init        # the first admin's password, shown once
```

Use a real certificate before you enroll devices: agents pin the one in place when they enroll. Optional notification email: set the `SNREG_SMTP_*` variables listed in `.env.example`. The [self-hosting guide](https://github.com/SNReg/snreg-docs/blob/main/self-hosting/index.md) covers every install path and setting.

## What's here

| Path | What | Test |
|---|---|---|
| `systemd/` | `snreg-server.service` (shipped in the server's `.deb`/`.rpm`) | `systemd/test.sh <server .deb>` |
| `compose/` | server + `postgres:16`, a one-shot `init` | `compose/test.sh [image]` |
| `helm/snreg/` | hosted tier, external PostgreSQL | `helm/test.sh <image>` (kind) |
| `terraform/` | `snreg-hetzner`, `snreg-aws` | `terraform validate` in CI |
| `ansible/` | roles `snreg_server`, `snreg_agent` | `ansible/test.sh <server .deb> <agent .deb>` |
| `iso/` | `snreg-iso`, the zero-touch installer ISO builder | `iso/test.sh <distro>` (DM-1, QEMU) |

`.github/workflows/ci.yml` runs the static checks on every PR. `e2e.yml` runs everything above
nightly once `SNREG_READ_TOKEN` and the `SNREG_E2E=true` variable are set (ADR 0010).

## License

Apache-2.0, see `LICENSE`.
