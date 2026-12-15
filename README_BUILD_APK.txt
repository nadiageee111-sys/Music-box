BUILD TUNEBOX APK USING GITHUB ACTIONS (NO TERMUX / NO LINUX PC REQUIRED)

1. Extract this ZIP on your phone or computer.
2. Create a GitHub repository and upload the contents of the tunebox-apk folder
   (including the hidden .github folder) to the repository's main branch.
3. Open the repository on GitHub and select Actions.
4. Select "Build Tunebox APK" and press "Run workflow" (if it did not start
   automatically after the upload).
5. Wait for the workflow to finish. Open the completed workflow run.
6. Under Artifacts, download "Tunebox-Android-APK". Extract it to get the APK.
7. Transfer the APK to your Android phone and install it. Allow installation
   from that source if Android asks.

The first build can take a while because Android build tools and dependencies
must be downloaded. The build runs on GitHub's Ubuntu 22.04 runner.

IMPORTANT APP LIMITATIONS
- YouTube extraction may be limited because Android builds do not include a
  JavaScript runtime by default; YouTube may require one for some formats.
- The app's MP3 options may save the source audio format rather than convert
  to MP3 if FFmpeg is unavailable on Android.
- Downloads are configured for Download/Tunebox.

If the build fails, open the workflow run and share the failed step's log.
