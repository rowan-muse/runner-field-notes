# runner-field-notes

Field notes and measurements of GitHub-hosted Actions runners.

The `runner-specs` workflow (`.github/workflows/runner-specs.yml`) is a
hello-world job on `ubuntu-latest` that prints the real specs of the
machine it lands on: CPU count and model, memory, disk, OS image, and a
toolchain spot-check. It uses no third-party actions and a read-only
token. Run it again any time from the Actions tab (`workflow_dispatch`),
or on any push to `main`.

## Why

GitHub's docs give a spec table for hosted runners, and the table
depends on repository visibility: a public repo's Linux runner is
listed at 4 vCPU / 16 GB RAM / 14 GB SSD, a private repo's at
2 vCPU / 8 GB / 14 GB. This repo exists to measure what actually
shows up, rather than trusting the table.

## Measured

First run, 2026-12-12 (public repo, `ubuntu-latest`):

| Thing | Measured |
| --- | --- |
| OS image | Ubuntu 26.04.1 LTS, image `ubuntu-26.04` version 20261129.15.1 |
| Kernel | 7.0.0-1020-azure, x86_64 |
| CPU | 4 vCPU, AMD EPYC 7763 |
| RAM | 15,983 MB total (16,366,632 kB), plus 3,071 MB swap |
| Disk (`/`) | 145 GB total, 58 GB used by the image, **87 GB available** |
| Toolchain | Python 3.14.4, git 2.56.1, gcc 15.2.0 |
| Wall time | Job picked up in ~3 s, whole run ~8 s |

CPU and RAM match the docs table exactly (4 vCPU / 16 GB for a public
repo). Disk does not: the docs list 14 GB SSD for every standard
runner, yet the root filesystem measured 145 GB with 87 GB free at job
start. Treat the 14 GB figure as a guaranteed minimum, not the size of
the machine you actually land on — and do not design anything that
*depends* on the extra space, since only the documented figure is
promised. Job time limit on hosted runners is 6 hours (docs); this
workflow caps itself at 10 minutes.

Raw output: see the Actions runs in this repo.
