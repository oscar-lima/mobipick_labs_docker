# This Dockerfile implements the provided natural language steps in dockerfile_prompt.txt,
# manual editing is not recommended.
FROM ozkrelo/mobipick_labs:noetic-v2.0

# Install interactive shells, editors, VCS, directory tree printer, syntax highlighter, and locate
ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y \
    ipython3 \
    vim \
    nano \
    git-core \
    tree \
    python3-pygments \
    python3-pip

# python is python3
RUN update-alternatives --install /usr/bin/python python /usr/bin/python3 1

# Global install of pre-commit into /usr/local/bin and verify
RUN python3 -m pip install --no-cache-dir --upgrade pip pre-commit==3.5.0 && pre-commit --version

# Fetch helper scripts into $HOME and enable them from the root user's bash profile
RUN set -eux; \
    cd "$HOME"; \
    git clone https://github.com/oscar-lima/mobipick_labs_scripts.git scripts; \
    printf '\n# personal config starts here\nsource $HOME/scripts/permanent.sh\n' \
      >> /root/.bashrc; \
    install -d "$HOME/scripts/personal_config"; \
    cp -a "$HOME/scripts/others/personal_config_example/." \
      "$HOME/scripts/personal_config/"

# Bring the workspace's mir_robot up to date with its upstream noetic branch, which now
# holds the path follower critic, and rebuild the catkin workspace
RUN set -eux; \
    cd /root/catkin_ws/src/mir_robot; \
    git fetch origin noetic; \
    git checkout noetic; \
    git merge --ff-only FETCH_HEAD; \
    git log -1 --format='mir_robot %H %ci'; \
    cd /root/catkin_ws; \
    catkin build
