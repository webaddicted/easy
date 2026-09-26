# EasyLife - Complete Development Guide

A comprehensive guide for Android and iOS app development, deployment, and resources. This documentation covers everything from initial project setup to final app store submission for both Android and iOS platforms. It includes detailed Flutter commands, iOS configuration steps, Android Play Store requirements, and essential development tools. Whether you're a beginner or experienced developer, this guide provides step-by-step instructions for mobile app development, testing, and deployment processes. From CocoaPods installation to Firebase configuration, from permission setup to certificate generation - everything you need to know for successful mobile app development.

## Tags
`android` `ios` `flutter` `development` `mobile-app` `app-store` `play-store` `deployment` `testing` `cocoapods` `xcode` `android-studio` `dart` `firebase` `permissions` `certificates` `provisioning` `build` `release` `debug` `ui-design` `resources`

## WIFI ADB
      adb kill-server && adb start-server && adb connect 192.168.1.6:40445

Pair with device 

      adb kill-server && adb start-server && adb pair 192.168.1.6:42261 843823


---

## 📱 Android App Store Requirements

### Essential Information
1. App Name - Your application name
2. Package Name - Unique identifier (e.g., com.yourcompany.appname)
3. Short Description - 80 characters maximum
4. Long Description - Up to 4000 words
5. App Icon - 512×512px and 1024×500px
best size for both (1080*2460px)
6. Mobile Screenshots - 720×1600px (2-8 screenshots)
7. Tablet Screenshots - 1080×1920px (2-8 screenshots)
8. Email - Developer contact email
9. Mobile Number - Developer contact number
10. Privacy Policy URL - Required for app approval
11. App Category - Select appropriate category
12. Login Details - For Play Store testing
13. Account Deletion URL - Required for user data management
14. Features - List features like photo/video upload, webview, location, file upload, financial transactions, etc.

### Screenshot Requirements
- Format: PNG or JPEG
- Size: Up to 8 MB each
- Aspect Ratio: 16:9 or 9:16
- Dimensions: Between 320px and 3,840px per side

## 🧪 Android Closed Testing Details

### Testing Questions & Answers

How did you recruit users for your closed test? Friends and family members helped me test my app.

How easy was it to recruit testers for your app? Easy

Describe the engagement you received from testers Most of my testers have tested all the features.

Provide a summary of the feedback that you received I collected feedback through the Play Store section. Most testers were happy to have the app on their devices.

Who is the intended audience of your app? Anyone who wants to translate text, speech, or images to Telugu language or vice versa.

Describe how your app provides value to users My app is useful for end users. It's free and easy to use.

How many installs in first year? 10k-100k

What changes did you make to your app based on what you learned during closed testing? Fixed UI issues for battery saver mode.

How did you decide that your app is ready for production? All features were tested thoroughly. No issues or crashes were found during closed testing.
      
---

## 🚀 Essential Flutter Commands

### Project Setup & Creation
```bash
# Create new Flutter project
flutter create my_app

# Create project with specific platforms
flutter create --platforms android,ios,web,macos,windows my_app

# Create iOS project with Swift
flutter create -i swift --platforms ios my_app

# Add platforms to existing project
flutter create --platforms web .
flutter create --platforms android,ios,web,macos,windows .
```

### Development Commands
```bash
# Run app in debug mode
flutter run

# Run app in release mode
flutter run --release

# Run app on specific device
flutter run -d device_id

# Run app with specific flavor
flutter run --flavor production

# Hot reload (press 'r' in terminal)
# Hot restart (press 'R' in terminal)
```

### Building Applications
```bash
# Build APK for Android
flutter build apk

# Build APK with specific flavor
flutter build apk --flavor production

# Build App Bundle for Play Store
flutter build appbundle

# Build iOS app
flutter build ios

# Build iOS app for release
flutter build ios --release

# Build web app
flutter build web

# Build web app for release
flutter build web --release

# Build macOS app
flutter build macos

# Build Windows app
flutter build windows

# Build Linux app
flutter build linux
```

### Package Management
```bash
# Get packages
flutter pub get

# Upgrade packages
flutter pub upgrade

# Add package
flutter pub add package_name

# Remove package
flutter pub remove package_name

# Generate code (for build_runner)
flutter pub run build_runner build

# Clean and regenerate
flutter pub run build_runner build --delete-conflicting-outputs
```

### Testing Commands
```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/widget_test.dart

# Run tests with coverage
flutter test --coverage

# Run integration tests
flutter test integration_test/
```

### Device Management
```bash
# List connected devices
flutter devices

# List available emulators
flutter emulators

# Launch emulator
flutter emulators --launch emulator_id

# Enable web support
flutter config --enable-web

# Enable desktop support
flutter config --enable-macos-desktop
flutter config --enable-windows-desktop
flutter config --enable-linux-desktop
```

### Debugging & Analysis
```bash
# Analyze code
flutter analyze

# Check for issues
flutter doctor

# Check doctor with verbose output
flutter doctor -v

# Clean project
flutter clean

# Get Flutter version
flutter --version

# Upgrade Flutter
flutter upgrade
```

