# Dev log
A few lines per session: what I tried, what broke, what's next.
Choices worth finding later start with "Decision:" (grep for it).

## 2026-12-14
- Set up WSL2 Ubuntu 24.04 and ROS 2 Jazzy. Created the repo.
- Decision: ROS 2 Jazzy on Ubuntu 24.04 (WSL2). Jazzy has the apt packages for mujoco_ros2_control and matches the Track B study; Ubuntu 26.04 and ROS 2 Lyrical are too new for this stack.
- Decision: C++ for everything robot-side; Python only in training/. Python environment is a plain venv, not conda, to avoid clashing with ROS 2's system Python.
