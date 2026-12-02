- 2026-12-01 **1.0.9**
    - `npm test` no longer builds the product image before its checks, which build their own private test image; the extra build resolved the parent images again and could build the whole image a second time in the pipeline

- 2026-12-01 **1.0.8**
    - E2E cleanup now finishes despite further INT or TERM signals, retaining the original result and checkout lock until removal ends. Controlled runner and image-check cases cover both signals; the runner's lock probe waits for the final removal after the build.

- 2026-12-01 **1.0.7**
    - Image-check cleanup now finishes despite a second interruption, retaining its original status and checkout lock until removal completes.
    - Interrupted image checks clean up their private client tag while retaining the interruption status. The test register covers exact image references, the retained lock during cleanup, foreign-tag preservation and INT interruption checks.

- 2026-12-01 **1.0.6**
    - Test cleanup also verifies ownership of idle volumes and networks. Resources without matching ownership are retained and make the test run fail.
    - The test guide distinguishes declared container users from runtime checks and documents failed-command controls even when their output looks correct.

- 2026-12-01 **1.0.5**
    - A push cancels the earlier automatic pipeline of its branch; runs started by a person retain their own group. Generated build files stay outside version control.
    - Image checks reject failed inspections and commands even when they print the expected output.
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