### Firebase Integration
```bash
# Configure Firebase
flutterfire configure

# Configure for specific platforms
flutterfire configure --platforms=android,ios,web
```

---

## 🍎 iOS Development Guide

### App Store Connect Requirements

#### Account Information
- Name - Developer name
- Date of Birth - Required for verification
- Email - Primary contact email
- Mobile Number - Contact number
- UPI - Payment method
- Address - Physical address

#### App Store Assets
- iOS IPA File - Upload your built application
- Screenshots - Multiple sizes required:
  - 6.5" Screenshots: 1242×2688px (4-10 images)
  - 6.9" Screenshots: 1320×2868px (4-10 images)
  - 13" Screenshots: 2064×2752px (4-10 images)
- App Description - 170 characters maximum
- Long Description - Up to 4000 characters
- Keywords - For App Store optimization
- Support URL - Customer support link
- App Logo - 1800×1200px
- Contact Information - Name, number, email
- App Store Credentials - For testing purposes
- Privacy Policy URL - Required for approval

### iOS Setup Process

#### Step 1: Project Setup
```bash
# Remove iOS folder and recreate
rm -rf ios
flutter create -i swift --platforms ios .
    flutter create --platforms web .
```

#### Step 2: CocoaPods Installation
```bash
# Install CocoaPods
    sudo gem install cocoapods
    sudo gem install activesupport -v 6.1.7.7

# Verify installation
    ruby -v
    gem -v
    gem update --system
```

#### Step 3: Pod Management
```bash
# Navigate to iOS folder
cd ios

# Install pods
pod install
    pod clean 
    pod install
    pod update

# If Podfile doesn't exist
pod init
pod install
```

#### Step 4: Environment Setup
```bash
# Add Flutter to PATH
export PATH="$PATH:/Users/mac/Desktop/flutter/bin"
export PATH="$PATH:/Users/deepak.sharma/flutter/bin"

# Build iOS app
    flutter build ios
```

#### Step 5: Xcode Configuration
If build fails, provide full access to Xcode:
1. Go to System Preferences → Security & Privacy → Privacy
2. Grant access to Terminal and Xcode
3. Add build script in Xcode:
   ```
   /bin/sh "$FLUTTER_ROOT/packages/flutter_tools/bin/xcode_backend.sh" build
   ```
   Location: Runner → Build Phases → Run Script

#### Step 6: Firebase Configuration
```bash
# Configure Firebase
flutterfire configure

# Recreate iOS folder if needed
    flutter create -i swift --platforms ios .
    flutter create --platforms android,ios,web,macos,windows .
```
    
#### Step 7: Build Commands
```bash
# Build for different platforms
    flutter build ios
    flutter build apk
    flutter build web --release

# Run in release mode
    flutter run --release 
```

