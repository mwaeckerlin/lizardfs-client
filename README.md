# LizardFS Client

**Access an existing LizardFS cluster and copy its files to another filesystem.**

`mwaeckerlin/lizardfs-client` packages `lizardfs-client` and `rsync` on Ubuntu 20.04. Its mount and sync commands provide access to an existing cluster and support copying data to [CephFS](https://docs.ceph.com/en/latest/cephfs/) or another mounted target. Ubuntu 22.04 and later releases do not publish this client package in the [standard archive](https://launchpad.net/ubuntu/+source/lizardfs), so the build retains Ubuntu 20.04.

The accompanying article describes the existing installation: [Run a Stable LizardFS](https://marc.wäckerlin.ch/computer/run-a-stable-lizardfs).

## Operators

### Mount command

After starting the container, mount LizardFS with:

```sh
lfsmount -o rw,mfsmaster=universum,mfssubfolder=/volumes,mfsdelayedinit,nosuid,nodev,noatime,big_writes,mfschunkserverwriteto=40000,mfsioretries=120,mfschunkserverconnectreadto=20000,mfschunkserverwavereadto=5000,mfschunkservertotalreadto=20000 /mnt
```

`lizardfs-mount` runs the same command with the master, subfolder and mount options of the [configuration](#configuration), so with the defaults it mounts exactly as above:

```sh
lizardfs-mount
```

### Container startup

This example assumes CephFS is mounted at `/srv` on the host and makes it available at the same path in the container:

```sh
docker run -it --rm --name lizard --device /dev/fuse --cap-add SYS_ADMIN --security-opt apparmor:unconfined -v /srv:/srv mwaeckerlin/lizardfs-client:mrw-privat
```

Without a command, the container runs `lizardfs-sync`: it mounts the LizardFS on `/mnt` as `lizardfs-mount` does, then runs the rsync jobs of `SYNC_JOBS` one after the other. A job that fails does not stop the jobs after it, and the container exits with the status of the last job. When the mount fails, no job runs and the container exits with the error of `lfsmount`.

### Configuration

Environment variables configure the mount and sync jobs. Their defaults preserve the existing installation's host names and paths, including jobs that delete files from their destinations. Set these variables for the source cluster and target directories before using the sync command elsewhere. Values are checked before they reach `lfsmount` or `rsync`; a refused value stops the container before mounting and identifies the variable.

| Variable | Default | Meaning |
| --- | --- | --- |
| `LFS_MASTER` | `universum` | Host name or IPv4 address of the LizardFS master, passed as `mfsmaster=`. |
| `LFS_SUBFOLDER` | `/volumes` | Absolute path inside the LizardFS that becomes the root of `/mnt`, passed as `mfssubfolder=`; letters, digits and `_ . / -`. |
| `LFS_MOUNT_OPTIONS` | `mfsdelayedinit,nosuid,nodev,noatime,big_writes,mfschunkserverwriteto=40000,mfsioretries=120,mfschunkserverconnectreadto=20000,mfschunkserverwavereadto=5000,mfschunkservertotalreadto=20000` | Further `lfsmount` options, separated by commas, appended after `rw,mfsmaster=…,mfssubfolder=…`; empty adds none. |
| `SYNC_JOBS` | the five jobs below | The rsync jobs of `lizardfs-sync`, separated by `;` or line breaks; each job is the argument list of one `rsync` call, separated by spaces. Empty runs no job, so the container only mounts. |

The default of `SYNC_JOBS`, one job per line:

```text
-avP --delete-after /srv/keller/ /srv/ceph/cloud/
-avP --delete-after --exclude=data/nextcloud.log /mnt/mrw-cloud/ /srv/ceph/lizardfs/mrw-cloud/
-avP --append-verify --inplace --delete-after /mnt/mrw-cloud/data/nextcloud.log /srv/ceph/lizardfs/mrw-cloud/data/nextcloud.log
-avP --delete-after /mnt/boar-mrw-sh/ /srv/ceph/lizardfs/boar-mrw-sh/
-avP --delete-after /mnt/boar-data/ /srv/ceph/lizardfs/boar-data/
```

The arguments of a job reach `rsync` without a shell: there is no quoting, no variable and no globbing by a shell, so a path cannot contain a space. An argument may carry letters, digits and `_ . / = , : + @ % ~ * ? [ ] -`; a pattern such as `--exclude=*.log` reaches rsync as it stands. Another LizardFS and other jobs:

```sh
docker run --rm --device /dev/fuse --cap-add SYS_ADMIN --security-opt apparmor:unconfined -v /srv:/srv -e LFS_MASTER=lfs-master -e LFS_SUBFOLDER=/ -e "SYNC_JOBS=-avP --delete-after /mnt/projects/ /srv/projects/; -avP /mnt/archive/ /srv/archive/" mwaeckerlin/lizardfs-client:mrw-privat
```

### Interactive access

Build the image locally:

```sh
npm run build
```

The repository's Compose service opens an interactive shell:

```sh
docker compose run --rm lizardfs-client bash
```

Alternatively, using `docker run` directly:

```sh
docker run -it --rm --name lizard --device /dev/fuse --cap-add SYS_ADMIN --security-opt apparmor:unconfined -v /srv:/srv mwaeckerlin/lizardfs-client:mrw-privat bash
```

Inside the container, run `lizardfs-mount`, then use `rsync` to copy files to the mounted target.

### Host access

The mount examples require `/dev/fuse`, `SYS_ADMIN` and an unconfined AppArmor profile. These grant the container additional host access for mounting; the shared `/srv` path also permits writes to host storage. Run this migration tool on the host and storage selected for the transfer.

## Development

```bash
npm test
```

`npm test` runs the docs contract (every variable has a row in the configuration table), the image contract (the LizardFS client and rsync are installed, the default command line and the configured one, and the refusal of invalid values), and the end-to-end test in [tests/e2e](tests/e2e): a LizardFS master and chunk server from the Ubuntu 20.04 packages, and the image, which mounts the file system, writes and reads a file, copies it out with rsync, and then mounts and copies through `lizardfs-sync` with a configured master, subfolder, mount options and job. All features are listed in [FEATURES.md](FEATURES.md), all tests in [TESTS.md](TESTS.md). The image is published for `linux/amd64` only: the LizardFS master of Ubuntu 20.04 crashes with a segmentation fault on arm64, and no newer Ubuntu or Debian release carries LizardFS, so an arm64 client cannot be tested. It is published by the reusable workflow of [mwaeckerlin/scratch](https://github.com/mwaeckerlin/scratch#publishing-on-docker-hub).

The building blocks, the runs and the deployment are described in [ARCHITECTURE.md](ARCHITECTURE.md).

## Filesystem projects

[LizardFS](https://github.com/lizardfs/lizardfs) is an open-source distributed filesystem derived from [MooseFS](https://moosefs.com/). This image provides its existing client and does not migrate filesystem metadata or replace the cluster servers.

[LeilFS](https://github.com/leil-io/leilfs) is maintained by Leil. The [5.9.0 release](https://github.com/leil-io/leilfs/releases/tag/v5.9.0) records its change of name from SaunaFS; [5.10.0](https://github.com/leil-io/leilfs/releases/tag/v5.10.0) describes the executable names changing from `saunafs-*` and `sfs*` to `leil-*`. Compatibility with an existing LizardFS installation requires a separate migration assessment.

CephFS is the recommended migration target for this project. Mount the CephFS destination on the host and configure `SYNC_JOBS` to copy the required files there. The [CephFS documentation](https://docs.ceph.com/en/latest/cephfs/) covers destination setup and operation.
