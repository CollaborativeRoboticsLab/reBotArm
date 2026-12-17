FROM ros:jazzy

# Add vscode user with same UID and GID as your host system
# (modified from https://code.visualstudio.com/remote/advancedcontainers/add-nonroot-user#_creating-a-nonroot-user)
# ubuntu now has a 1000 user ubuntu
ARG USERNAME=ubuntu
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN apt-get update && apt-get upgrade -y \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update && apt-get install --no-install-recommends -y \
    sudo \
    git \
    iproute2 \
    python3-colcon-common-extensions \
    python3-pip \
    ros-${ROS_DISTRO}-joint-state-publisher-gui \
    ros-${ROS_DISTRO}-robot-state-publisher \
    ros-${ROS_DISTRO}-rviz2 \
    ros-${ROS_DISTRO}-xacro \
    ros-${ROS_DISTRO}-moveit \
    ros-${ROS_DISTRO}-moveit-configs-utils \
    ros-${ROS_DISTRO}-ros2-control \
    ros-${ROS_DISTRO}-ros2-controllers \
    ros-${ROS_DISTRO}-rosbridge-server \
    ros-${ROS_DISTRO}-tf-transformations \
    && rm -rf /var/lib/apt/lists/*

RUN python3 -m pip install --break-system-packages --no-cache-dir --ignore-installed 'numpy>=2,<3' \
    && python3 -m pip install --break-system-packages --no-cache-dir --ignore-installed \
    'numpy>=2,<3' 'mujoco==3.10.0' 'cadquery==2.5.2' scipy fastmcp \
    'pin>=3.9.0' 'motorbridge==0.6.1' 'meshcat>=0.3.2' 'matplotlib>=3.10.0' \
    'transforms3d>=0.4.2'

RUN echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Switch from root to user
USER $USERNAME

# Rosdep update
RUN rosdep update

# Source the ROS setup file
RUN echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> ~/.bashrc

# make sure folders exist
WORKDIR /home/$USERNAME/colcon_ws/src

# Clone additional repositories
RUN git clone https://github.com/CollaborativeRoboticsLab/reBotArm-monitor.git
RUN git clone https://github.com/CollaborativeRoboticsLab/grasping.git
RUN git clone https://github.com/CollaborativeRoboticsLab/grasping_rebotarm.git
RUN git clone https://github.com/CollaborativeRoboticsLab/Star-Arm-102.git
RUN git clone https://github.com/CollaborativeRoboticsLab/lerobot.git