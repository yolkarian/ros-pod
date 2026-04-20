FROM ros:jazzy-ros-base-noble

ARG DEBIAN_FRONTEND=noninteractive
ARG USERNAME=ros

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV LANG=en_US.UTF-8
ENV LC_ALL=en_US.UTF-8
ENV ROS_DISTRO=jazzy

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        bash-completion \
        build-essential \
        clang-format \
        clangd \
        cmake \
        curl \
        gdb \
        git \
        locales \
        ninja-build \
        pkg-config \
        python3-colcon-common-extensions \
        python3-pip \
        python3-rosdep \
        python3-vcstool \
        ripgrep \
        sudo \
        wget \
    && locale-gen en_US en_US.UTF-8 \
    && update-locale LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

RUN if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then rosdep init; fi

RUN if ! getent group "${USERNAME}" >/dev/null; then groupadd "${USERNAME}"; fi \
    && if ! id -u "${USERNAME}" >/dev/null 2>&1; then useradd -m -s /bin/bash -g "${USERNAME}" "${USERNAME}"; fi \
    && usermod -aG sudo "${USERNAME}" \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD:ALL" >"/etc/sudoers.d/${USERNAME}" \
    && chmod 0440 "/etc/sudoers.d/${USERNAME}"

RUN cat <<'EOF' >/etc/profile.d/ros-env.sh
source /opt/ros/$ROS_DISTRO/setup.bash
_ros_overlay_dir="$PWD"
while [ "$_ros_overlay_dir" != "/" ]; do
  if [ -f "$_ros_overlay_dir/install/setup.bash" ]; then
    source "$_ros_overlay_dir/install/setup.bash"
    break
  fi
  if [ -f "$_ros_overlay_dir/devel/setup.bash" ]; then
    source "$_ros_overlay_dir/devel/setup.bash"
    break
  fi
  _ros_overlay_dir="$(dirname "$_ros_overlay_dir")"
done
unset _ros_overlay_dir
EOF

RUN chmod 0644 /etc/profile.d/ros-env.sh \
    && echo "source /etc/profile.d/ros-env.sh" >> /etc/bash.bashrc

USER ${USERNAME}
WORKDIR /workspaces
