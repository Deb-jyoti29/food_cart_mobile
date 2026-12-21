# Raj Darbar — Android apps

Two apps from one code base (Gradle flavors):

| Flavor | App | Application id | Opens |
|---|---|---|---|
| `staff` (default) | Raj Darbar Staff | `com.rajdarbar.food_cart_app` | `/admin` (admin panel or employee app) |
| `customer` | Raj Darbar | `com.rajdarbar.customer` | `/` (online ordering) |

Push notifications are only in the staff app.

A minimal Flutter shell around the web app. All business logic and data live in the web app and Supabase. The shell adds the native features a browser lacks:

| Feature | Implementation |
|---|---|
| Web app in a full-screen WebView | `webview_flutter`. Only the configured origin loads inside the app; every other link opens in the system browser. |
| Splash screen | Native launch theme (brand colour + icon), then a Flutter splash until the first page loads |
| GPS for attendance | JS bridge → `geolocator` (high accuracy, fresh fix). Reports `isMocked` so the server can flag mock locations. |
| Location permission | Asked when needed. Explains blocked permission and offers a shortcut to Settings. Opens location settings when GPS is off. |
| File upload (receipts, food images) | WebView file chooser → `file_picker` |
| Back button | Goes back in WebView history; on the first page, asks before exiting |
| Offline handling | Offline screen with retry. Reloads automatically when connectivity returns. |
| Push notifications | Firebase Cloud Messaging. Foreground notifications are shown with `flutter_local_notifications`. Tapping one opens the related page. Online orders use their own channel with a 6 second ring at alarm volume (`tool/make_alert_sound.mjs` makes the sound). |
| Deep links | Android App Links: `/admin` and `/app` open the staff app, `/register` and `/orders` the customer app. Staff also: `foodcart://open?path=/admin/sales` |

## JavaScript bridge

The page talks to the app through the `FoodCartNative` channel. Messages are JSON strings.

| Web → app | Effect |
|---|---|
| `{type:'ready'}` | The app requests notification permission, gets the FCM token and calls `window.foodCartRegisterPushToken(token)` |
| `{type:'getLocation', id, timeoutMs}` | The app replies with `window.foodCartLocationResult(id, {ok, lat, lng, accuracy, isMocked} \| {ok:false, error})` |
| `{type:'ring'}`, `{type:'stopRing'}` | Staff app 1.1 and later: plays the new-order ring once at full alarm volume (the page repeats it while its popup is open), or stops it |
| `{type:'signedOut'}` | The app deletes its FCM token, so the previous user stops receiving pushes |

| App → web | Effect |
|---|---|
| `window.foodCartOpenLink(path)` | Client-side navigation to a same-origin path (notification taps and deep links) |

In a normal browser none of this exists. The web app falls back to `navigator.geolocation` and has no push.

## Configuration

| Setting | Where |
|---|---|
| Web app URL (HTTPS) | Defaults to `https://food-cart-nqxn.vercel.app` (`AppConfig.defaultAppUrl` in `lib/config.dart`). Override with `--dart-define=APP_URL=https://other-domain` |
| App Links host | `appHost=your-domain` in `android/gradle.properties` (must match `APP_URL`) |
| Firebase | `android/app/google-services.json` (git-ignored). Without it, the app works but push is disabled. |
| Release signing | `android/key.properties` + keystore (git-ignored). See below. |
| Application id | `applicationId` in `android/app/build.gradle.kts` (default `com.rajdarbar.food_cart_app`). If you change it, also change the Firebase app and `ANDROID_PACKAGE_NAME`. |

### Release signing

`android/key.properties`:

```properties
storePassword=…
keyPassword=…
keyAlias=upload
storeFile=C:/path/to/upload-keystore.jks
```

Create a keystore with:

```bash
keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```

## Build

```bash
flutter pub get
flutter build apk --release --flavor staff
flutter build apk --release --flavor customer
flutter build appbundle --release --flavor customer   # Play Store
```

The APKs are written to `build/app/outputs/flutter-apk/app-staff-release.apk` and `app-customer-release.apk`. Both are signed with the same key from `key.properties`. Each has its own application id, so both can be installed on one phone.

## Two different logos

Each app shows its logo in three places:

| Where | Staff app | Customer app |
|---|---|---|
| Launcher icon | `branding/staff/` → generated | `branding/customer/` → generated |
| Native splash (first moment) | `android/app/src/staff/res/drawable-xxhdpi/splash_logo.png` | `android/app/src/customer/res/drawable-xxhdpi/splash_logo.png` |
| Loading screen | `assets/logo.png` | `assets/logo_customer.png` |

**Quickest way:** replace `web/public/raj_darbar.jpeg` (staff) or `web/public/raj_darbar_customer.jpeg` (customer), then from `mobile/` run:

```bash
node tool/make_logos.mjs          # cuts out the white background, writes every file below except the launcher sizes
dart run flutter_launcher_icons   # launcher icons for both apps
```

Files in `android/app/src/<flavor>/res` override the shared ones in `android/app/src/main/res` with the same name. A flavor without its own file uses the shared one.

1. **Launcher icon:** put two 1024×1024 PNGs in each of `branding/staff/` and `branding/customer/`:
   - `icon.png`: the full icon, for Android 7 and older.
   - `icon_foreground.png`: the logo alone on a transparent background, kept inside the middle ~66%, because Android 8+ crops adaptive icons to a circle or rounded square.

   Set `adaptive_icon_background` in `flutter_launcher_icons-staff.yaml` and `flutter_launcher_icons-customer.yaml` (one colour per app), then run:
   ```bash
   dart run flutter_launcher_icons
   ```
   This writes `android/app/src/staff/res/` and `android/app/src/customer/res/`. Commit them.
2. **Native splash:** copy each app's logo, about 288×288 PNG, to the `splash_logo.png` path in the table.
3. **Loading screen:** replace `assets/logo.png` (staff) and `assets/logo_customer.png` (customer).
4. Rebuild both APKs. Uninstall the old app first if the launcher still shows the old icon, because launchers cache icons.

For local testing against a dev server from the Android emulator:

```bash
flutter run --dart-define=APP_URL=http://10.0.2.2:3001
```

Cleartext HTTP is accepted only for local addresses.

## Notes

- **Android SDK:** minimum API 24 (required by Firebase).
- **Windows builds:** `kotlin.incremental=false` in `android/gradle.properties` avoids a Kotlin cache error when the project and the pub cache are on different drives.
- **Plugin version pin:** `flutter_local_notifications` is pinned below 23 because 23.x requires compileSdk 37, and the Android Gradle Plugin used here cannot yet resolve that SDK platform.
