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

See the Actions runs for the raw output. Summary of the first run is
recorded in the commit history / release notes of this repo once
measured.
