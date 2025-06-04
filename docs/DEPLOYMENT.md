# 部署指南 / Deployment Guide

## 🚀 部署概述 / Deployment Overview

本指南將協助您將 Flutter Firebase Google Authentication 應用程式部署到生產環境。
This guide will help you deploy the Flutter Firebase Google Authentication app to production.

## 📱 Android 部署 / Android Deployment

### 1. 準備發布金鑰 / Prepare Release Key

```bash
# 生成上傳金鑰
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias upload

# 取得 SHA-1 憑證指紋（用於 Firebase）
keytool -list -v -keystore ~/upload-keystore.jks -alias upload
```

### 2. 設定金鑰屬性 / Configure Key Properties

在 `android/key.properties` 中：
```properties
storePassword=your-keystore-password
keyPassword=your-key-password
keyAlias=upload
storeFile=/path/to/upload-keystore.jks
```

### 3. 更新 Firebase 設定 / Update Firebase Configuration

1. 在 Firebase Console 中添加發布版本的 SHA-1 憑證指紋
2. 下載新的 `google-services.json` 檔案
3. 替換 `android/app/google-services.json`

### 4. 建置 APK/AAB / Build APK/AAB

```bash
# 建置 APK
flutter build apk --release

# 建置 Android App Bundle (推薦用於 Play Store)
flutter build appbundle --release
```

### 5. 測試發布版本 / Test Release Build

```bash
# 安裝並測試發布版本
flutter install --release
```

## 🍎 iOS 部署 / iOS Deployment

### 1. Xcode 設定 / Xcode Configuration

1. 開啟 `ios/Runner.xcworkspace`
2. 選擇 Runner > Signing & Capabilities
3. 設定正確的 Team 和 Bundle Identifier
4. 確保 Bundle ID 與 Firebase 專案中的設定一致

### 2. 更新 Firebase 設定 / Update Firebase Configuration

1. 在 Firebase Console 中確認 iOS Bundle ID
2. 下載最新的 `GoogleService-Info.plist`
3. 在 Xcode 中替換該檔案

### 3. 設定 URL Schemes / Configure URL Schemes

在 `ios/Runner/Info.plist` 中確認：
```xml
<key>CFBundleURLTypes</key>
<array>
  <dict>
    <key>CFBundleURLName</key>
    <string>REVERSED_CLIENT_ID</string>
    <key>CFBundleURLSchemes</key>
    <array>
      <string>YOUR_REVERSED_CLIENT_ID</string>
    </array>
  </dict>
</array>
```

### 4. 建置 iOS 應用程式 / Build iOS App

```bash
# 建置 iOS 發布版本
flutter build ios --release

# 或者使用 Xcode 建置並上傳到 App Store
open ios/Runner.xcworkspace
```

## 🌐 Web 部署 / Web Deployment

### 1. 設定 Firebase Hosting / Configure Firebase Hosting

```bash
# 安裝 Firebase CLI
npm install -g firebase-tools

# 登入 Firebase
firebase login

# 初始化 Firebase Hosting
firebase init hosting
```

### 2. 建置 Web 版本 / Build Web Version

```bash
# 建置 Flutter Web
flutter build web --release

# 部署到 Firebase Hosting
firebase deploy --only hosting
```

### 3. 設定域名 / Configure Custom Domain

1. 在 Firebase Console > Hosting 中添加自訂域名
2. 設定 DNS 記錄指向 Firebase

## 🔧 環境配置 / Environment Configuration

### 開發環境 / Development Environment

```dart
// lib/config/environment.dart
class Environment {
  static const String flavor = String.fromEnvironment('FLAVOR', defaultValue: 'dev');
  
  static bool get isDevelopment => flavor == 'dev';
  static bool get isProduction => flavor == 'prod';
  
  static String get apiBaseUrl {
    switch (flavor) {
      case 'prod':
        return 'https://api.yourapp.com';
      default:
        return 'https://dev-api.yourapp.com';
    }
  }
}
```

### 建置命令 / Build Commands

```bash
# 開發環境
flutter build apk --release --dart-define=FLAVOR=dev

# 生產環境
flutter build apk --release --dart-define=FLAVOR=prod
```

## 📊 監控與分析 / Monitoring and Analytics

### 1. Firebase Crashlytics

```yaml
# pubspec.yaml
dependencies:
  firebase_crashlytics: ^3.4.8
```

```dart
// lib/main.dart
import 'package:firebase_crashlytics/firebase_crashlytics.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  
  // 設定 Crashlytics
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
  
  runApp(MyApp());
}
```

### 2. Firebase Analytics

```yaml
# pubspec.yaml
dependencies:
  firebase_analytics: ^10.7.4
```

```dart
// 記錄登入事件
FirebaseAnalytics.instance.logLogin(loginMethod: 'google');
```

## 🔍 效能優化 / Performance Optimization

### 1. 程式碼分割 / Code Splitting

```dart
// 延遲載入路由
Map<String, WidgetBuilder> routes = {
  '/profile': (context) => ProfileScreen(),
  '/settings': (context) => SettingsScreen(),
};
```

### 2. 圖片優化 / Image Optimization

```bash
# 壓縮圖片資源
flutter pub run flutter_launcher_icons:main
```

### 3. Bundle 大小優化 / Bundle Size Optimization

```bash
# 分析 APK 大小
flutter build apk --analyze-size

# 啟用 R8 混淆（預設已啟用）
flutter build apk --obfuscate --split-debug-info=build/app/outputs/symbols
```

## ✅ 部署檢查清單 / Deployment Checklist

### 部署前檢查 / Pre-deployment Checklist
- [ ] 所有測試通過
- [ ] Firebase 配置正確
- [ ] 安全規則已設定
- [ ] 效能測試完成
- [ ] 錯誤處理驗證

### Android 特定檢查 / Android Specific
- [ ] SHA-1 憑證已更新
- [ ] ProGuard 規則正確
- [ ] 權限設定適當
- [ ] 目標 API 級別正確

### iOS 特定檢查 / iOS Specific
- [ ] Bundle ID 正確
- [ ] URL Schemes 設定
- [ ] 憑證有效
- [ ] Info.plist 完整

### 部署後驗證 / Post-deployment Verification
- [ ] 應用程式正常啟動
- [ ] Google 登入功能正常
- [ ] 使用者資料正確顯示
- [ ] 錯誤監控運作
- [ ] 效能指標正常

## 🆘 故障排除 / Troubleshooting

### 常見問題 / Common Issues

**Android 登入失敗**
```bash
# 檢查 SHA-1 憑證
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

**iOS 登入失敗**
- 確認 URL Schemes 正確設定
- 檢查 Bundle ID 是否一致
- 驗證 GoogleService-Info.plist 檔案

**Web 登入問題**
- 檢查 Firebase Console 中的授權域名
- 確認 CORS 設定正確
