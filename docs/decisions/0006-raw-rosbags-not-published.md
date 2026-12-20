# 0006. Raw rosbag data is not published

- Status: accepted
- Date: 2026-12-20
- Proposed by: Claude Code
- Accepted by: the owner, in a Claude Code session on 2026-12-20

## Context

`experiments/` has 153 rosbag folders that keep only their `metadata.yaml`. `.gitignore` excludes `*.db3`, so the recorded data never reached the repository. The owner's PC holds 254 recordings: 92 MB from the odometry tests and the six explorations, and 8.5 GB from the SLAM mapping runs. The owner wants the repository to let others replicate the work, which means running the tests again, not reanalyzing the thesis recordings.

## Decision

- The `.db3` files stay out of the repository and out of releases. `.gitignore` keeps excluding them.
- Each `metadata.yaml` stays, as a record of what the recording held: topics, message counts and duration.
- The results the thesis cites stay in the repository: CSV, PNG and TEX files, and the maps.
- `experiments/README.md` says so and names the scripts that record new rosbags: the `run_*.sh` of each odometry test, `scripts/launch/launch_mapeo_all.sh` and `scripts/launch/launch_sim_all.sh`.

## Alternatives considered

- The 92 MB of odometry and exploration rosbags in Git LFS, kept out of normal clones as the CAD files are.
- The 8.5 GB of SLAM rosbags as zipped release assets, in parts under 2 GB each.

## Consequences

- From a clone, the `analizar_*.py` scripts run on new recordings, not on the thesis recordings.
- The thesis recordings exist only on the owner's PC.
- To undo it, publish the rosbags with one of the alternatives and update `experiments/README.md`.
