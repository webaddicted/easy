<div align="center">

# 📱 EasyLife — Complete Mobile Development Guide

**Everything you need to build, test, and ship Flutter apps to Google Play and the App Store.**

`android` · `ios` · `flutter` · `dart` · `firebase` · `xcode` · `android-studio` · `cocoapods` · `play-store` · `app-store` · `certificates` · `deployment` · `testing` · `ui-design` · `resources`

</div>

---

## 📚 Table of Contents

1. [Wi-Fi ADB](#-wi-fi-adb)
2. [Android Play Store Requirements](#-android-play-store-requirements)
3. [Android Closed Testing Answers](#-android-closed-testing-answers)
4. [Essential Flutter Commands](#-essential-flutter-commands)
5. [iOS Development Guide](#-ios-development-guide)
6. [iOS Permissions](#-ios-permissions)
7. [iOS Certificates & Provisioning](#-ios-certificates--provisioning)
8. [Developer Resources](#-developer-resources)
9. [Tools & Utilities](#-tools--utilities)
10. [Flutter UI Inspiration](#-flutter-ui-inspiration)
11. [AI Coding Assistants](#-ai-coding-assistants)
12. [Claude Skills](#-claude-skills)
13. [Development Platforms](#-development-platforms)
14. [Software & Chrome Extensions](#-software--chrome-extensions)

---

## 📶 Wi-Fi ADB

**Pair with a device** (first time):

```bash
adb kill-server && adb start-server && adb pair 192.168.1.6:42261 843823
```

**Connect to a paired device:**

```bash
adb kill-server && adb start-server && adb connect 192.168.1.6:40445
```

> 💡 The IP, port, and pairing code change each session — copy them from **Developer Options → Wireless debugging** on the phone.

---

## 🤖 Android Play Store Requirements

### Essential Information

| # | Item | Details |
|---|------|---------|
| 1 | **App Name** | Your application name |
| 2 | **Package Name** | Unique identifier, e.g. `com.yourcompany.appname` |
| 3 | **Short Description** | Max 80 characters |
| 4 | **Long Description** | Max 4,000 characters |
| 5 | **App Icon** | 512 × 512 px |
| 6 | **Feature Graphic** | 1024 × 500 px |
| 7 | **Mobile Screenshots** | 720 × 1600 px (2–8 images) — 1080 × 2460 px also works well |
| 8 | **Tablet Screenshots** | 1080 × 1920 px (2–8 images) |
| 9 | **Email** | Developer contact email |
| 10 | **Mobile Number** | Developer contact number |
| 11 | **Privacy Policy URL** | Required for approval |
| 12 | **App Category** | Choose the most relevant category |
| 13 | **Login Details** | Test credentials for Play Store reviewers |
| 14 | **Account Deletion URL** | Required for user data management |
| 15 | **Features** | Photo/video upload, WebView, location, file upload, financial transactions, etc. |

### Screenshot Rules

| Rule | Value |
|------|-------|
| Format | PNG or JPEG |
| Max size | 8 MB each |
| Aspect ratio | 16:9 or 9:16 |
| Dimensions | 320 px – 3,840 px per side |

---

## 🧪 Android Closed Testing Answers

<details>
<summary><b>Click to expand sample answers</b></summary>

<br>

**How did you recruit users for your closed test?**
> Friends and family members helped me test my app.

**How easy was it to recruit testers for your app?**
> Easy

**Describe the engagement you received from testers.**
> Most of my testers have tested all the features.

**Provide a summary of the feedback that you received.**
> I collected feedback through the Play Store section. Most testers were happy to have the app on their devices.

**Who is the intended audience of your app?**
> Anyone who wants to translate text, speech, or images to Telugu or vice versa.

**Describe how your app provides value to users.**
> My app is useful for end users. It's free and easy to use.

**How many installs do you expect in the first year?**
> 10K – 100K

**What changes did you make based on closed testing?**
> Fixed UI issues for battery saver mode.

**How did you decide that your app is ready for production?**
> All features were tested thoroughly. No issues or crashes were found during closed testing.

</details>

---

## 🚀 Essential Flutter Commands

### 🏗️ Project Setup

```bash
# Create a new project
flutter create my_app

# Create with specific platforms
flutter create --platforms android,ios,web,macos,windows my_app

# Create iOS project with Swift
flutter create -i swift --platforms ios my_app

# Add platforms to an existing project
flutter create --platforms web .
flutter create --platforms android,ios,web,macos,windows .
```

### ▶️ Run

```bash
flutter run                        # Debug mode
flutter run --release              # Release mode
flutter run -d <device_id>         # Specific device
flutter run --flavor production    # Specific flavor
```

> ⌨️ While running: press **`r`** for hot reload, **`R`** for hot restart.

### 📦 Build

| Platform | Command |
|----------|---------|
| Android APK | `flutter build apk` |
| Android APK (flavor) | `flutter build apk --flavor production` |
| Android App Bundle | `flutter build appbundle` |
| iOS | `flutter build ios` |
| iOS (release) | `flutter build ios --release` |
| Web | `flutter build web --release` |
| macOS | `flutter build macos` |
| Windows | `flutter build windows` |
| Linux | `flutter build linux` |

### 📥 Packages & Code Generation

```bash
flutter pub get                    # Install packages
flutter pub upgrade                # Upgrade packages
flutter pub add <package_name>     # Add a package
flutter pub remove <package_name>  # Remove a package

# Code generation (build_runner)
flutter pub run build_runner build
flutter pub run build_runner build --delete-conflicting-outputs
```

### ✅ Testing

```bash
flutter test                           # All tests
flutter test test/widget_test.dart     # Single file
flutter test --coverage                # With coverage
flutter test integration_test/         # Integration tests
```

### 📲 Devices & Emulators

```bash
flutter devices                            # List connected devices
flutter emulators                          # List emulators
flutter emulators --launch <emulator_id>   # Launch emulator

flutter config --enable-web
flutter config --enable-macos-desktop
flutter config --enable-windows-desktop
flutter config --enable-linux-desktop
```

### 🩺 Debugging & Maintenance

```bash
flutter analyze      # Static analysis
flutter doctor -v    # Environment check (verbose)
flutter clean        # Clean build output
flutter --version    # Show version
flutter upgrade      # Upgrade Flutter SDK
```

### 🔥 Firebase

```bash
flutterfire configure
flutterfire configure --platforms=android,ios,web
```

---

## 🍎 iOS Development Guide

### 👤 Apple Developer Account Info

- **Name** — Developer name
- **Date of Birth** — Required for verification
- **Email** — Primary contact
- **Mobile Number** — Contact number
- **UPI** — Payment method
- **Address** — Physical address

### 🖼️ App Store Connect Assets

| Item | Details |
|------|---------|
| **IPA File** | Your built application |
| **6.5" Screenshots** | 1242 × 2688 px (4–10 images) |
| **6.9" Screenshots** | 1320 × 2868 px (4–10 images) |
| **13" iPad Screenshots** | 2064 × 2752 px (4–10 images) |
| **Promotional Text** | Max 170 characters |
| **Description** | Max 4,000 characters |
| **Keywords** | For App Store optimization |
| **Support URL** | Customer support link |
| **App Logo** | 1800 × 1200 px |
| **Contact Info** | Name, number, email |
| **Review Credentials** | Test login for Apple reviewers |
| **Privacy Policy URL** | Required for approval |

### 🛠️ iOS Setup — Step by Step

#### Step 1 · Recreate the iOS folder

```bash
rm -rf ios
flutter create -i swift --platforms ios .
```

#### Step 2 · Install CocoaPods

```bash
sudo gem install cocoapods
sudo gem install activesupport -v 6.1.7.7

# Verify
ruby -v
gem -v
gem update --system
```

#### Step 3 · Manage Pods

```bash
cd ios

pod init                 # Only if Podfile doesn't exist
pod install
pod update

# If pods are broken
pod cache clean --all
pod install
```

#### Step 4 · Add Flutter to PATH

```bash
export PATH="$PATH:/Users/mac/Desktop/flutter/bin"
export PATH="$PATH:/Users/deepak.sharma/flutter/bin"
```

#### Step 5 · Xcode Configuration

If the build fails, give Xcode full access:

1. Open **System Settings → Privacy & Security**
2. Grant access to **Terminal** and **Xcode**
3. In Xcode, go to **Runner → Build Phases → Run Script** and add:

```bash
/bin/sh "$FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh" build
```

#### Step 6 · Firebase

```bash
flutterfire configure
```

#### Step 7 · Build & Run

```bash
flutter build ios
flutter build apk
flutter build web --release
flutter run --release
```

### 🔄 Migration

- **Dart 3:** [Dart 3 Migration Guide](https://dart.dev/resources/dart-3-migration)
- **Code generation:** `flutter pub run build_runner build`

---

## 🔐 iOS Permissions

Add these keys to `ios/Runner/Info.plist`.

<details>
<summary><b>📍 Location</b></summary>

```xml
<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>This app uses your location to offer location specific deals. It's completely private and secure.</string>
<key>NSLocationAlwaysUsageDescription</key>
<string>This app uses your location to offer location specific deals. It's completely private and secure.</string>
<key>NSLocationUsageDescription</key>
<string>This app uses your location to offer location specific deals. It's completely private and secure.</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app uses your location to offer location specific deals. It's completely private and secure.</string>
```

</details>

<details>
<summary><b>📷 Camera</b></summary>

```xml
<key>NSCameraUsageDescription</key>
<string>This app uses Camera to customize their profile picture. This information is not shared anywhere.</string>
```

</details>

<details>
<summary><b>🖼️ Photos & 🎙️ Microphone</b></summary>

```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app requires permission to access the microphone.</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>This app uses Photos to customize their profile picture. This information is not shared anywhere.</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>This app uses Photos to customize their profile picture. This information is not shared anywhere.</string>
```

</details>

<details>
<summary><b>⚙️ Podfile — <code>permission_handler</code> config (add at the bottom)</b></summary>

```ruby
post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['GCC_PREPROCESSOR_DEFINITIONS'] ||= [
        '$(inherited)',

        ## dart: PermissionGroup.camera
        'PERMISSION_CAMERA=1',

        ## dart: PermissionGroup.photos
        'PERMISSION_PHOTOS=1',

        ## dart: [PermissionGroup.location, PermissionGroup.locationAlways, PermissionGroup.locationWhenInUse]
        'PERMISSION_LOCATION=1',

        ## dart: PermissionGroup.contacts
        'PERMISSION_CONTACTS=1',

        ## dart: PermissionGroup.microphone
        'PERMISSION_MICROPHONE=1',

        ## dart: PermissionGroup.notification
        'PERMISSION_NOTIFICATIONS=1',

        ## dart: PermissionGroup.mediaLibrary
        'PERMISSION_MEDIA_LIBRARY=1',

        ## dart: PermissionGroup.bluetooth
        'PERMISSION_BLUETOOTH=1',
      ]
    end
    flutter_additional_ios_build_settings(target)
  end
end
```

</details>

---

## 📜 iOS Certificates & Provisioning

🎥 **Video walkthrough:** [iOS Profile and Certificate Generation](https://www.youtube.com/watch?v=wSt8VSwwuIs)

#### 1 · Create a Certificate Signing Request (CSR)

1. Open **Keychain Access** on your Mac.
2. Menu: **Keychain Access → Certificate Assistant → Request a Certificate From a Certificate Authority**.
3. Enter your email, choose **Saved to disk**, and click **Continue**.

#### 2 · Create an App ID (if not already created)

1. Go to [Apple Developer → Identifiers](https://developer.apple.com/account/resources/identifiers/list).
2. Add a new **App ID** → enter the app name and an **explicit** bundle ID → **Continue** → **Register**.

#### 3 · Create a Distribution Certificate

1. Go to **Certificates → +** → select **Apple Distribution**.
2. Upload the CSR from Step 1 → **Continue**.
3. Download `distribution.cer` and **double-click** it — it will appear in Keychain under **login → My Certificates**.

#### 4 · Create a Provisioning Profile

1. Open [Apple Developer → Profiles → Add](https://developer.apple.com/account/resources/profiles/add).
2. Choose **App Store Connect (Distribution)** → select your App ID → select your certificate.
3. Name it (e.g. `EzeerideProvisioningProfile`) → **Generate** → **Download**.

#### 5 · Create the App

Create the app in **App Store Connect** using the same bundle ID.

---

## 🧰 Developer Resources

### 🍏 Apple

- [Apple Developer Account](https://developer.apple.com/account)
- [Apple Support](https://getsupport.apple.com/products)
- [App Icon Generator](https://www.appicon.co/) — drag & drop output into `Runner → Assets`

### 🎨 UI & Code Libraries

- [Awesome Android UI](https://github.com/vimalcvs/Awesome-Android-UI#UI)
- [Awesome Android](https://github.com/JStumpp/awesome-android)

### 🖌️ Illustrations

- [Icons8 Illustrations](https://icons8.com/illustrations)
- [unDraw](https://undraw.co/illustrations)

---

## 🔧 Tools & Utilities

### 🖼️ Images & Media

| Tool | Purpose |
|------|---------|
| [OnlineConverter](https://www.onlineconverter.com/video-to-gif) | Video → GIF |
| [Hnet](https://hnet.com/video-to-gif) | Video → GIF |
| [TinyPNG](https://tinypng.com/) | Compress images |
| [ResizeImage](https://resizeimage.com/) | Resize an image |
| [Bulk Resize Photos](https://bulkresizephotos.com/en?type=exact&width=1242&height=2688) | Resize many images at once |
| [Online PNG Tools](https://onlinepngtools.com/crop-png) | Crop PNG |
| [FilesMerge](https://www.filesmerge.com/merge-images) | Merge images horizontally |
| [AppStoreScreenshot](https://www.appstorescreenshot.com/) | Store screenshot creator |
| [FreeLogoServices](https://www.freelogoservices.com/) | Logo creator |
| [Logo.com](https://app.logo.com/editor/preview?editing_logo=logo_8ac6ce10-7d5c-41f1-8843-c54e08548d19&logo=logo_8ac6ce10-7d5c-41f1-8843-c54e08548d19) | App logo editor |

### 📧 Testing — Email & OTP

| Tool | Purpose |
|------|---------|
| [Mailinator](https://www.mailinator.com/) | Disposable email |
| [Yopmail](https://yopmail.com/en/wm) | Disposable email |
| [ReceiveFreeSMS](http://receivefreesms.com/) | OTP testing |
| [FreeOnlinePhone](https://www.freeonlinephone.org/) | OTP testing |

### 🚚 Distribution, Ads & APIs

| Tool | Purpose |
|------|---------|
| [Diawi](https://www.diawi.com/) | Upload APK/IPA & share link |
| [AdMob](https://admob.google.com/home/) | Mobile ads |
| [app-ads.txt](https://www.app-ads-txt.com/appadstxt/edit) | Ads file generator |
| [Mockable](https://www.mockable.io/a/#/space/demo5424678/rest) | Mock APIs |
| [Vysor](https://www.vysor.io/download/) | Phone screen mirroring |
| [Mock Locations](https://play.google.com/store/apps/details?id=ru.gavrikov.mocklocations&hl=en_IN&gl=US) | Fake GPS location |
| [Charles Proxy](https://www.charlesproxy.com/download/) | Inspect API calls |

<details>
<summary><b>🔍 Charles Proxy setup</b></summary>

1. Connect phone and Mac to the **same network**, and set the phone's Wi-Fi proxy to your Mac's IP.
2. On the phone, open **`chls.pro/ssl`**, download the CA certificate, and install it as a **CA certificate**.
3. In Charles:
   - **SSL Proxying** → add `*` and enable
   - **macOS Proxy** → disable
   - **Allow List** → enable and add `*`

</details>

---

## 🎨 Flutter UI Inspiration

- [Flutter UI Challenges](https://github.com/lohanidamodar/flutter_ui_challenges)
- [Flutter UI Challenges (fork)](https://github.com/avirias/flutter_ui_challenges)
- [Awesome Flutter — Solido](https://github.com/Solido/awesome-flutter)
- [Awesome Flutter — basarozcan](https://github.com/basarozcan/awesome-flutter)
- [Awesome Flutter — avirias](https://github.com/avirias/awesome-flutter)
- [Flutter UI Kit](https://github.com/avirias/Flutter-UI-Kit)
- [Awesome Flutter Packages](https://github.com/leisim/awesome-flutter-packages)
- [Best Flutter UI Templates](https://github.com/mitesh77/Best-Flutter-UI-Templates)
- [Flutter Awesome Design Pages](https://github.com/kalismeras61/flutter_awesome_design_pages)
- [Flutter Apps](https://github.com/pacifio/flutter_apps)

---

## 🤖 AI Coding Assistants

- [ChatGPT](https://chat.openai.com/)
- [Cursor](https://www.cursor.com/)
- [DeepSeek](https://chat.deepseek.com/)
- [Claude](https://claude.ai/new)

---

## 🧩 Claude Skills

Ready-made skills and agent projects you can hand to Claude Code.

| Skill | What it does |
|-------|--------------|
| [📸 Claude Photo Sorter](#-claude-photo-sorter) | AI sorts your camera roll into folders and finds duplicates |

<!--
  To add a skill: add a row to the table above, then copy the card below
  (from "### " down to the "<br>") and fill in the name, link, image and description.
-->

### 📸 Claude Photo Sorter

<a href="https://github.com/kairothq/claude-photo-sorter">
  <img src="https://raw.githubusercontent.com/kairothq/claude-photo-sorter/0d08676b52eceeb06ed8a74c412b2e986a289f4c/docs/preview.gif" alt="Claude Photo Sorter dashboard sorting a camera roll" width="700">
</a>

Point Claude at your camera roll and it looks at every photo and video, sorts them into folders like Selfies, Food, Travel and Screenshots, and moves duplicates to a `_Review` folder.
It runs locally with a live dashboard, never touches your originals, and uses your Claude plan with no API key.

🔗 **Repo:** [kairothq/claude-photo-sorter](https://github.com/kairothq/claude-photo-sorter) &nbsp;·&nbsp; 🚀 **Setup:** run `claude`, then paste `Set up and open https://github.com/kairothq/claude-photo-sorter`

`photos` · `duplicates` · `local` · `dashboard`

<br>

---

## 🏗️ Development Platforms

| Platform | Use |
|----------|-----|
| [Firebase Console](https://console.firebase.google.com/) | Analytics, Auth, Crashlytics, Notifications |
| [PostHog](https://us.posthog.com/project) | Product analytics |
| [AppsFlyer](https://hq1.appsflyer.com/apps) | Event attribution |
| [Supabase](https://supabase.com/dashboard) | Auth, Database, Storage |
| [Resend](https://resend.com/emails) | Transactional email |
| [Vercel](https://vercel.com/) | Deployment |
| [Clerk](https://dashboard.clerk.com/apps) | Authentication |
| [GitHub](https://github.com/) | Version control |
| [Stitch](https://stitch.withgoogle.com/) | UI design |

---

## 💻 Software & Chrome Extensions

### Software

- [FileCR — Free Software](https://filecr.com/en/?id=666012000000)
- [DiskGenius — Partition Manager](https://filecr.com/windows/diskgenius/)

### Chrome Extensions

- [uBlock Origin](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm) / uBlock Origin Lite
- [WA Web Plus](https://wawplus.com) — WhatsApp Web blur
- [FlashCart](https://chromewebstore.google.com/detail/flashcart/behajodknfkalocmakpbpapalblbinok)
- [QuillBot](https://chromewebstore.google.com/detail/quillbot-ai-writing-and-g/iidnbdjijdkbmajdffnidomddglmieko)
- [Flipkart & Amazon Flash Sale](https://chromewebstore.google.com/detail/flipkart-amazon-flash-sal/jdndlnfepifglbjmdmplkjlohafgjfak)
- Free VPN & Proxy — VPNLY
- GoFullPage — Full Page Screen Capture
- Medium Unlock
- Price History — Price Tracker
- WebCRX

---

<div align="center">

**Made with ❤️ for faster Flutter development**

</div>
