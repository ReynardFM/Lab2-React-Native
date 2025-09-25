# Project Structure

## Folder Organization
- `src/components/` - Reusable UI components
- `src/screens/` - Screen components
- `src/services/` - API and configuration services
- `src/utils/` - Utility functions
- `src/constants/` - App constants

## Development Scripts
- `npm run dev:android` - Start development for Android
- `npm run lint` - Check code quality
- `npm run format` - Format code

## Environment Configuration
- Development: `.env.development`
- Production: `.env.production`

## Project Tree
Lab2
├── .bundle/
├── .git/
├── .vscode/
├── __tests__/
│   └── App.test.tsx
├── android/
│   ├── app/
│   │   ├── src/
│   │   │   └── main/
│   │   │       ├── java/
│   │   │       │   └── com/
│   │   │       │       └── lab2/
│   │   │       │           ├── MainActivity.kt
│   │   │       │           └── MainApplication.kt
│   │   │       ├── res/
│   │   │       │   ├── drawable/
│   │   │       │   │   └── rn_edit_text_material.xml
│   │   │       │   ├── mipmap-hdpi/
│   │   │       │   │   ├── ic_launcher.png
│   │   │       │   │   └── ic_launcher_round.png
│   │   │       │   ├── mipmap-mdpi/
│   │   │       │   │   ├── ic_launcher.png
│   │   │       │   │   └── ic_launcher_round.png
│   │   │       │   ├── mipmap-xhdpi/
│   │   │       │   │   ├── ic_launcher.png
│   │   │       │   │   └── ic_launcher_round.png
│   │   │       │   ├── mipmap-xxhdpi/
│   │   │       │   │   ├── ic_launcher.png
│   │   │       │   │   └── ic_launcher_round.png
│   │   │       │   ├── mipmap-xxxhdpi/
│   │   │       │   │   ├── ic_launcher.png
│   │   │       │   │   └── ic_launcher_round.png
│   │   │       │   └── values/
│   │   │       │       ├── strings.xml
│   │   │       │       └── styles.xml
│   │   │       └── AndroidManifest.xml
│   │   ├── build.gradle
│   │   ├── debug.keystore
│   │   └── proguard-rules.pro
│   ├── gradle/
│   │   └── wrapper/
│   │       ├── gradle-wrapper.jar
│   │       └── gradle-wrapper.properties
│   ├── build.gradle
│   ├── gradle.properties
│   ├── gradlew
│   ├── gradlew.bat
│   └── settings.gradle
├── ios/
│   ├── Lab2/
│   │   ├── Images.xcassets/
│   │   │   ├── AppIcon.appiconset/
│   │   │   │   └── Contents.json
│   │   │   └── Contents.json
│   │   ├── AppDelegate.swift
│   │   ├── Info.plist
│   │   ├── LaunchScreen.storyboard
│   │   └── PrivacyInfo.xcprivacy
│   ├── Lab2.xcodeproj/
│   │   ├── project.pbxproj
│   │   └── xcshareddata/
│   │       └── xcschemes/
│   │           └── Lab2.xcscheme
│   ├── .xcode.env
│   └── Podfile
├── node_modules/
├── scripts/
│   └── dev_setup.bat
├── src/
│   ├── assets/
│   │   ├── fonts/
│   │   └── images/
│   ├── components/
│   │   ├── common/
│   │   │   └── Header.js
│   │   ├── forms/
│   │   └── index.js
│   ├── constants/
│   │   └── Colors.js
│   ├── context/
│   ├── hooks/
│   ├── navigation/
│   ├── screens/
│   │   ├── Auth/
│   │   ├── Home/
│   │   │   └── HomeScreen.js
│   │   ├── Profile/
│   │   └── index.js
│   ├── services/
│   │   └── config.js
│   ├── styles/
│   └── utils/
│       └── helpers.js
├── .eslintignore
├── .eslintrc.js
├── .gitignore
├── .prettierignore
├── .prettierrc.js
├── .watchmanconfig
├── app.json
├── App.tsx
├── babel.config.js
├── Gemfile
├── index.js
├── jest.config.js
├── metro.config.js
├── package-lock.json
├── package.json
├── PROJECT_STRUCTURE.md
├── README.md
└── tsconfig.json