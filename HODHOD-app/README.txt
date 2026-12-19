HODHOD - Android project (Capacitor)

Game code:           www/index.html
Build APK in cloud:  .github/workflows/build.yml  (GitHub Actions)
Build on your PC:    npm install ; npx cap sync android ; npx cap open android

After editing www/index.html run:  npx cap sync android
Ads: set ADS.enabled = true in www/index.html and replace the test ids
(AdMob app id in android/app/src/main/AndroidManifest.xml, unit ids in ADS.ids).
