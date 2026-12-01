- 2026-12-01 **1.0.5**
    - Test runners use private image tags and ownership-checked stacks, preserve foreign resources and report cleanup failures. Helper-user checks reject root overrides; master and chunk fixtures run as lizardfs while the client retains the permissions required for real FUSE mounts.
    - Filesystem history links directly to the releases that renamed SaunaFS and its executables.
    - The introduction explains why the build retains Ubuntu 20.04 for its client package.

- 2026-12-01 **1.0.4**
    - Documentation explains migration settings, destination deletion and required host access, and updates the reference from SaunaFS to LeilFS

- 2026-11-30 **1.0.3**
    - The architecture of the image is described in `ARCHITECTURE.md`, with diagrams of its context, its building blocks and its publication
    - The image of `master` carries the settings of 1.0.2: until now they stood on a side branch, and the published image stayed at 1.0.1

- 2026-10-22 **1.0.2**
    - The LizardFS master, the mounted folder and the mount options are set at container start, with today's mount as the default
    - The rsync jobs the container runs are set at container start; without a setting it runs the same five jobs as before
    - A setting that cannot be used stops the container before anything is mounted, with a message that names it
    - The configured mount is one command inside an interactive container

- 2026-10-02 **1.0.1**
    - Published for amd64 only: the LizardFS master of Ubuntu 20.04 crashes on arm64, so no arm64 image can be tested against a LizardFS

- 2026-10-02 **1.0.0**
    - The LizardFS client and rsync on Ubuntu 20.04, to mount an existing LizardFS and copy its data to another file system
    - Published for amd64 and arm64, built and published automatically on every change and every week
    - Tested on every build against a real LizardFS: mount, write, read back, and copy out with rsync
