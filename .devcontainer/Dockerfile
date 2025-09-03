FROM mcr.microsoft.com/devcontainers/universal:2

# Install necessary dependencies
RUN sudo apt-get update && sudo apt-get install -y --no-install-recommends \
    openjdk-11-jdk \
    wget \
    unzip \
    libncurses5 \
    libncursesw5 \
    && sudo rm -rf /var/lib/apt/lists/*

# Set environment variables
ENV ANDROID_SDK_ROOT="/opt/android-sdk"
ENV PATH="$PATH:${ANDROID_SDK_ROOT}/cmdline-tools/latest/bin:${ANDROID_SDK_ROOT}/platform-tools"

# Download and install Android command-line tools
RUN sudo mkdir -p ${ANDROID_SDK_ROOT}/cmdline-tools && \
    sudo wget -q https://dl.google.com/android/repository/commandlinetools-linux-8512546_latest.zip -O /tmp/cmdline-tools.zip && \
    sudo unzip /tmp/cmdline-tools.zip -d ${ANDROID_SDK_ROOT}/cmdline-tools && \
    sudo mv ${ANDROID_SDK_ROOT}/cmdline-tools/cmdline-tools ${ANDROID_SDK_ROOT}/cmdline-tools/latest && \
    rm /tmp/cmdline-tools.zip

# Accept SDK licenses
RUN yes | sudo sdkmanager --licenses

# Install platform-tools, build-tools, and a platform
RUN sudo sdkmanager "platform-tools" "build-tools;33.0.2" "platforms;android-33"

# Set user to vscode
USER vscode
