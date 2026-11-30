# mwaeckerlin/lizardfs-client architecture

| Entry | Value |
| --- | --- |
| Subject | Image `mwaeckerlin/lizardfs-client`, its mount and copy jobs and its build |
| Reader | Administrator, developer |
| Basis | Source, [FEATURES.md](FEATURES.md) and [TESTS.md](TESTS.md) of this repository |
| Date | 2026-10-30 |

## 1. Introduction and Goals

The image mounts an existing installation of the [distributed file system software](#distributed-file-system) and copies its data to another file system, for the migration away from it.

### 1.1 Requirements overview

The image mounts the file system through [FUSE](#fuse) (F1) and copies with `rsync` (F2). Master, folder and mount options (F4) and the list of copy jobs (F5) are environment variables with the former values as defaults. The image is published for amd64 only (F3).

### 1.2 Quality goals

| Priority | Goal | Meaning here |
| --- | --- | --- |
| 1 | Data safety | A job that fails does not stop the jobs after it; no job runs when the mount fails |
| 2 | Safe input | A setting that is no host, no absolute path or no plain argument stops the container before anything is mounted |
| 3 | Compatibility | Without settings the image mounts and copies exactly as before |

### 1.3 Stakeholders

| Role | Expectation |
| --- | --- |
| Administrator | Names the master, the folder and the jobs, mounts the target file system into the container |
| Developer | Changes the image and runs `npm test` |

## 2. Architecture Constraints

The constraints come from the client software and from the image family.

### 2.1 Technical constraints

Only the release 20.04 of the [operating system distribution](#os-distribution) carries the client `lfsmount`; its newer releases carry none. The image is therefore built `FROM ubuntu:20.04`, keeps `bash` for its scripts, and runs as `root` with `/dev/fuse`, `SYS_ADMIN` and AppArmor unconfined, which [FUSE](#fuse) needs. Each of these departs from the rules of the family; the decision is open in [TODO.md](TODO.md).

### 2.2 Organisational constraints

The rules of the image family apply to every image of this repository: `master` is the only branch, a version number is never written into a Dockerfile, a setting of the operator is an environment variable with a default, and every image is built and published by the reusable workflow `docker-image.yml` of `mwaeckerlin/scratch`.

## 3. Context and Scope

The image is one container between the old and the new file system.

### 3.1 Business context

![Business context](architecture-context.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml architecture-context
left to right direction
actor "Administrator" as admin
package "mwaeckerlin" {
  component "mwaeckerlin/lizardfs-client" as client
}
package "Old storage" {
  node "[[#distributed-file-system Master and chunk servers]]" as lfs
}
package "New storage" {
  database "Target file system on /srv" as target
}
admin --> client : LFS_*, SYNC_JOBS
client --> lfs : mount on /mnt
client --> target : rsync
@enduml
```

</details>

### 3.2 Technical context

| Interface | Protocol or form | Direction | Features |
| --- | --- | --- | --- |
| Master | protocol of the client, host `LFS_MASTER` | out | F1, F4 |
| `/dev/fuse` | [FUSE](#fuse) device of the host | in and out | F1 |
| `/mnt` | the mounted file system | in | F1, F2 |
| `/srv` or another mount | the target file system | out | F2, F5 |
| Environment at start | `LFS_MASTER`, `LFS_SUBFOLDER`, `LFS_MOUNT_OPTIONS`, `SYNC_JOBS` | in | F4, F5 |

## 4. Solution Strategy

- `lizardfs-mount` validates master, folder and options and runs `lfsmount -o rw,mfsmaster=…,mfssubfolder=…,<options> /mnt`.
- `lizardfs-sync`, the default command, validates every job, mounts with `lizardfs-mount` and runs one `rsync` per job without a shell in between, so no argument is expanded.

## 5. Building Block View

The building blocks are the programs of the image.

### 5.1 Whitebox of the image

![Building blocks](architecture-building-blocks.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml architecture-building-blocks
package "mwaeckerlin" {
  package "Image" {
    component "lizardfs-sync" as sync
    component "lizardfs-mount" as mount
  }
}
package "Operating system distribution" {
  component "[[#distributed-file-system lfsmount]]" as lfsmount
  component "[[#os-distribution rsync]]" as rsync
}
sync --> mount : mount first
mount --> lfsmount : exec
sync --> rsync : one call per job
@enduml
```

</details>

| Block | Responsibility | Source |
| --- | --- | --- |
| `lizardfs-sync` | Validates the jobs, mounts, runs the jobs, exits with the status of the last | `bin/lizardfs-sync` |
| `lizardfs-mount` | Validates the mount settings and mounts on `/mnt` | `bin/lizardfs-mount` |
| `lfsmount`, `rsync` | Mount the file system, copy the files | packages of the [operating system distribution](#os-distribution) |

## 6. Runtime View

The run below is the one the e2e tests walk.

### 6.1 Copy run

1. `lizardfs-sync` splits `SYNC_JOBS` at `;` and line breaks and refuses an argument with a character outside its list.
2. `lizardfs-mount` mounts the folder of the master on `/mnt`; on failure the container ends with the error of `lfsmount`.
3. Each job runs as one `rsync` call; the container ends with the status of the last job.

## 7. Deployment View

The image is built and published by the workflow of the family and runs as one container per copy run.

### 7.1 Build and publication

A push to `master`, a manual start and the hourly check start `.github/workflows/docker.yml`, which calls the reusable workflow `docker-image.yml` of `mwaeckerlin/scratch`. The workflow builds every image of the compose file on one runner of the [source hosting and CI](#source-hosting) per architecture, amd64, runs `npm test` there, pushes the tested image under an architecture tag to the [container registry](#container-registry) and then joins the architectures under the tags `latest`, `YYYYMMDD`, `<version>` and `<version>-YYYYMMDD`, the version read from `package.json`. The hourly check builds only when a parent image or a download changed, or when the published image is a week old. Only amd64 is built: the master of the release 20.04 crashes on arm64, so an arm64 client has nothing to be tested against. The compose file names the image `mwaeckerlin/lizardfs-client:mrw-privat`, so the workflow publishes the tags of `mrw-privat`.

![Build and publication](architecture-deployment.svg)

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml architecture-deployment
left to right direction
package "mwaeckerlin" {
  artifact "Dockerfile\ndocker-compose.yml" as src
  component "docker-image.yml\nof mwaeckerlin/scratch" as wf
}
package "Source hosting and CI" {
  node "[[#source-hosting runner amd64]]" as amd64
}
package "Container registry" {
  artifact "[[#container-registry mwaeckerlin/lizardfs-client]]\nlatest, <version>, YYYYMMDD" as img
}
src --> wf : push to master,\nhourly check
wf --> amd64 : build, npm test
amd64 --> img : latest-amd64
@enduml
```

</details>

### 7.2 Operation

| Element | Value |
| --- | --- |
| Port | none |
| Devices and rights | `/dev/fuse`, `SYS_ADMIN`, AppArmor unconfined |
| Volumes | the target file system, for example the host path `/srv` |
| User | `root` |
| Network | the network on which the master and the chunk servers are reachable |
| Secret | none |

## 8. Cross-cutting Concepts

The concepts below apply to every building block.

### 8.1 Security

Every setting is validated before anything is mounted, and a job reaches `rsync` without a shell, so a value cannot run a command (F4, F5). The rights the container needs for [FUSE](#fuse) are the price of the mount.

### 8.2 Tests

`npm test` runs the docs contract, the image contract, which replaces `lfsmount` and `rsync` by programs that print their command line, and the e2e suite with a master and a chunk server of the release 20.04 in `tests/e2e/`. [TESTS.md](TESTS.md) lists every test with its feature.

## 9. Architecture Decisions

The decisions below shape the image.

### 9.1 Release 20.04

The client exists only in the release 20.04 of the [operating system distribution](#os-distribution), so the image stays on it for as long as data is migrated.

### 9.2 Defaults of the former command

The defaults of `SYNC_JOBS` and of the mount reproduce the command line of the image before the settings existed, so a deployment without settings runs as before.

## 10. Quality Requirements

The scenarios below are measured by the tests named.

### 10.1 Quality scenarios

| Scenario | Expected result | Test |
| --- | --- | --- |
| No setting | mount and the five jobs as before, byte for byte | `tests/image-contract.sh` › default_mount_and_sync_jobs |
| A job with `$(id)` | the container stops before the mount | `tests/image-contract.sh` › invalid_sync_jobs_refused |
| A configured master and job | the file of the first run lands in the target | `tests/run-e2e.sh` › configured_subfolder_and_sync_job_copy_out |

## 11. Risks and Technical Debt

The items below are open in [TODO.md](TODO.md).

### 11.1 Branch

The settings of F4 and F5 stand on the branch `mrw-privat`; `master`, which the workflow builds, carries version 1.0.1 without them.

### 11.2 End of support

The release 20.04 of the operating system distribution receives no more updates from its standard support, and the client has no successor in it.

## 12. Glossary

The terms of this document and the providers of its external dependencies.

### 12.1 Terms

| Term | Meaning |
| --- | --- |
| <a id="fuse"></a>FUSE | Filesystem in Userspace, the kernel interface through which `lfsmount` provides its mount |

### 12.2 Logical designations

The external dependencies stand under their function in this document; the table names who provides them.

| Logical designation | Description | Company in the UK | Company in Switzerland |
| --- | --- | --- | --- |
| <a id="source-hosting"></a>Source hosting and CI | Holds the git repository and runs the workflow on its runners for amd64 and arm64 | GitHub, Inc. | GitHub, Inc. |
| <a id="container-registry"></a>Container registry | Serves the published images and the parent images a build pulls | Docker, Inc. | Docker, Inc. |
| <a id="distributed-file-system"></a>Distributed file system software | LizardFS master, chunk servers and the client `lfsmount` | Skytechnology, part of Seagate Technology | Skytechnology, part of Seagate Technology |
| <a id="os-distribution"></a>Operating system distribution | The release 20.04 with the packages `lizardfs-client` and `rsync` | Canonical Group Limited | Canonical Group Limited |
