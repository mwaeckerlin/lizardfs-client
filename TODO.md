# Open Tasks

One line per task, newest on top: date, status, who asked. An entry is removed when the task is implemented, entered in [FEATURES.md](FEATURES.md), tested green and entered in [TESTS.md](TESTS.md).

## Maintainer orders

- 2026-10-30, open, decision of Marc: base image `ubuntu:20.04` (no newer release carries LizardFS), not headless, runs as root with `SYS_ADMIN`, `/dev/fuse` and AppArmor unconfined, amd64 only
