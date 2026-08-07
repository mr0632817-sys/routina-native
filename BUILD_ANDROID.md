# Building the Routina Android App

This project is a Capacitor app: the UI is the same web code from `www/`, wrapped in a native Android shell so reminders can be scheduled at the OS level.

The Android project in `android/` is already generated and configured. You just need to compile it.

---

## What you need to install (one time)

1. **Node.js 18+** — https://nodejs.org
2. **Java JDK 17** — https://adoptium.net (Temurin 17)
3. **Android Studio** — https://developer.android.com/studio
   - During setup, let it install the **Android SDK** and **SDK Platform 34** (or newer)

---

## Build the APK

Open a terminal inside the project folder:

```bash
# 1. Install dependencies
npm install

# 2. Copy the web app into the Android project
npx cap sync android
```

### Option A — Android Studio (easiest, recommended)

```bash
npx cap open android
```

This opens the project in Android Studio. Then:

1. Wait for Gradle to finish syncing (bottom status bar)
2. Menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
3. When it finishes, click **locate** in the popup

Your APK will be at:
```
android/app/build/outputs/apk/debug/app-debug.apk
```

### Option B — Command line

```bash
cd android
./gradlew assembleDebug        # Mac/Linux
gradlew.bat assembleDebug      # Windows
```

Same output path as above.

---

## Install it on your phone

**Easiest way:** copy `app-debug.apk` to your phone (USB, Google Drive, WhatsApp to yourself), tap it, and allow "Install from unknown sources" when prompted.

**Via USB:** enable Developer Options → USB Debugging on the phone, then:
```bash
npx cap run android
```

---

## First launch checklist

1. Open Routina
2. Tap **Templates** and pick one (the University template will ask which days you have class), or add items manually
3. Tap **Turn On** next to Reminders
4. Allow the notification permission prompt
5. If Android asks about "Alarms & reminders", allow it — this is what lets reminders fire at the exact minute

To confirm it works, add an item 2 minutes in the future, then **close the app completely** (swipe it away). The notification should still arrive.

## How file exports differ from the web version

Android's WebView can't perform a browser download, so PDF, PNG and JSON backup files are written to app storage and then passed to the system share sheet. From there the user can save to Files/Drive, send via WhatsApp, or print.

The **Print** button is hidden in the app build — the WebView has no print engine. Printing is done by exporting the PDF and printing from whichever app opens it.

This requires the `@capacitor/filesystem` and `@capacitor/share` plugins, both already in `package.json`. If you pull this project fresh, run `npm install` before `npx cap sync android`.

## How reminders differ from the web version

The web version exports a `.ics` calendar file because a browser can't schedule anything reliably. The installed app doesn't need that — it hands each reminder to Android's alarm manager directly, so the calendar card is replaced by a simple **Reminders ON/OFF** toggle.

Items that repeat every day get one repeating alarm. Items limited to certain weekdays get one repeating alarm per selected day, which is how Android's scheduler expresses a weekly rule. A 13-item routine with a five-day class schedule works out to roughly 38 scheduled alarms — well inside Android's limits.

Editing the routine while reminders are on reschedules everything automatically.

---

## Important: battery optimization

Some phone brands (Xiaomi, Oppo, Vivo, Realme, Samsung) aggressively kill background apps, which can delay or block reminders. If reminders are unreliable, go to:

**Settings → Apps → Routina → Battery → Unrestricted** (wording varies by brand)

On Xiaomi/Redmi also enable **Autostart** for Routina.

---

## Publishing to the Play Store

The debug APK above is fine for personal use and sharing directly. For the Play Store you need a **signed release build**:

```bash
# Generate a signing key (keep this file safe — you need it for every future update)
keytool -genkey -v -keystore routina.keystore -alias routina -keyalg RSA -keysize 2048 -validity 10000
```

Then in Android Studio: **Build → Generate Signed Bundle / APK → Android App Bundle**, select your keystore, and choose the **release** build variant. Upload the resulting `.aab` file to the Play Console.

A Google Play developer account costs a one-time $25 fee.

---

## Making changes later

Edit `www/index.html`, then:

```bash
npx cap sync android
```

Then rebuild. The `www/` folder also still works as a normal website — you can keep hosting it on GitHub Pages from the same codebase.

---

Built by **ABM IT** · iftiazabm@gmail.com · +880 1312-567083
