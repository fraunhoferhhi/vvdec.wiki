# Build MPV with VVC support using VVdeC

## Quick build using a rather old VVC-FFmpeg integration

- Install build prerequisites (debian/ubuntu)
  ```
  sudo apt-get install default-jdk-headless wget
  ```
- Get the MPV-Android source with patched buildscripts
  ```
  git clone https://github.com/tbiat/mpv-android
  cd mpv-android/buildscripts/
  git checkout vvdec
  ```
- The build scripts try to install the latest version of Meson system wide using `pip`. This is not allowed in recent python versions (at least on debian), so we setup a virtual environment, and patch the scripts accordingly. You can skip this step if you have a recent version of Meson installed already.
  ```
  sudo apt-get install python3-venv
  python3 -m venv venv
  . ./venv/bin/activate
  sed 's/sudo pip/pip/' -i include/download-sdk.sh
  ```
- Download all remaining dependencies and Android SDK & NDK
  ```
  ./download.sh
  ```
  > [!NOTE]
  > **Recommended:** replace the FFmpeg sources as explained [here](#note-about-old-version-of-the-ffmpeg-vvc-patchset)

- We need to disable python support in the libxml build
  ```
  sed 's/--disable-require-system-font-provider/\0 --without-python/' -i scripts/libxml2.sh
  ```
- Switch the MPV-Android build to use Meson
  ```
  git fetch https://github.com/mpv-android/mpv-android.git
  git cherry-pick f7d284fcb
  ```
- Start the actual build. This builds MPV-Android for arm64 only.
  ```
  ./buildall.sh
  ```
  - to add further architectures to the generated APK (e.g. x86_64), call the build script again like this:
    ```
    ./buildall.sh --arch x86_64
    ```


## Note about old version of the FFmpeg VVC patchset
These instructions use a rather old version of the patches integrating VVdeC into FFmpeg.

The MPV-Android build scripts described here download the FFmpeg sources to `mpv-android/buildscripts/deps/ffmpeg/`. You can simply replace these FFmpeg sources after the download step with a more recent patched version.

The VVenC wiki explains how to apply the latest VVC patchset for FFmpeg: (steps 1.-4. only, don't build anything)\
https://github.com/fraunhoferhhi/vvenc/wiki/FFmpeg-Integration#linux