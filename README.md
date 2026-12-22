# SLAM From Scratch / 从零学习 SLAM

## Milestone 1 — Occupancy grid mapping

An educational Python implementation of 2D log-odds occupancy mapping. It integrates synthetic range rays given **known poses**; it does not yet estimate pose, close loops or implement full SLAM.

```bash
python mapping.py
python -m unittest -v
```

The demo prints a small map using `#` (occupied), `.` (free), and `?` (unknown).

### Method

1. Ray endpoints are given in integer grid coordinates.
2. Bresenham traversal marks cells along each ray as free.
3. The final cell is occupied when the ray has a hit.
4. Log odds are accumulated and clamped to avoid unbounded confidence.

### Roadmap / 学习路线

- [x] Basic occupancy mapping from known poses
- [ ] Coordinate transforms and scan projection
- [ ] Scan matching / ICP on simulated data
- [ ] Pose estimation and evaluation
- [ ] ROS 2 and real LiDAR recordings

AI-assisted educational starter; real sensor results have not been collected.
