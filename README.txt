BUILD THE TUNEBOX APK (needs Ubuntu 22.04 or WSL2 Ubuntu; Buildozer does not run on plain Windows)

1. sudo apt update
   sudo apt install -y git zip unzip openjdk-17-jdk python3-pip autoconf libtool pkg-config zlib1g-dev libncurses5-dev libncursesw5-dev libtinfo5 cmake libffi-dev libssl-dev
2. pip install --user --upgrade buildozer cython
   (add ~/.local/bin to PATH if "buildozer" is not found)
3. Unzip this folder, then:  cd tunebox-apk
4. buildozer android debug      (first build takes 20-40 minutes and downloads a few GB)
5. The APK is in the bin/ folder. Copy it to your phone and install it (allow "unknown sources").
   Or with the phone on USB debugging:  buildozer android deploy run

NOTES
- Rebuild now and then: yt-dlp is bundled at build time and YouTube changes often.
- YouTube needs a JavaScript runtime (Deno, Node...) that an Android app does not have, so YouTube
  search, play and download may fail or be missing formats. The other sources and your ID/library work.
- No ffmpeg on Android: the MP3 options give the original audio file instead.
- Downloads go to Download/Tunebox on the phone; saved progress stays inside the app.
