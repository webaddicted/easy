<div align="center">

# 📱 EasyLife — Complete Mobile Development Guide

<a href="#-claude-skills-mcp--tools"><img src="assets/easylife-badge.svg" alt="EasyLife Guide: 40+ Skills, MCP and Dev Tools" width="380"></a>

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
12. [Claude Skills, MCP & Tools](#-claude-skills-mcp--tools) — also Software & Chrome Extensions
13. [Development Platforms](#-development-platforms)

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
| Android APK | `flutter build apk , flutter build apk --debug ,  flutter build apk --release` |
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

## 🧩 Claude Skills, MCP & Tools

Ready-made skills, plugins, MCP servers, libraries, software and Chrome extensions, grouped by what they help with.
Names with a card below link to it; Software and Chrome Extensions link straight to their download page.

| Category | Name | Type | Stars | What it does |
|----------|------|------|-------|--------------|
| 🎨 UI & Design | [✨ 21st MCP](#-21st-mcp) | MCP | [![GitHub stars](https://img.shields.io/github/stars/21st-dev/magic-mcp?style=social)](https://github.com/21st-dev/magic-mcp/stargazers) | Search and generate React/Tailwind UI components from your editor |
| 🎨 UI & Design | [🎨 UI UX Pro Max](#-ui-ux-pro-max) | Skill | [![GitHub stars](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=social)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/stargazers) | AI design system generator with styles, palettes and font pairings |
| 🎨 UI & Design | [🏅 Hallmark](#-hallmark) | Skill | [![GitHub stars](https://img.shields.io/github/stars/nutlope/hallmark?style=social)](https://github.com/nutlope/hallmark/stargazers) | Anti-AI-slop design skill with 50 themes and browser-checked quality gates |
| 🎨 UI & Design | [💎 Impeccable](#-impeccable) | Skill | [![GitHub stars](https://img.shields.io/github/stars/pbakaus/impeccable?style=social)](https://github.com/pbakaus/impeccable/stargazers) | Design commands like polish, bolder, critique and audit for your agent |
| 🎨 UI & Design | [📊 Diagram Design](#-diagram-design) | Skill | [![GitHub stars](https://img.shields.io/github/stars/cathrynlavery/diagram-design?style=social)](https://github.com/cathrynlavery/diagram-design/stargazers) | Draws clean, on-brand diagrams as one HTML + SVG file |
| 🎨 UI & Design | [🎬 Framer Motion](#-framer-motion-motion) | npm library | [![GitHub stars](https://img.shields.io/github/stars/motiondivision/motion?style=social)](https://github.com/motiondivision/motion/stargazers) | Animations, gestures and transitions for React, JS and Vue |
| 🎨 UI & Design | [🌀 MotionSites](#-motionsites) | Website / Prompts | — | Copy-paste prompts to build animated 3D websites with AI tools |
| 🧠 Code & Workflow | [🧠 Graphify](#-graphify) | Skill + MCP | [![GitHub stars](https://img.shields.io/github/stars/Graphify-Labs/graphify?style=social)](https://github.com/Graphify-Labs/graphify/stargazers) | Turns a codebase into a queryable knowledge graph |
| 🧠 Code & Workflow | [🔁 Compound Engineering](#-compound-engineering) | Plugin | [![GitHub stars](https://img.shields.io/github/stars/EveryInc/compound-engineering-plugin?style=social)](https://github.com/EveryInc/compound-engineering-plugin/stargazers) | 38 skills for a brainstorm → plan → build → review → learn loop |
| 🧠 Code & Workflow | [🧭 Agent Skills (Addy Osmani)](#-agent-skills-addy-osmani) | Skills / Plugin | [![GitHub stars](https://img.shields.io/github/stars/addyosmani/agent-skills?style=social)](https://github.com/addyosmani/agent-skills/stargazers) | 25 senior-engineer skills for spec → plan → build → test → review → ship |
| 🧠 Code & Workflow | [🦾 ECC](#-ecc) | Plugin | [![GitHub stars](https://img.shields.io/github/stars/affaan-m/ecc?style=social)](https://github.com/affaan-m/ecc/stargazers) | Agent harness with 71 agents, 314 skills, hooks, memory and security scanning |
| 🧠 Code & Workflow | [🚀 Aperant (Auto Claude)](#-aperant-auto-claude) | Desktop app | [![GitHub stars](https://img.shields.io/github/stars/AndyMik90/Aperant?style=social)](https://github.com/AndyMik90/Aperant/stargazers) | Runs up to 12 parallel Claude agents that plan, build and test for you |
| 🧠 Code & Workflow | [🎀 Ponytail](#-ponytail) | Skill / Plugin | [![GitHub stars](https://img.shields.io/github/stars/dietrichgebert/ponytail?style=social)](https://github.com/dietrichgebert/ponytail/stargazers) | Makes your agent write the simplest, shortest code that works |
| 🧠 Code & Workflow | [📉 Headroom](#-headroom) | Library + Proxy + MCP | [![GitHub stars](https://img.shields.io/github/stars/headroomlabs-ai/headroom?style=social)](https://github.com/headroomlabs-ai/headroom/stargazers) | Compresses what your agent reads to cut LLM input tokens |
| 🧪 Testing & Web Automation | [🎭 Playwright Skill](#-playwright-skill) | Skill | [![GitHub stars](https://img.shields.io/github/stars/lackeyjb/playwright-skill?style=social)](https://github.com/lackeyjb/playwright-skill/stargazers) | Agent writes and runs Playwright browser automation on the fly |
| 🧪 Testing & Web Automation | [🕷 Scrapling](#-scrapling) | Python library + MCP | [![GitHub stars](https://img.shields.io/github/stars/D4Vinci/Scrapling?style=social)](https://github.com/D4Vinci/Scrapling/stargazers) | Web scraping framework with stealth browsers, spiders and an MCP server |
| 🔐 Security & Reverse Engineering | [🛡 PentAGI](#-pentagi) | Self-hosted AI agents | [![GitHub stars](https://img.shields.io/github/stars/vxcontrol/pentagi?style=social)](https://github.com/vxcontrol/pentagi/stargazers) | Autonomous AI penetration testing in an isolated Docker sandbox |
| 🔐 Security & Reverse Engineering | [🔬 REA](#-rea) | MCP | [![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=social)](https://github.com/morluto/rea/stargazers) | Reverse engineer apps and binaries to see how a feature works |
| 🔐 Security & Reverse Engineering | [🤖 Android Reverse Engineering Skill](#-android-reverse-engineering-skill) | Skill / Plugin | [![GitHub stars](https://img.shields.io/github/stars/SimoneAvogadro/android-reverse-engineering-skill?style=social)](https://github.com/SimoneAvogadro/android-reverse-engineering-skill/stargazers) | Decompiles APKs and extracts the HTTP APIs an Android app uses |
| 🔐 Security & Reverse Engineering | [🧭 Reverse Skill](#-reverse-skill) | Skill pack | [![GitHub stars](https://img.shields.io/github/stars/zhaoxuya520/reverse-skill?style=social)](https://github.com/zhaoxuya520/reverse-skill/stargazers) | Routes reverse-engineering, CTF and pentest tasks to the right tools and playbook |
| 🎙 AI Voice & Audio | [🗣 OmniVoice](#-omnivoice) | Open-source TTS model | [![GitHub stars](https://img.shields.io/github/stars/k2-fsa/OmniVoice?style=social)](https://github.com/k2-fsa/OmniVoice/stargazers) | Voice cloning text-to-speech for 600+ languages |
| 💼 Career & Job Search | [🎯 Career-Ops](#-career-ops) | AI agent / Plugin | [![GitHub stars](https://img.shields.io/github/stars/career-ops-hq/career-ops?style=social)](https://github.com/career-ops-hq/career-ops/stargazers) | Scores jobs against your CV, tailors resumes and tracks applications |
| 💼 Career & Job Search | [📝 AI Job Search](#-ai-job-search) | Claude Code framework | [![GitHub stars](https://img.shields.io/github/stars/ai-job-search-dev/ai-job-search?style=social)](https://github.com/ai-job-search-dev/ai-job-search/stargazers) | Evaluates postings, tailors CVs, writes cover letters, preps interviews |
| 🗂️ Productivity & Resources | [📸 Claude Photo Sorter](#-claude-photo-sorter) | Project | [![GitHub stars](https://img.shields.io/github/stars/kairothq/claude-photo-sorter?style=social)](https://github.com/kairothq/claude-photo-sorter/stargazers) | AI sorts your camera roll into folders and finds duplicates |
| 🗂️ Productivity & Resources | [📥 LibreGet](#-libreget) | Desktop app + MCP | [![GitHub stars](https://img.shields.io/github/stars/OpenSelena/libreget?style=social)](https://github.com/OpenSelena/libreget/stargazers) | Free download manager for YouTube, courses and 1,800+ sites |
| 🗂️ Productivity & Resources | [🌍 Website Downloader](#-website-downloader) | Web app (Node.js) | [![GitHub stars](https://img.shields.io/github/stars/AhmadIbrahiim/Website-downloader?style=social)](https://github.com/AhmadIbrahiim/Website-downloader/stargazers) | Downloads a full website (HTML, CSS, JS, images) as a zip |
| 🗂️ Productivity & Resources | [📄 OfficeCLI](#-officecli) | CLI + Skill | [![GitHub stars](https://img.shields.io/github/stars/iOfficeAI/OfficeCLI?style=social)](https://github.com/iOfficeAI/OfficeCLI/stargazers) | Lets AI agents create and edit Word, Excel and PowerPoint files |
| 🗂️ Productivity & Resources | [🆓 Free for Dev](#-free-for-dev) | Resource | [![GitHub stars](https://img.shields.io/github/stars/ripienaar/free-for-dev?style=social)](https://github.com/ripienaar/free-for-dev/stargazers) | Huge list of SaaS, PaaS and IaaS services with free developer tiers |
| 🗂️ Productivity & Resources | [🌐 Public APIs](#-public-apis) | Resource | [![GitHub stars](https://img.shields.io/github/stars/public-apis/public-apis?style=social)](https://github.com/public-apis/public-apis/stargazers) | Community list of free public APIs across 50+ categories |
| 💻 Software | [🗃 FileCR](https://filecr.com/en/?id=666012000000) | Software site | — | Downloads for free software on Windows, Mac and Android |
| 💻 Software | [💽 DiskGenius](https://filecr.com/windows/diskgenius/) | Windows app | — | Partition manager and data recovery tool |
| 🧩 Chrome Extensions | [🛑 uBlock Origin](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm) / [Lite](https://chromewebstore.google.com/detail/ublock-origin-lite/ddkjiahejlhfcafbddmgiahcphecmpfh) | Chrome extension | — | Blocks ads and trackers |
| 🧩 Chrome Extensions | [🌐 Free VPN & Proxy — VPNLY](https://chromewebstore.google.com/detail/free-vpn-proxy-for-chrome/lneaocagcijjdpkcabeanfpdbmapcjjg) | Chrome extension | — | Free browser VPN with 4 server locations (has broad permissions) |
| 🧩 Chrome Extensions | [✍️ QuillBot](https://chromewebstore.google.com/detail/quillbot-ai-writing-and-g/iidnbdjijdkbmajdffnidomddglmieko) | Chrome extension | — | AI paraphrasing and grammar checking while you write |
| 🧩 Chrome Extensions | [💬 WA Web Plus](https://wawplus.com) | Chrome extension | — | Blurs chats and adds privacy tools to WhatsApp Web |
| 🧩 Chrome Extensions | [📖 Medium Unlock](https://chromewebstore.google.com/detail/medium-unlock/babnnfmbjokkeieobamoifmeapbbfhje) | Chrome extension | — | Opens Medium member articles through a proxy link |
| 🧩 Chrome Extensions | [📸 GoFullPage](https://chromewebstore.google.com/detail/gofullpage-full-page-scre/fdpohaocaechififmbbbbbknoalclacl) | Chrome extension | — | Captures a screenshot of an entire web page |
| 🧩 Chrome Extensions | [🖼 Image Downloader — Imageye](https://chromewebstore.google.com/detail/image-downloader-imageye/agionbommeaifngbhincahgmoflcikhm) | Chrome extension | — | Finds, filters by size and bulk-downloads all images on a page |
| 🧩 Chrome Extensions | [🛒 FlashCart](https://chromewebstore.google.com/detail/flashcart/behajodknfkalocmakpbpapalblbinok) | Chrome extension | — | Shopping helper for online flash sales |
| 🧩 Chrome Extensions | [⚡ Flipkart & Amazon Flash Sale](https://chromewebstore.google.com/detail/flipkart-amazon-flash-sal/jdndlnfepifglbjmdmplkjlohafgjfak) | Chrome extension | — | Helper for Flipkart and Amazon flash sales |
| 🧩 Chrome Extensions | [📉 Price History — Price Tracker](https://chromewebstore.google.com/detail/price-history-price-track/agccifdcgciljchfofenkoboeehkmjkl) | Chrome extension | — | Price charts and drop alerts for Amazon, Flipkart and 1,000+ stores |
| 🧩 Chrome Extensions | [🧰 WebCRX](https://chromewebstore.google.com/detail/webcrx/ddgilliopjknmglnpkegbjpoilgachlm) | Chrome extension | — | Installs local `.crx` extension files in Chrome |

<!--
  To add an item: add a row to the table above, then copy a card below
  (from "#### " down to the "<br>") into the matching category and fill in the details.
  Stars badge: https://img.shields.io/github/stars/OWNER/REPO?style=social
-->

### 🎨 UI & Design

#### ✨ 21st MCP

It's like v0 inside Cursor, Claude Code or Windsurf: search 10,000+ React/Tailwind components, themes and templates on 21st.dev, and generate new UI with AI.
Formerly "Magic MCP"; it's a plain HTTP MCP server that needs a free API key from [21st.dev/mcp](https://21st.dev/mcp).

⭐ [![GitHub stars](https://img.shields.io/github/stars/21st-dev/magic-mcp?style=social)](https://github.com/21st-dev/magic-mcp/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [21st-dev/magic-mcp](https://github.com/21st-dev/magic-mcp) &nbsp;·&nbsp; 🌐 **Website:** [21st.dev](https://21st.dev)

```bash
npx @21st-dev/cli@latest init --client cursor   # or: claude | vscode | windsurf | codex
```

`mcp` · `react` · `tailwind` · `ui-components`

<br>

#### 🎨 UI UX Pro Max

<a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill">
  <img src="https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/d643997c82e94742dd3bee43210b0198e8bbba3d/screenshots/website.png" alt="UI UX Pro Max website" width="700">
</a>

A design-intelligence skill that gives your AI agent 80 searchable UI styles, color palettes, font pairings and UX rules for 192 product types.
Its Design System Generator analyzes your project and produces a full tailored design system (layout pattern, colors, typography, effects) in seconds.

⭐ [![GitHub stars](https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=social)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) &nbsp;·&nbsp; 🌐 **Website:** [uupm.cc](https://uupm.cc)

```bash
npm install -g ui-ux-pro-max-cli
uipro init --ai cursor      # or: claude | windsurf | copilot | codex

# Claude Code plugin
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

`skill` · `ui-ux` · `design-system` · `typography`

<br>

#### 🏅 Hallmark

<a href="https://github.com/nutlope/hallmark">
  <img src="https://raw.githubusercontent.com/nutlope/hallmark/main/site/OG-hallmark.png" alt="Hallmark design skill" width="700">
</a>

A design skill from Together AI that refuses to look AI-generated: it picks three themes from a catalog of 50, builds the page around what the visitor needs, and checks it in a real browser.
Quality gates block common "AI slop" tells (eyebrow labels on every heading, one colored word in the headline, fake forms) plus contrast, focus and mobile-layout problems.

⭐ [![GitHub stars](https://img.shields.io/github/stars/nutlope/hallmark?style=social)](https://github.com/nutlope/hallmark/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [nutlope/hallmark](https://github.com/nutlope/hallmark) &nbsp;·&nbsp; 🌐 **Website:** [usehallmark.com](https://www.usehallmark.com)

```bash
npx skills add nutlope/hallmark -g --agent cursor   # or: claude-code | codex | opencode
```

`skill` · `design` · `anti-slop` · `themes`

<br>

#### 💎 Impeccable

<a href="https://github.com/pbakaus/impeccable">
  <img src="https://raw.githubusercontent.com/pbakaus/impeccable/main/docs/images/readme-with.webp" alt="A page built with Impeccable" width="700">
</a>

Gives your coding agent a design vocabulary: steer with `polish` and `bolder`, review with `critique` and `audit`, and catch AI slop before it ships.
Works with Cursor, Claude Code, Codex, Copilot and 15+ other agents, and includes a `detect` CLI that scans code or a live page for design problems.

⭐ [![GitHub stars](https://img.shields.io/github/stars/pbakaus/impeccable?style=social)](https://github.com/pbakaus/impeccable/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [pbakaus/impeccable](https://github.com/pbakaus/impeccable) &nbsp;·&nbsp; 🌐 **Website:** [impeccable.style](https://impeccable.style)

```bash
npx impeccable install      # from your project root, then run /impeccable init in your agent
npx impeccable detect src/  # optional: scan for design issues
```

`skill` · `design` · `critique` · `anti-slop`

<br>

#### 📊 Diagram Design

<a href="https://github.com/cathrynlavery/diagram-design">
  <img src="https://raw.githubusercontent.com/cathrynlavery/diagram-design/main/docs/hero/demo.gif" alt="Diagram Design demo" width="700">
</a>

An agent skill that draws editorial-quality diagrams (architecture, flows, state machines and 40+ more types) as a single self-contained HTML + SVG file in your brand.
A clean alternative to Mermaid output, working in Cursor, Claude Code, Codex, Copilot and more.

⭐ [![GitHub stars](https://img.shields.io/github/stars/cathrynlavery/diagram-design?style=social)](https://github.com/cathrynlavery/diagram-design/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) &nbsp;·&nbsp; 🌐 **Website:** [diagramdesign.dev](https://diagramdesign.dev)

```bash
npx skills add cathrynlavery/diagram-design

# or, inside Claude Code
/plugin marketplace add cathrynlavery/diagram-design
/plugin install diagram-design@diagram-design
```

`skill` · `diagrams` · `svg` · `docs`

<br>

#### 🎬 Framer Motion (Motion)

<a href="https://motion.dev">
  <img src="https://github.com/user-attachments/assets/00d6d1c3-72c4-4c2f-a664-69da13182ffc" alt="Motion logo" width="80">
</a>

A production-ready animation library for React, JavaScript and Vue, with gestures, springs, layout transitions, scroll effects and timelines at 120fps.
Framer Motion is now called **Motion**; `framer-motion` still works, but new projects should install `motion` and import from `motion/react`.

⭐ [![GitHub stars](https://img.shields.io/github/stars/motiondivision/motion?style=social)](https://github.com/motiondivision/motion/stargazers) &nbsp;·&nbsp; 🔗 **npm:** [framer-motion](https://www.npmjs.com/package/framer-motion) · [motion](https://www.npmjs.com/package/motion) &nbsp;·&nbsp; 📦 **Repo:** [motiondivision/motion](https://github.com/motiondivision/motion) &nbsp;·&nbsp; 🌐 **Docs:** [motion.dev](https://motion.dev)

```bash
npm install motion      # React / JS  (legacy: npm install framer-motion)
npx motion-ai           # optional: /motion skill + Motion MCP for Cursor & Claude Code
```

`animation` · `react` · `npm` · `ui`

<br>

#### 🌀 MotionSites

<a href="https://motionsites.ai/">
  <img src="https://storage.googleapis.com/gpt-engineer-file-uploads/OzagiQ9ZfuQNatpgQBgKibiYrtm2/social-images/social-1772948036264-1social.webp" alt="MotionSites AI website prompts" width="700">
</a>

A gallery of ready-made website prompts and motion designs for Lovable, Bolt, Cursor and Claude, focused on modern animated and 3D websites.
Pick a design you like, copy its prompt, paste it into your AI builder and launch, a quick way to get a polished landing page without designing from scratch.

🌐 **Website:** [motionsites.ai](https://motionsites.ai/) &nbsp;·&nbsp; 🐦 **X:** [@MotionSites](https://x.com/MotionSites)

`prompts` · `web-design` · `animation` · `inspiration`

<br>

### 🧠 Code Intelligence & Workflow

#### 🧠 Graphify

<a href="https://github.com/Graphify-Labs/graphify">
  <img src="https://raw.githubusercontent.com/Graphify-Labs/graphify/52cb28218eea0c68d80a9f4b2ae102d2fa63e267/docs/graphify-logo.png" alt="Graphify logo" width="300">
</a>

Turns any codebase, along with its docs, SQL schemas, configs and PDFs, into a queryable knowledge graph using local AST parsing, with no vector store.
Works as a `/graphify` skill and MCP server for Claude Code, Cursor, Codex and Gemini CLI, so the agent can query relationships instead of grepping files.

⭐ [![GitHub stars](https://img.shields.io/github/stars/Graphify-Labs/graphify?style=social)](https://github.com/Graphify-Labs/graphify/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) &nbsp;·&nbsp; 🌐 **Website:** [graphify.com](https://graphify.com)

```bash
uv tool install graphifyy   # or: pipx install graphifyy
graphify install            # detects your assistant and sets it up
```

`knowledge-graph` · `mcp` · `code-analysis` · `skill`

<br>

#### 🔁 Compound Engineering

<a href="https://github.com/EveryInc/compound-engineering-plugin">
  <img src="https://raw.githubusercontent.com/EveryInc/compound-engineering-plugin/ee46dde75a40e297bd8eac4055a410a771d3ac1d/assets/demo/compound-loop.gif" alt="A ce-compound run saves a learning that a later ce-plan run reuses" width="700">
</a>

A plugin of 38 skills from Every that runs work as a loop: brainstorm, plan, build, simplify, review, then capture what you learned in `docs/solutions/`.
Each change leaves notes the next change reads, so work gets easier over time; `/lfg` runs the whole pipeline hands-off.

⭐ [![GitHub stars](https://img.shields.io/github/stars/EveryInc/compound-engineering-plugin?style=social)](https://github.com/EveryInc/compound-engineering-plugin/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin)

```text
# Cursor
/add-plugin compound-engineering

# Claude Code
/plugin marketplace add EveryInc/compound-engineering-plugin
/plugin install compound-engineering
```

`plugin` · `planning` · `code-review` · `workflow`

<br>

#### 🧭 Agent Skills (Addy Osmani)

<a href="https://github.com/addyosmani/agent-skills">
  <img src="https://addyosmani.com/assets/images/addys-agent-skills.jpg" alt="Addy's Agent Skills" width="700">
</a>

25 production-grade engineering skills that make AI agents follow the workflows and quality gates senior engineers use, across define, plan, build, verify, review and ship.
Adds lifecycle commands like `/spec`, `/plan`, `/build`, `/test`, `/review`, `/webperf` and `/ship`, and skills also trigger automatically (e.g. API design or frontend UI work).

⭐ [![GitHub stars](https://img.shields.io/github/stars/addyosmani/agent-skills?style=social)](https://github.com/addyosmani/agent-skills/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) &nbsp;·&nbsp; 🌐 **Website:** [skills.addy.ie](https://skills.addy.ie)

```bash
npx skills add addyosmani/agent-skills          # all 25 skills (Cursor, Claude Code, Codex...)
npx skills add addyosmani/agent-skills --list   # browse before installing

# or, inside Claude Code
/plugin marketplace add addyosmani/agent-skills
/plugin install agent-skills@addy-agent-skills
```

`skills` · `workflow` · `tdd` · `code-review`

<br>

#### 🦾 ECC

<a href="https://github.com/affaan-m/ecc">
  <img src="https://raw.githubusercontent.com/affaan-m/ecc/d2ef2680594f9a17526a6e1a2e18b3d242c5d17b/assets/hero.png" alt="ECC - the agent harness operating system" width="700">
</a>

An "agent harness operating system" that adds 71 specialized agents, 314 skills, hooks, rules, memory and continuous learning to Claude Code, Codex, Cursor, OpenCode and more.
Covers planning, code review, build repair, TDD, research and architecture, plus AgentShield security scanning; the open-source repo is MIT and free.

⭐ [![GitHub stars](https://img.shields.io/github/stars/affaan-m/ecc?style=social)](https://github.com/affaan-m/ecc/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [affaan-m/ecc](https://github.com/affaan-m/ecc) &nbsp;·&nbsp; 🌐 **Website:** [ecc.tools](https://ecc.tools)

```bash
npx ecc-universal setup     # guided setup for your agent

# or, inside Claude Code
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc@ecc
```

`plugin` · `agents` · `skills` · `security`

<br>

#### 🚀 Aperant (Auto Claude)

<a href="https://github.com/AndyMik90/Aperant">
  <img src="https://raw.githubusercontent.com/AndyMik90/Aperant/develop/.github/assets/Auto-Claude-Kanban.png" alt="Aperant Kanban board" width="700">
</a>

A desktop app (formerly "Auto Claude") for autonomous multi-agent coding: describe a goal and agents plan, implement and validate it, with up to 12 agent terminals running in parallel from a Kanban board.
Each task works in its own git worktree so your main branch stays safe, with a built-in QA loop, AI-assisted merging, memory across sessions, and GitHub/GitLab/Linear integration.

⭐ [![GitHub stars](https://img.shields.io/github/stars/AndyMik90/Aperant?style=social)](https://github.com/AndyMik90/Aperant/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [AndyMik90/Aperant](https://github.com/AndyMik90/Aperant) &nbsp;·&nbsp; 🌐 **Website:** [aperant.com](https://aperant.com) &nbsp;·&nbsp; 📦 **Downloads:** [Releases](https://github.com/AndyMik90/Aperant/releases)

```bash
# Needs a Claude Pro/Max subscription and Claude Code
npm install -g @anthropic-ai/claude-code
# then download the app for Mac, Windows or Linux from Releases
```

> ℹ️ The current 2.x app is stable but in maintenance mode; version 3.0 is being rebuilt.

`agents` · `parallel` · `kanban` · `claude-code`

<br>

#### 🎀 Ponytail

<a href="https://github.com/dietrichgebert/ponytail">
  <img src="https://raw.githubusercontent.com/dietrichgebert/ponytail/main/assets/v5/hero.jpg" alt="Ponytail" width="700">
</a>

Makes your AI agent think like the laziest senior dev in the room: pick the simplest solution that works, because the best code is the code you never wrote.
In the author's Claude Code benchmarks it cut code by 53% and tokens by 45%, while still shipping tests for risky logic.

⭐ [![GitHub stars](https://img.shields.io/github/stars/dietrichgebert/ponytail?style=social)](https://github.com/dietrichgebert/ponytail/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [dietrichgebert/ponytail](https://github.com/dietrichgebert/ponytail) &nbsp;·&nbsp; 🌐 **Website:** [ponytail.dev](https://ponytail.dev) &nbsp;·&nbsp; 📘 **Cursor & other agents:** [INSTALL.md](https://github.com/dietrichgebert/ponytail/blob/main/INSTALL.md)

```text
# Claude Code
/plugin marketplace add DietrichGebert/ponytail
/plugin install ponytail@ponytail
```

`skill` · `simplicity` · `less-code` · `tokens`

<br>

#### 📉 Headroom

<a href="https://github.com/headroomlabs-ai/headroom">
  <img src="https://raw.githubusercontent.com/headroomlabs-ai/headroom/main/HeadroomDemo-Fast.gif" alt="Headroom compressing agent context" width="700">
</a>

Compresses everything your AI agent reads (tool outputs, logs, files, RAG chunks and chat history) before it reaches the LLM, so you get the same answers with fewer input tokens.
Measured savings are about 20–57% for coding agents and 60–95% for JSON and logs; it runs locally as a Python/TypeScript library, a proxy, or an MCP server.

⭐ [![GitHub stars](https://img.shields.io/github/stars/headroomlabs-ai/headroom?style=social)](https://github.com/headroomlabs-ai/headroom/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) &nbsp;·&nbsp; 📖 **Docs:** [docs.headroomlabs.ai](https://docs.headroomlabs.ai/docs)

```bash
# Coding agents (Claude Code, Cursor, Codex...) — no code changes
uv tool install --python 3.13 "headroom-ai[all]"
headroom wrap claude        # or: cursor | codex | copilot | aider

# Inside your own app
pip install headroom-ai
```

`tokens` · `compression` · `proxy` · `mcp`

<br>

### 🧪 Testing & Web Automation

#### 🎭 Playwright Skill

Lets your coding agent write and run custom Playwright scripts on the fly, from simple page checks to multi-step flows, with a visible browser by default.
Returns screenshots and console output, so you can just ask "test the signup flow" or "check for broken links".

⭐ [![GitHub stars](https://img.shields.io/github/stars/lackeyjb/playwright-skill?style=social)](https://github.com/lackeyjb/playwright-skill/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [lackeyjb/playwright-skill](https://github.com/lackeyjb/playwright-skill) &nbsp;·&nbsp; 🎭 **Official alternative:** [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)

```bash
npx skills add lackeyjb/playwright-skill --skill playwright-skill --global --yes
npm run setup   # run inside the installed skill folder
```

`skill` · `playwright` · `testing` · `browser-automation`

<br>

#### 🕷 Scrapling

<a href="https://github.com/D4Vinci/Scrapling">
  <img src="https://raw.githubusercontent.com/D4Vinci/Scrapling/main/docs/assets/cover_light.svg" alt="Scrapling" width="600">
</a>

A Python web scraping framework with fast HTTP requests, stealth browsers, smart parsing and concurrent crawling (spiders, proxy rotation, retries, pause/resume) in one library.
Use it from Python, the terminal, or your AI agent through its MCP server and Agent Skill, from grabbing a few fields to exporting a whole site as clean Markdown.

⭐ [![GitHub stars](https://img.shields.io/github/stars/D4Vinci/Scrapling?style=social)](https://github.com/D4Vinci/Scrapling/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) &nbsp;·&nbsp; 📖 **Docs:** [scrapling.readthedocs.io](https://scrapling.readthedocs.io/en/latest/)

```bash
pip install scrapling            # core library
pip install "scrapling[ai]"      # MCP server for AI agents
scrapling install                # only needed for browser fetchers
```

`python` · `scraping` · `mcp` · `crawler`

<br>

### 🔐 Security & Reverse Engineering

#### 🛡 PentAGI

<a href="https://youtu.be/R70x5Ddzs1o">
  <img src="https://img.youtube.com/vi/R70x5Ddzs1o/hqdefault.jpg" alt="PentAGI overview video" width="560">
</a>

A self-hosted, open-source team of AI agents that runs penetration tests on its own: describe a target and goal, and it plans the work, runs 20+ tools like nmap, Metasploit and sqlmap in an isolated Docker sandbox, and writes a report.
Works with 10+ cloud LLM providers or local models through Ollama, remembers past findings, and has REST and GraphQL APIs; use it only on systems you're authorized to test.

⭐ [![GitHub stars](https://img.shields.io/github/stars/vxcontrol/pentagi?style=social)](https://github.com/vxcontrol/pentagi/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) &nbsp;·&nbsp; 🌐 **Website:** [pentagi.com](https://pentagi.com) &nbsp;·&nbsp; 🎥 **Overview:** [YouTube](https://youtu.be/R70x5Ddzs1o)

```bash
# Docker Compose quick start (an interactive installer is also on pentagi.com)
curl -o .env https://raw.githubusercontent.com/vxcontrol/pentagi/master/.env.example
curl -O https://raw.githubusercontent.com/vxcontrol/pentagi/master/docker-compose.yml
# add your LLM API key to .env, then:
docker compose up -d
```

`security` · `pentest` · `ai-agents` · `docker`

<br>

#### 🔬 REA

<a href="https://github.com/morluto/rea">
  <img src="https://raw.githubusercontent.com/morluto/rea/main/docs/assets/rea-hopper-analysis.png" alt="REA analyzing a binary" width="700">
</a>

REA ("Reverse Engineer Anything") is one MCP server that lets your agent inspect native binaries, JavaScript and Electron apps, .NET assemblies and websites without their source code.
See a feature you like in another app, ask your agent to investigate it, and get an evidence-backed explanation of how it works, all analyzed locally.

⭐ [![GitHub stars](https://img.shields.io/github/stars/morluto/rea?style=social)](https://github.com/morluto/rea/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [morluto/rea](https://github.com/morluto/rea) &nbsp;·&nbsp; 🌐 **Website:** [rea.tools](https://rea.tools)

```bash
npx rea-agents setup
```

`mcp` · `reverse-engineering` · `binaries` · `analysis`

<br>

#### 🤖 Android Reverse Engineering Skill

A Claude Code skill that decompiles Android APK, XAPK, JAR and AAR files and extracts the HTTP APIs the app uses (Retrofit and OkHttp endpoints, hardcoded URLs, auth headers and tokens) without the original source.
It first fingerprints the app (Flutter, React Native, native Kotlin), recovers original Kotlin class names from R8-obfuscated builds, and traces calls from screens down to network requests.

⭐ [![GitHub stars](https://img.shields.io/github/stars/SimoneAvogadro/android-reverse-engineering-skill?style=social)](https://github.com/SimoneAvogadro/android-reverse-engineering-skill/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill)

```text
# Needs Java JDK 17+ and jadx (brew install jadx)
/plugin marketplace add SimoneAvogadro/android-reverse-engineering-skill
/plugin install android-reverse-engineering@android-reverse-engineering-skill

/decompile path/to/app.apk
```

`android` · `apk` · `reverse-engineering` · `api-extraction`

<br>

#### 🧭 Reverse Skill

<a href="https://github.com/zhaoxuya520/reverse-skill">
  <img src="https://cdn.jsdelivr.net/gh/webkubor/free-imgbed@main/reverse-skill/reverse-skill.webp" alt="reverse-skill" width="700">
</a>

A skill "router" pack for reverse engineering, authorized penetration testing and security research: when your agent meets an APK, binary, obfuscated JS, CTF challenge or pentest target, it picks the right playbook and tools.
Checks which tools you have (jadx, apktool, Frida, Ghidra, IDA, Burp), follows a repeatable workflow with evidence and reports, and builds up a reusable knowledge base; works with Claude Code, Cursor, Codex and Kiro.

⭐ [![GitHub stars](https://img.shields.io/github/stars/zhaoxuya520/reverse-skill?style=social)](https://github.com/zhaoxuya520/reverse-skill/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)

```bash
# Needs Java JDK, Node.js 22.12+ and Python 3
git clone https://github.com/zhaoxuya520/reverse-skill.git && cd reverse-skill
bash skills/scripts/refresh-tool-index.sh   # detects installed tools (Windows: .ps1 version)
```

> ⚠️ Only use on apps and systems you own or are authorized to test.

`security` · `reverse-engineering` · `ctf` · `pentest`

<br>

### 🎙 AI Voice & Audio

#### 🗣 OmniVoice

<a href="https://github.com/k2-fsa/OmniVoice">
  <img src="https://zhu-han.github.io/omnivoice/pics/omnivoice.jpg" alt="OmniVoice" width="700">
</a>

An open-source, state-of-the-art text-to-speech model that clones a voice from a short sample and speaks 600+ languages, the widest coverage of any zero-shot TTS model.
Supports voice design (gender, age, pitch, accent, whisper), non-verbal sounds like `[laughter]`, and runs up to 40x faster than real time on GPU or Apple Silicon.

⭐ [![GitHub stars](https://img.shields.io/github/stars/k2-fsa/OmniVoice?style=social)](https://github.com/k2-fsa/OmniVoice/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [k2-fsa/OmniVoice](https://github.com/k2-fsa/OmniVoice) &nbsp;·&nbsp; 🤗 **Try online:** [Hugging Face Space](https://huggingface.co/spaces/k2-fsa/OmniVoice) &nbsp;·&nbsp; 🎧 **Demos:** [Demo page](https://zhu-han.github.io/omnivoice)

```bash
pip install torch==2.8.0 torchaudio==2.8.0   # Apple Silicon (NVIDIA: use the CUDA build)
pip install omnivoice
omnivoice-demo --ip 0.0.0.0 --port 8001      # local web UI
```

`tts` · `voice-cloning` · `multilingual` · `python`

<br>

### 💼 Career & Job Search

#### 🎯 Career-Ops

<a href="https://github.com/career-ops-hq/career-ops">
  <img src="https://raw.githubusercontent.com/career-ops-hq/career-ops/main/docs/demo.gif" alt="Career-Ops demo" width="700">
</a>

An open-source AI job search agent that scans job boards, checks a posting is still open, and scores each job 1–5 against your CV before you apply.
It tailors an ATS-friendly resume and cover letter, drafts your answers, preps you for interviews and tracks applications, all locally; you still press Submit.

⭐ [![GitHub stars](https://img.shields.io/github/stars/career-ops-hq/career-ops?style=social)](https://github.com/career-ops-hq/career-ops/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) &nbsp;·&nbsp; 🌐 **Website:** [career-ops.org](https://career-ops.org)

```bash
npx @santifer/career-ops init   # works in Claude Code, Codex, OpenCode and other AI CLIs
```

`job-search` · `resume` · `ats` · `interview-prep`

<br>

#### 📝 AI Job Search

<a href="https://github.com/ai-job-search-dev/ai-job-search">
  <img src="https://raw.githubusercontent.com/ai-job-search-dev/ai-job-search/master/assets/readme/hero.svg" alt="AI Job Search" width="700">
</a>

A job application framework built on Claude Code: fill in your profile once, then use `/scrape`, `/apply` and `/interview` to evaluate postings, tailor your CV, write cover letters and prepare for interviews.
Built by a geophysicist who used it to get hired as an AI engineer; it runs on your machine and you keep your own private copy of the repo.

⭐ [![GitHub stars](https://img.shields.io/github/stars/ai-job-search-dev/ai-job-search?style=social)](https://github.com/ai-job-search-dev/ai-job-search/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) &nbsp;·&nbsp; 🎥 **Walkthrough:** [YouTube](https://www.youtube.com/watch?v=HoVxjMNFYv4)

```bash
# Needs Claude Code, Python 3.10+, Bun and LaTeX
gh repo clone ai-job-search-dev/ai-job-search && cd ai-job-search
python3 tools/install_portal_clis.py
claude    # then run /setup to fill in your profile
```

> ⚠️ Keep your copy **private**: `/setup` writes your personal details into the repo, and GitHub forks of public repos are always public.

`job-search` · `claude-code` · `cv` · `cover-letter`

<br>

### 🗂️ Productivity & Resources

#### 📸 Claude Photo Sorter

<a href="https://github.com/kairothq/claude-photo-sorter">
  <img src="https://raw.githubusercontent.com/kairothq/claude-photo-sorter/0d08676b52eceeb06ed8a74c412b2e986a289f4c/docs/preview.gif" alt="Claude Photo Sorter dashboard sorting a camera roll" width="700">
</a>

Point Claude at your camera roll and it looks at every photo and video, sorts them into folders like Selfies, Food, Travel and Screenshots, and moves duplicates to a `_Review` folder.
It runs locally with a live dashboard, never touches your originals, and uses your Claude plan with no API key.

⭐ [![GitHub stars](https://img.shields.io/github/stars/kairothq/claude-photo-sorter?style=social)](https://github.com/kairothq/claude-photo-sorter/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [kairothq/claude-photo-sorter](https://github.com/kairothq/claude-photo-sorter) &nbsp;·&nbsp; 🚀 **Setup:** run `claude`, then paste `Set up and open https://github.com/kairothq/claude-photo-sorter`

`photos` · `duplicates` · `local` · `dashboard`

<br>

#### 📥 LibreGet

<a href="https://github.com/OpenSelena/libreget">
  <img src="https://raw.githubusercontent.com/OpenSelena/libreget/main/assets/readme/hero.png" alt="LibreGet download manager" width="700">
</a>

A free, open-source desktop download manager for YouTube, Instagram, X, TikTok, Pinterest, Udemy/Hotmart courses and 1,800+ other sites: paste a link, pick a quality, click download.
Runs on yt-dlp and FFmpeg (installed automatically), adds transcription, conversion and 158 built-in tools, and includes an MCP server so Cursor or Claude Code can queue downloads; no account, ads or tracking.

⭐ [![GitHub stars](https://img.shields.io/github/stars/OpenSelena/libreget?style=social)](https://github.com/OpenSelena/libreget/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [OpenSelena/libreget](https://github.com/OpenSelena/libreget) &nbsp;·&nbsp; 📦 **Downloads:** [Releases](https://github.com/OpenSelena/libreget/releases)

```bash
brew install --cask OpenSelena/tap/libreget    # macOS
winget install -e --id OpenSelena.LibreGet     # Windows
# MCP server: enable in the app under Tools → AI → MCP server
```

> ⚠️ Only download content you have the right to save, and respect each site's terms.

`downloader` · `yt-dlp` · `desktop-app` · `mcp`

<br>

#### 🌍 Website Downloader

<a href="https://github.com/AhmadIbrahiim/Website-downloader">
  <img src="https://raw.githubusercontent.com/AhmadIbrahiim/Website-downloader/master/public/Record.gif" alt="Website Downloader demo" width="700">
</a>

Downloads the complete front-end of any website (HTML, JavaScript, stylesheets and images) and sends it back to you as a zip, with links rewritten so it works offline.
Under the hood it runs `wget --mirror` and zips the result; handy for studying a site's structure or keeping an offline copy.

⭐ [![GitHub stars](https://img.shields.io/github/stars/AhmadIbrahiim/Website-downloader?style=social)](https://github.com/AhmadIbrahiim/Website-downloader/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [AhmadIbrahiim/Website-downloader](https://github.com/AhmadIbrahiim/Website-downloader) &nbsp;·&nbsp; 🌐 **Live demo:** [website-downloader.onrender.com](https://website-downloader.onrender.com)

```bash
brew install wget
git clone https://github.com/AhmadIbrahiim/Website-downloader.git && cd Website-downloader
npm install && npm start      # open http://localhost:3000
```

> ⚠️ It saves only the public front-end files, not server code; respect each site's copyright and terms.

`downloader` · `wget` · `offline` · `nodejs`

<br>

#### 📄 OfficeCLI

<a href="https://github.com/iOfficeAI/OfficeCLI">
  <img src="https://raw.githubusercontent.com/iOfficeAI/OfficeCLI/main/assets/ppt-process.webp" alt="AI agent building a PowerPoint deck with OfficeCLI" width="700">
</a>

An open-source Office suite built for AI agents: one small binary that lets Cursor, Claude Code and other agents read, create and edit Word, Excel and PowerPoint files, with no Microsoft Office installed.
It renders documents to HTML or PNG so the agent can see the result and fix it, and has a live browser preview (`officecli watch`) that updates as each slide or cell changes.

⭐ [![GitHub stars](https://img.shields.io/github/stars/iOfficeAI/OfficeCLI?style=social)](https://github.com/iOfficeAI/OfficeCLI/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [iOfficeAI/OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) &nbsp;·&nbsp; 🌐 **Website:** [officecli.ai](https://officecli.ai) &nbsp;·&nbsp; 🖥 **GUI app:** [AionUi](https://github.com/iOfficeAI/AionUi)

```bash
brew install officecli      # or: npm install -g @officecli/officecli
officecli install           # adds the officecli skill to Cursor, Claude Code, Copilot...

officecli create deck.pptx && officecli watch deck.pptx   # live preview in the browser
```

`office` · `pptx` · `xlsx` · `docx`

<br>

#### 🆓 Free for Dev

<a href="https://github.com/ripienaar/free-for-dev">
  <img src="https://raw.githubusercontent.com/ripienaar/free-for-dev/0b1bd15975ff685d02e62eeef17c3f3638f3618e/logo.webp" alt="free-for.dev logo" width="300">
</a>

A community-curated list, built by 1,600+ contributors, of SaaS, PaaS and IaaS services that offer a real free tier (not just a trial) for developers.
Covers cloud, CI/CD, databases, email, DNS, CDN, monitoring, auth and more, so you can find free infrastructure for a project in one place.

⭐ [![GitHub stars](https://img.shields.io/github/stars/ripienaar/free-for-dev?style=social)](https://github.com/ripienaar/free-for-dev/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) &nbsp;·&nbsp; 🌐 **Website:** [free-for.dev](https://free-for.dev)

`free-tier` · `saas` · `cloud` · `devops`

<br>

#### 🌐 Public APIs

One of the most-starred repos on GitHub: a community-curated list of free APIs across 50+ categories like weather, finance, maps, movies, sports, AI, health and open data.
Each entry shows whether it needs an API key, supports HTTPS and allows CORS, so it's handy for finding data for side projects, demos and mock app screens.

⭐ [![GitHub stars](https://img.shields.io/github/stars/public-apis/public-apis?style=social)](https://github.com/public-apis/public-apis/stargazers) &nbsp;·&nbsp; 🔗 **Repo:** [public-apis/public-apis](https://github.com/public-apis/public-apis)

`apis` · `free` · `open-data` · `resources`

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

<div align="center">

**Made with ❤️ for faster Flutter development**

</div>
