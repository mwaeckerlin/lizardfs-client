# Tests

Register of all tests, sorted by the [FEATURES.md](FEATURES.md) number each test covers. `npm test` builds the private images needed by its image and E2E checks. The guard `tests/docs-contract.sh` fails when a feature has no test entry here or a test carries a skip marker.

## Image contract

The configuration tests run `lizardfs-sync` with `lfsmount` and `rsync` replaced by programs that print the command line they receive, and compare it with the expected one.

- **F1** `tests/image-contract.sh` › lfsmount_installed.
- **F2** `tests/image-contract.sh` › rsync_installed.
- **F4, F5** `tests/image-contract.sh` › default_command_runs_lizardfs_sync: the image starts `lizardfs-sync` when no command is given.
- **F4, F5** `tests/stack-ownership.sh` › failed_inspect_with_cmd_output_fails_the_default_command_case and failed_run_with_expected_output_fails_the_effective_case: a failed image inspection or container command fails the actual contract even when its output matches the expected command.
- **F4, F5** `tests/image-contract.sh` › default_mount_and_sync_jobs: without configuration the mount and the five rsync jobs are byte for byte the command lines the image ran before they became configurable.
- **F4, F5** `tests/image-contract.sh` › configured_mount_and_sync_jobs: a set master, subfolder, mount options and two jobs (with extra spaces, a trailing `;` and an `--exclude=*.log` pattern) reach `lfsmount` and `rsync` exactly.
- **F4, F5** `tests/image-contract.sh` › empty_mount_options_and_sync_jobs: empty mount options mount with master and subfolder alone, and an empty job list runs no rsync.
- **F4** `tests/image-contract.sh` › invalid_lfs_master_refused, empty_lfs_master_refused, invalid_lfs_subfolder_refused, invalid_lfs_mount_options_refused: a master with a comma, an empty master, a relative subfolder and options with a space stop the container with a non-zero exit and the variable's name, before `lfsmount` runs.
- **F5** `tests/image-contract.sh` › invalid_sync_jobs_refused: a job carrying `$(id)` stops the container with a non-zero exit and the variable's name, before `lfsmount` runs.

## Docs contract

- **F4, F5** `tests/docs-contract.sh` › every_variable_documented: every variable the Dockerfile sets has a row in the configuration table of the README.

## End-to-end

`npm run test:e2e` starts `tests/e2e/docker-compose.yml`: a LizardFS master and a chunk server from the LizardFS packages of Ubuntu 20.04 on an internal network, and the client image with `/dev/fuse` and `SYS_ADMIN`, as the README starts it.

- **F1** `tests/run-e2e.sh` › lfsmount_mounts_lizardfs, file_written_and_read_back: the client mounts the file system, writes a file and reads it back.
- **F2** `tests/run-e2e.sh` › rsync_copies_out_of_lizardfs: rsync copies the tree out of the mounted file system, and the copy holds the file.
- **F4, F5** `tests/run-e2e.sh` › lizardfs_sync_mounts_configured_master: `lizardfs-sync` with the master `master` of the stack, which the default `universum` would not reach, mounts and exits 0.
- **F4** `tests/run-e2e.sh` › configured_mount_options_reach_the_mount: the configured option `noexec` stands on the mount in `/proc/mounts`.
- **F4, F5** `tests/run-e2e.sh` › configured_subfolder_and_sync_job_copy_out: with the subfolder `/e2e` and one configured job from `/mnt/` to `/tmp/copy/`, the file of the first run lands directly in `/tmp/copy`.

## Workflow contract

- **F3** `tests/pipeline-contract.sh` › test_reads_built_image: no npm script named `test` or `test:*`, no pre or post script and no script they call with `npm run` builds an image, so the test step of the pipeline tests the image of its build step (regression: `npm run build` inside `test:image` built the image a second time and resolved its parent images again).
- **F3** `tests/workflow-contract.sh` of `mwaeckerlin/scratch`: the reusable workflow selects exactly the images a repository publishes; this repository calls it from `.github/workflows/docker.yml`.

## Runner contracts

These contracts check the test tools with synthetic Docker results; they do not replace the real image and E2E checks. Run them with `npm run test:ownership`.

- `tests/stack-ownership.sh` checks the actual runner and cleanup helpers with a fake Docker command. Failed container, volume or network listings, foreign owners, missing owner labels and mixed ownership leave the stack untouched. The volume/network cases include stacks with no containers and a successful cleanup control for owned resources. A held lock prevents a second invocation from changing the stack.
- `tests/stack-ownership.sh` checks that failed initial cleanup stops startup, successful cleanup preserves a successful result, failed final cleanup makes a successful run fail, and an existing failure keeps its exit status. Image lookup failure is distinct from a successful empty listing; cleanup removes only the test image tags it owns.
- `tests/image-check.sh` builds the private images passed to the image or configuration contract. The E2E runner builds its own stack images. The ownership suite checks the build/contract identity, the lock shared with the runner, successful empty image listings and failed image removal.
- `tests/stack-ownership.sh` exercises the actual image-check wrapper under TERM with `signal_during_the_{build,contract}_removes_the_tags_and_keeps_143_with_failing_{none,rm,ls}`. Failed image lookup or removal retains status 143; successful cleanup removes the private client tag. `mutant_wrapper_without_the_exit_trap_leaves_the_tags_behind` removes the trap in a temporary copy.
- `contract_gets_exactly_the_images_the_build_made` checks the private build reference received by the contract. `lock_stays_held_while_the_cleanup_removes_the_tag_and_is_free_after` checks admission during delayed cleanup and after exit. `cleanup_removes_only_the_tags_of_this_wrapper_and_leaves_a_foreign_tag` checks the selected removal references. `interrupt_during_the_{build,contract}_ends_with_130_and_removes_the_tags` exercises INT during build and contract execution.
- `tests/unprivileged-contract.sh`, run by `npm run test:unprivileged`, checks helper Dockerfiles and configured Compose user values. The ownership fixtures cover missing users, later root declarations and explicit root overrides, plus valid unprivileged controls. The master and chunk fixtures run as `lizardfs`; the client retains `/dev/fuse` and `SYS_ADMIN` for the real mount checks.

- Cleanup ignores subsequent INT and TERM signals until removal finishes. `second_term_during_the_removal_does_not_end_the_wrapper_and_the_lock_stays_held` observes a second TERM during active removal, the held checkout lock, completed removal and later lock release with exit `143`. `mutant_that_resets_int_and_term_before_the_cleanup_is_ended_by_the_second_signal` restores default signal actions in a temporary copy and demonstrates early termination.

- `second_int_during_the_removal_does_not_end_the_wrapper_and_the_lock_stays_held` exercises a second INT during image-check cleanup. Its mutant restores only INT handling and must end before removal finishes; the original TERM status remains 143.
- `second_{INT,TERM}_during_the_runner_cleanup_does_not_end_it_and_the_lock_stays_held` exercises the E2E runner's own cleanup after a TERM during its build. Both cases require completed image removal before runner exit, a held lock during the final removal, a free lock afterwards and status 143. The lock probe waits for the removal after the build. `mutant_with_the_old_stack_finish_is_ended_by_a_second_{INT,TERM}` removes the protection in a temporary copy.

Run the full regression with `npm test`; individual groups have their own package.json scripts.