### Migration & Code Generation
- Flutter Migration: [Dart 3 Migration Guide](https://dart.dev/resources/dart-3-migration)
- Code Generation: `flutter pub run build_runner build`

### iOS Permissions Configuration

#### Location Permissions
Add to `ios/Runner/Info.plist`:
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

#### Camera Permission
```xml
<key>NSCameraUsageDescription</key>
<string>This app uses Camera to customize their profile picture. This information is not shared anywhere.</string>
```

#### Photos & Microphone Permissions
```xml
<key>NSMicrophoneUsageDescription</key>
<string>This app require permission to access microphone</string>
<key>NSPhotoLibraryAddUsageDescription</key>
<string>This app uses Camera to customize their profile picture. This information is not shared anywhere</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>This app uses Camera to customize their profile picture. This information is not shared anywhere</string>
```


### Update Pod File (In Bottom)

        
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

### Certificate Generate

   * [iOS Profile and Certificate Generate](https://www.youtube.com/watch?v=wSt8VSwwuIs)
     
    Open keychain in mac -> click on top left -> keychain certificate -> certificate assistance -> Request a certificate from a certificate authority click -> type gmail and save to disk continue.
    Open https://developer.apple.com/account/resources/profiles/add
    And open profile -> generate profile -> App Store Connect Disruption -> Select Apple ID (if app id is not create then create app id-> provide appname and bundle id in explicit-> continue-> register-> now again open profile and add then you find app id) -> create certificate - > Select Apple Disruption -> Upload keychain wala Certificate Signing Request (CSR) -> continue -> download distribution.cer file.
    Double click on download Certificate this will open keychain now in key chain login and certificate top right your certificate is showing.
    If provisioning certificate is not download then again go to profile and generate with name EzeerideProvisioningProfile

    Now create app with bundle id name.
    

---

### iOS Icon Generator (Drag & Drop runner -> Assets)

[App Icon](https://www.appicon.co/)

### Developer Account 
[Apple Developer Account](https://developer.apple.com/account)

[Apple Support](https://getsupport.apple.com/products)


## Other Assets

### UI Design Library

   * [Awesome Android](https://github.com/vimalcvs/Awesome-Android-UI#UI)

### Coding library

   * [Awesome Code](https://github.com/JStumpp/awesome-android)


### Image Resources

   * [icons8](https://icons8.com/illustrations)
   * [undraw](https://undraw.co/illustrations)

### Convert Video into GIF
 
  * [Video to GIF](https://www.onlineconverter.com/video-to-gif)
  * [Video to GIF](https://hnet.com/video-to-gif)
  * [Tinypng Compress Image](https://tinypng.com/)
  * [Resize Image](https://resizeimage.com/)
  * [Multiple Resize Image](https://bulkresizephotos.com/en?type=exact&width=1242&height=2688)
  * [Logo Creator](https://www.freelogoservices.com/)
  * [App Logo](https://app.logo.com/editor/preview?editing_logo=logo_8ac6ce10-7d5c-41f1-8843-c54e08548d19&logo=logo_8ac6ce10-7d5c-41f1-8843-c54e08548d19)
  * [Png Image Crop](https://onlinepngtools.com/crop-png)
  * [Image Create For PlayStore](https://www.appstorescreenshot.com/)
  * [Merge Image Horizontally](https://www.filesmerge.com/merge-images)
  * [Mail Testing: Mailinator](https://www.mailinator.com/)
  * [Mail Testing: Yopmail](https://yopmail.com/en/wm)
  * [OTP Testing: receivefreesms](http://receivefreesms.com/)
  * [OTP Testing: freeonlinephone](https://www.freeonlinephone.org/)
  * [Diawi: Apk upload and link](https://www.diawi.com/)
  * [Ads Mob](https://admob.google.com/home/)
  * [For Ads File](https://www.app-ads-txt.com/appadstxt/edit)
  * [mockable: Mock API](https://www.mockable.io/a/#/space/demo5424678/rest)
  * [Vysor: screen share mocable](https://www.vysor.io/download/)
  * [Charles To Check API Call](https://www.charlesproxy.com/download/)
        Connect with same ip then open in mobile : chls.pro/ssl download CA certification and install in mobile in CA certificate.
        Setup: 
          SSL Proxy add * and enable
          MacOS proxy disable
          Allow listing enable and add *
    
  * [Mock Location](https://play.google.com/store/apps/details?id=ru.gavrikov.mocklocations&hl=en_IN&gl=US)

## Beautiful UI design

  * [UI](https://github.com/lohanidamodar/flutter_ui_challenges)
  * [Awesome Flutter UI](https://github.com/basarozcan/awesome-flutter)
  * [Flutter Design](https://github.com/Solido/awesome-flutter)
  * [Design](https://github.com/avirias/awesome-flutter)
  * [Flutter UI](https://github.com/avirias/flutter_ui_challenges)
  * [UI Kit](https://github.com/avirias/Flutter-UI-Kit)
  * [Flutter packages](https://github.com/leisim/awesome-flutter-packages)
  * [UI Templates](https://github.com/mitesh77/Best-Flutter-UI-Templates)
  * [UI Design Page](https://github.com/basarozcan/awesome-flutter)
  * [UI Design Pages](https://github.com/kalismeras61/flutter_awesome_design_pages)
  * [Flutter Apps](https://github.com/pacifio/flutter_apps)



## Free Software for android and mac and windows
  * [Free Software](https://filecr.com/en/?id=666012000000)
  * [DiskGenius For Partition](https://filecr.com/windows/diskgenius/)
  * [Whatsapp Web Blur Extension](https://wawplus.com)
  * [ublock](https://chromewebstore.google.com/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm)
  * [FlashCart](https://chromewebstore.google.com/detail/flashcart/behajodknfkalocmakpbpapalblbinok)
  * [QuillBot](https://chromewebstore.google.com/detail/quillbot-ai-writing-and-g/iidnbdjijdkbmajdffnidomddglmieko)
  * [Flipkart & Amazon Flash Sale](https://chromewebstore.google.com/detail/flipkart-amazon-flash-sal/jdndlnfepifglbjmdmplkjlohafgjfak)
  * 

## Code AI
  * [Chat Gpt](https://chat.openai.com/)
  * [Cursor](https://www.cursor.com/)
  * [Deepseek](https://chat.deepseek.com/)
  * [Claude](https://claude.ai/new)

## Development Tool
  * [Firebase Console: Analytic, Auth, Crashlatic, Notification](https://console.firebase.google.com/?pli=1)
  * [Posthog: Analytic](https://us.posthog.com/project)
  * [Appsflyer: Events](https://hq1.appsflyer.com/apps)
  * [Supabase: Auth, Database, storage](https://supabase.com/dashboard)
  * [Resend: Send Mail](https://resend.com/emails)
  * [Vercel: Deployment](https://vercel.com/)
  * [Clerk: Authentication](https://dashboard.clerk.com/apps)
  * [GitHub:Version Control](https://github.com/)
  * [Stitch: Design](https://stitch.withgoogle.com/)
    
    
## Chrome Extension
  * Free VPN & Proxy For Chrome - VPNLY
  * GoFullPage - Full Page Screen Capture
  * Medium Unlock
  * Price History - Price Tracker
  * uBlock Origin Lite
  * WA Web Plu
  * WebCRX
    
    


