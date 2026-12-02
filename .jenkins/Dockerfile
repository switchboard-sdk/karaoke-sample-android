# Build image for the Jenkins nightly: JDK 17 and the Android SDK packages the app builds with.
# Jenkins builds it on the Linux agent and caches it there. Keep the platform in step with
# compileSdk and the build-tools with what AGP asks for, or AGP downloads them on every run.
FROM eclipse-temurin:17-jdk-noble

ARG CMDLINE_TOOLS=commandlinetools-linux-17093898_latest.zip
ENV ANDROID_HOME=/opt/android-sdk
ENV ANDROID_SDK_ROOT=/opt/android-sdk
ENV PATH=/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:$PATH

# wget: scripts/setup.sh downloads the SDK AARs with it.
RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip wget \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p "$ANDROID_HOME/cmdline-tools" \
    && wget -q "https://dl.google.com/android/repository/${CMDLINE_TOOLS}" -O /tmp/cmdline-tools.zip \
    && unzip -q /tmp/cmdline-tools.zip -d /tmp/cmdline-tools \
    && mv /tmp/cmdline-tools/cmdline-tools "$ANDROID_HOME/cmdline-tools/latest" \
    && rm -rf /tmp/cmdline-tools /tmp/cmdline-tools.zip

RUN yes | sdkmanager --licenses > /dev/null \
    && sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;36.0.0"

# Jenkins runs the container as the agent's user. Let it write here, so AGP can
# install any other SDK package it decides it needs.
RUN chmod -R a+w "$ANDROID_HOME"
