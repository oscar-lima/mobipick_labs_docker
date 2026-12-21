# mobipick_labs

All images derive from FROM ozkrelo/mobipick:noetic-v1.1

noetic (NOTE: this image is in dockerhub)
- original image from brean with no changes

noetic-v1.1

- install mir pkgs from apt

noetic-v2.0

- rebuild image in June 2026, no other changes

v2.0 rebuilt 2026-12-21 (same tag)

- the ROS apt source is packages.ros.org (official ROS key) instead of snapshots.ros.org/noetic/final,
  which answers 403 Forbidden (seen 2026-12-21); apt-get update and rosdep work again in the container
- the October image stays on Docker Hub as noetic-v2.0-hub-2026-10-03
