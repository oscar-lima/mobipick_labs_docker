Images derive from different base images, check details below

v1.1 (NOTE: this image is in dockerhub), derived FROM ozkrelo/mobipick_labs:noetic

- install programs: ipython3, vim, nano, git-core, tree, python3-pygments, mlocate
- customized terminal with mobipick_labs_scripts from oscar-lima
- switch to a different branch in mir_robot (from oscar-lima remote) to enable path follower critic.
  this should not be necessary if https://github.com/DFKI-NI/mir_robot/pull/146 is merged
  the purpose of this change is to enhance the robot navigation in simulation.

v1.2, derived FROM ozkrelo/mobipick:noetic-v1.1

- install program python3-pip via apt
- install precommit via pip
- update alternatives for python is python3
- now derives from an image that has mir pkgs installed from apt

v2.0

- rebuild image in June 2026, no other changes
- mir_robot: the path follower critic is merged upstream (DFKI-NI/mir_robot pull request 146,
  noetic branch), and the oscar-lima branch is gone; the image now brings the cloned upstream
  mir_robot to the tip of its noetic branch instead of switching remotes

v2.0 rebuilt 2026-12-21 (same tag)

- the ROS apt source is packages.ros.org (official ROS key) instead of snapshots.ros.org/noetic/final,
  which answers 403 Forbidden (seen 2026-12-21); apt-get update and rosdep work again in the container
- the October image stays on Docker Hub as noetic-v2.0-hub-2026-10-03
