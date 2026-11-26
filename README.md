# Side by Side: app package

An installable, offline-capable version of the Side by Side roadmap. Progress and notes stay on the parent's own device.

## 1. Put it online (needed for install and offline)
Phones only allow installing and offline use over HTTPS. Any of these is free and takes minutes:
- Netlify Drop: drag this folder onto app.netlify.com/drop
- Cloudflare Pages, Vercel or GitHub Pages: upload the folder as a static site

Keep all files together (index.html, manifest.webmanifest, sw.js and the icons folder).

## 2. Install on a phone
- iPhone: open the link in Safari, tap Share, then Add to Home Screen
- Android: open in Chrome, then menu, then Install app
Then turn on airplane mode and open it once to confirm it works offline.

## 3. Shipping an update
Edit index.html, change `V="sbs-v1"` in sw.js to `sbs-v2` (and so on), and upload again.

## 4. App Store and Google Play (optional)
Wrap the same files with Capacitor on a computer:

    npm init -y
    npm i @capacitor/core @capacitor/cli @capacitor/ios @capacitor/android
    mkdir www && cp -r index.html manifest.webmanifest sw.js icons www/
    npx cap add ios && npx cap add android
    npx cap sync
    npx cap open ios      # needs a Mac with Xcode
    npx cap open android  # needs Android Studio

Before you do: change appId in capacitor.config.json to your own, set up Apple Developer and Google Play developer accounts (check current fees), and write a privacy policy. Apple sometimes rejects apps that are only a website in a wrapper, so a store version should add something native, such as reminders.

## Known limits
- Data lives in the browser or app on that one device. Clearing browser data, or the phone freeing storage, can erase it. There is no backup or sync yet.
- No accounts, so a second parent cannot see the same progress.
