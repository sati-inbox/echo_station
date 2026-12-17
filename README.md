# Echo Station

A 3D first-person sound-stealth mystery. The creatures hunt by noise. ECHO, the station AI, is guiding you out, but not everything it says is true.

## Get the APK
1. Create a GitHub repository and upload everything in this folder (keep the `.github` folder and `www/three.min.js`).
2. Open the **Actions** tab and wait for "Build Android APK" to finish (or run it with "Run workflow").
3. Download the **echo-station-apk** artifact, unzip it, and install `app-debug.apk`. The game runs in landscape.

## Test on desktop
Open `www/index.html` in a browser. WASD move (Shift run, Ctrl sneak), arrow keys or mouse-drag to look, Space fire, E use, F noisemaker.

## Replace the icon
Swap the PNGs in `assets/` (1024x1024) and push again.

## Release build (signed APK + AAB for Play Store)
1. Make a keystore once (keep it safe, you need the same one for every update):
   `keytool -genkeypair -v -keystore release.keystore -alias echo -keyalg RSA -keysize 2048 -validity 10000`
2. Convert it to text: `base64 -w0 release.keystore` (macOS: `base64 -i release.keystore`).
3. In the repo go to Settings > Secrets and variables > Actions and add 4 secrets:
   `KEYSTORE_BASE64` (the text from step 2), `KEYSTORE_PASSWORD`, `KEY_ALIAS` (echo), `KEY_PASSWORD`.
4. Release: `git tag v1.0.0 && git push origin v1.0.0` (or Actions > Release > Run workflow).
5. Download the .apk (install on phones) and .aab (upload to Google Play) from the Release page or the workflow artifacts.

## Credits
Echo Station was created by **Rakshit Sati**.
