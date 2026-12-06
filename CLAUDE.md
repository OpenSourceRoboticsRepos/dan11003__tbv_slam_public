# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

TBV Radar SLAM (Adolfsson et al., RA-L 2023, "Trust but Verify Loop Candidates"): 2D spinning-radar SLAM =
CFEAR radar odometry + loop-candidate generation (Scan Context + odometry-bounded candidates) + loop
**verification** with a logistic-regression classifier over (odometry bounds, Scan-Context similarity,
CorAl alignment quality) + Ceres pose-graph optimisation. Trained classifier coefficients are shipped in
`tbv_slam/model_parameters/` (`tbv_model_8.txt` = TBV SLAM-8 from the paper); nothing needs training to run.

ROS 1 Noetic catkin workspace with five packages (the repo itself goes into `tbv_ws/src/`):

```
cfear_radarodometry/      CFEAR radar odometry (CFAR filtering, oriented surface points, keyframe submap registration, Ceres)
coral_alignment_quality/  CorAl alignment-quality introspection; embeds Python via pybind11 (sklearn.linear_model / metrics)
place_recognition_radar/  Scan Context for radar, loop-closure evaluation (python/LoopClosureEval.py)
radar_kitti_benchmark/    package "kitti-odom-eval": python/eval_odom.py -> KITTI drift (%, deg/100m), ATE, RPE -> result.txt
tbv_slam/                 SLAM: src/tbv_slam/{tbv_slam,loopclosure,posegraph,ceresoptimizer}.cpp
                          executables: odometry_training_node (bag -> CFEAR odometry -> est/simple_graph.sgh, gt/),
                                       tbv_slam_offline (graph -> loop closure + optimisation, used for paper numbers),
                                       tbv_slam_online (odometry + loops in parallel threads; README "quick demo", less accurate)
                          script/<dataset>/... shell drivers, script/pars/*.csv parameter files, python/eval.py job runner
evaluation/               1_baseline.py (Tab. I/II), 2_plot_trajectory.py (Fig. 5/6), 3_loop_closure.py (Fig. 4);
                          evaluation/data/oxford_all_tbv_model_8 = the authors' results for the 8 Oxford sequences
```

## Data layout

`$BAG_LOCATION/oxford-eval-sequences/<SEQ>/radar/<SEQ>.bag` (processed Oxford Radar RobotCar bags, public Google
Drive folder `1uATfrAe-KHlz29e-Ul8qUbUKwPxBFIhP`; 2019-01-10-12-32-52 is file id `11Tvjbl9edo9dlJFm_PWezegivrx9xodd`,
13 GB, downloadable with `gdown` without login). Outputs go to `$BAG_LOCATION/TBV_Eval/`:
`oxford/<SEQ>/{est,gt,pars.txt}` (CFEAR odometry + graph) and `oxford_tbv_model_8_<date>/job_0/...` (SLAM result),
plus `*_slam_eval.csv`, `*_odometry_eval.csv`, `*_loops_eval.csv`.

## Pipeline (paper-faithful "advanced usage")

```
roscd tbv_slam/script/oxford/training && ./precompute_odometry_oxford   # CFEAR-3 odometry only (odometry_training_node) + eval_odom.py
roscd tbv_slam/script/oxford/tbv_eval && ./run_eval_oxford_tbv8.sh       # TBV SLAM-8 (run_eval.sh -p par_oxford_tbv_8.csv -> tbv_slam_offline) on the precomputed graph
python3 evaluation/1_baseline.py --full_path True --dir $BAG_LOCATION/TBV_Eval/oxford_tbv_model_8_<date>
```
The scripts start rviz via `roslaunch ... vis.launch &` and need a running roscore.

## Docker (replication)

- Upstream: `tbv_slam/docker/Dockerfile` (ros:noetic-perception + Ceres 2.1.0 from ceres-solver.org, which now 404s;
  workspace is built at run time in a bind mount). Left untouched.
- `docker/Dockerfile.demo`: same stack, Ceres 2.1.0 from the GitHub tag tarball, pinned py3.8 pip versions,
  builds the workspace in the image (`catkin build -j3`, Release).
- `docker/run_demo.sh` (default CMD): starts roscore on port from `ROS_MASTER_URI` (11537), shims `roslaunch`
  to a no-op (headless), runs `precompute_odometry_oxford` then `run_eval_oxford_tbv8.sh`, `1_baseline.py`,
  `2_plot_trajectory.py`, then prints TBV SLAM-8 vs CFEAR-3 drift/ATE next to the paper numbers and
  `[demo] RESULT: PASS|FAIL`. `REUSE_ODOM=1` skips the odometry step if the graph already exists.

```
docker build --progress=plain -f docker/Dockerfile.demo -t osrr/dan11003__tbv_slam_public:demo .
docker run --rm --name osrr_tbv -e ROS_DOMAIN_ID=237 -e ROS_MASTER_URI=http://localhost:11537 \
  -v $BAG_LOCATION:/BAG_LOCATION osrr/dan11003__tbv_slam_public:demo
```
CPU only; no GPU code in the repo. ~4 min odometry (~45 Hz) + ~2.5 min SLAM on this host.
Note: par_oxford_tbv_8.csv labels the method "TBV SLAM-6" but loads tbv_model_8.txt (TBV SLAM-8).

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/dan11003__tbv_slam_public:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/dan11003__tbv_slam_public:demo osrr/dan11003__tbv_slam_public:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
