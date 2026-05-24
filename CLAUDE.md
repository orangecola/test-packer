# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo builds a "FileSpin AMI" — an Ubuntu 20.04 (Focal) AWS EBS-backed AMI — using HashiCorp Packer with Ansible as the provisioner. There is no application code; the entire repo is infrastructure-as-code that produces a configured base image.

## Commands

All commands run from the repo root.

```bash
# Validate the Packer template syntax (fast, no AWS calls)
packer validate --syntax-only image.pkr.hcl

# Download/install the required Packer plugins (amazon)
packer init image.pkr.hcl

# Build the AMI (requires AWS credentials in env: AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY)
packer build image.pkr.hcl
```

The build target region is hard-coded to `ap-southeast-1` in `image.pkr.hcl` (note: the GitHub Actions workflow exports `AWS_DEFAULT_REGION=us-east-1`, but the Packer source block overrides this).

Ansible is invoked by Packer's `ansible` provisioner, so you don't run `ansible-playbook` directly. Both Packer and Ansible must be installed locally (the CI workflow installs them via `apt`).

## Architecture

Three files form the pipeline; changes typically touch one of them:

1. **`image.pkr.hcl`** — Packer template. Defines:
   - A single `amazon-ebs.ubuntu` source that filters for the latest Ubuntu Focal 20.04 AMI from Canonical (owner `099720109477`) on a `t2.micro`.
   - A `build` block that runs Ansible playbooks against the booted instance. Only `pre_setup.yaml` is active; `setup_ubuntu.yaml` is intentionally commented out.
   - Output AMI name: `FileSpin AMI {{timestamp}}`.

2. **`ubuntu/pre_setup.yaml`** — Bootstrap playbook. Enables the `universe` apt repo and installs `python2` so subsequent Ansible runs have a Python interpreter. This is the only playbook currently wired into the build.

3. **`ubuntu/setup_ubuntu.yaml`** — Full provisioning playbook (currently disabled in `image.pkr.hcl`). Installs the application's runtime dependencies (Python 3.9, imagemagick, graphicsmagick, libheif, cockpit, chrony, etc.), creates the `nginx` user, lays out `/nidhinova/filespin/` and `/mnt/uploads/` directories, configures Amazon Time Sync via chrony, prefers IPv4 in `gai.conf`, and installs cron jobs for log/temp/thumb cleanup. To produce a fully-provisioned image, uncomment the second `provisioner "ansible"` block in `image.pkr.hcl`.

4. **`.github/workflows/packer.yml`** — CI. Runs on every push: validates the template, installs Packer + Ansible, runs `packer init`, then `packer build`. AWS credentials come from repo secrets.

## Conventions

- Playbooks target `hosts: default` and run as `user: ubuntu` with `become: True` — this matches how Packer's Ansible provisioner sets up the inventory; don't change the host name.
- When adding system packages, prefer extending the `with_items` list inside the existing `apt` task in `setup_ubuntu.yaml` rather than creating new tasks.
- Commented-out lines in the playbooks (e.g. `#- ntp`, downgrade pins) are intentional historical context — leave them unless the user asks to clean up.
- The build is region-pinned to `ap-southeast-1`; if you change the region, also update the `source_ami_filter` owner/AMI name pattern if needed (Canonical's owner ID is global, so usually only the `region` line needs editing).
