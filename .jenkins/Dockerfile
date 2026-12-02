# Jenkins nightly build image. Keep the SDK packages in step with compileSdk and AGP.
FROM eclipse-temurin:17-jdk-noble

ARG CMDLINE_TOOLS=commandlinetools-linux-17093898_latest.zip
ENV ANDROID_HOME=/opt/android-sdk
ENV ANDROID_SDK_ROOT=/opt/android-sdk
ENV PATH=/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:$PATH

# wget: used by scripts/setup.sh.
RUN apt-get update \
    && apt-get install -y --no-install-recommends git unzip wget \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p "$ANDROID_HOME/cmdline-tools" \
    && wget -q "https://dl.google.com/android/repository/${CMDLINE_TOOLS}" -O /tmp/cmdline-tools.zip \
    && unzip -q /tmp/cmdline-tools.zip -d /tmp/cmdline-tools \
    && mv /tmp/cmdline-tools/cmdline-tools "$ANDROID_HOME/cmdline-tools/latest" \
    && rm -rf /tmp/cmdline-tools /tmp/cmdline-tools.zip

# Writable, so AGP can add SDK packages as the agent's user. Same layer, so the SDK isn't stored twice.
RUN yes | sdkmanager --licenses > /dev/null \
    && sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;36.0.0" \
    && chmod -R a+w "$ANDROID_HOME"
