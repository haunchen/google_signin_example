# Flutter Firebase Google Authentication 🔐

[![Flutter](https://img.shields.io/badge/Flutter-3.6.1+-blue.svg)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Latest-orange.svg)](https://firebase.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![GitHub stars](https://img.shields.io/github/stars/haunchen/google_signin_example.svg?style=social&label=Star)](https://github.com/haunchen/google_signin_example)

一個完整的 Flutter 專案，示範如何使用 Firebase Authentication 整合 Google 登入功能。這個專案提供了簡潔的實作範例，適合學習和參考。

A complete Flutter project demonstrating Google Sign-In integration with Firebase Authentication. This project provides clean implementation examples, perfect for learning and reference.

## 📸 預覽 / Preview

<div align="center">
  <img src="screenshot/screenshot.png" alt="Flutter Firebase Google Authentication Screenshot" width="300" />
  
  <p><em>Flutter Firebase Google Authentication 應用程式截圖<br/>Flutter Firebase Google Authentication App Screenshot</em></p>
</div>

## 📚 詳細文檔 / Detailed Documentation

- 📖 [專案概述 / Project Overview](docs/PROJECT_OVERVIEW.md)
- 🚀 [部署指南 / Deployment Guide](docs/DEPLOYMENT.md)
- 🔒 [安全性指南 / Security Guidelines](docs/SECURITY.md)
- 💻 [程式碼範例 / Code Examples](docs/CODE_EXAMPLES.md)
- 🤝 [貢獻指南 / Contributing Guide](CONTRIBUTING.md)
- 📋 [變更日誌 / Changelog](CHANGELOG.md)

[English](#english) | [中文](#中文)

## 中文

### 📱 功能特色

- ✅ Google 帳號登入/登出
- ✅ Firebase Authentication 整合
- ✅ 使用者資料顯示（頭像、姓名、Email）
- ✅ 登入狀態管理
- ✅ 錯誤處理
- ✅ 載入狀態顯示
- ✅ 支援 Android 和 iOS

### 🚀 快速開始

#### 1. 環境需求

- Flutter SDK 3.6.1 或更新版本
- Dart SDK 3.0 或更新版本
- Android Studio / VS Code
- Firebase 專案

#### 2. 安裝

```bash
# 複製專案
git clone https://github.com/haunchen/google_signin_example.git

# 進入專案目錄
cd google_signin_example

# 安裝依賴套件
flutter pub get
```

#### 3. Firebase 設定

##### 建立 Firebase 專案
1. 前往 [Firebase Console](https://console.firebase.google.com/)
2. 建立新專案或選擇現有專案
3. 啟用 Authentication 服務
4. 在 Authentication > Sign-in method 中啟用 Google 登入

##### Android 設定
1. 在 Firebase Console 中新增 Android 應用程式
2. 下載 `google-services.json` 檔案
3. 將檔案放置在 `android/app/` 目錄下
4. 確認 `android/app/build.gradle` 中已加入必要的設定

##### iOS 設定
1. 在 Firebase Console 中新增 iOS 應用程式
2. 下載 `GoogleService-Info.plist` 檔案
3. 將檔案放置在 `ios/Runner/` 目錄下
4. 在 Xcode 中確認檔案已正確加入專案

#### 4. 執行專案

```bash
# 檢查連接的裝置
flutter devices

# 執行專案
flutter run
```

### 📚 使用的套件

| 套件 | 版本 | 用途 |
|------|------|------|
| [firebase_core](https://pub.dev/packages/firebase_core) | ^3.6.0 | Firebase 核心功能 |
| [firebase_auth](https://pub.dev/packages/firebase_auth) | ^5.3.1 | Firebase 認證 |
| [google_sign_in](https://pub.dev/packages/google_sign_in) | ^6.2.1 | Google 登入 |

### 🏗️ 專案結構

```
lib/
├── main.dart              # 主要應用程式檔案
├── firebase_options.dart  # Firebase 配置檔案（自動產生）
```

### 🔧 主要程式碼說明

#### 快速使用 / Quick Usage

```dart
// 基本使用範例
import 'package:firebase_auth/firebase_auth.dart';
import 'package:google_sign_in/google_sign_in.dart';

class QuickAuth {
  static Future<User?> signInWithGoogle() async {
    final GoogleSignInAccount? googleUser = await GoogleSignIn().signIn();
    final GoogleSignInAuthentication googleAuth = await googleUser!.authentication;
    final credential = GoogleAuthProvider.credential(
      accessToken: googleAuth.accessToken,
      idToken: googleAuth.idToken,
    );
    final userCredential = await FirebaseAuth.instance.signInWithCredential(credential);
    return userCredential.user;
  }
}
```

#### Google 登入完整流程

```dart
Future<void> _signInWithGoogle() async {
  try {
    // 1. 觸發 Google 登入選擇帳號流程
    final GoogleSignInAccount? googleUser = await _googleSignIn.signIn();
    
    // 2. 取得認證資料
    final GoogleSignInAuthentication googleAuth = await googleUser.authentication;
    
    // 3. 建立 Firebase 認證憑證
    final credential = GoogleAuthProvider.credential(
      accessToken: googleAuth.accessToken,
      idToken: googleAuth.idToken,
    );
    
    // 4. 使用憑證登入 Firebase
    await _auth.signInWithCredential(credential);
  } catch (e) {
    // 錯誤處理
  }
}
```

### 🔒 安全性注意事項

- 確保 `google-services.json` 和 `GoogleService-Info.plist` 檔案的安全性
- 在生產環境中設定適當的 Firebase Security Rules
- 定期更新依賴套件以獲得最新的安全修復

### 🐛 常見問題

#### Q: Android 上無法登入 Google
A: 確認以下項目：
- `google-services.json` 檔案已正確放置
- SHA-1 憑證指紋已在 Firebase Console 中設定
- Google Play Services 已安裝在測試裝置上

#### Q: iOS 上無法登入 Google
A: 確認以下項目：
- `GoogleService-Info.plist` 檔案已正確加入 Xcode 專案
- URL Schemes 已正確設定
- iOS 模擬器已登入 Google 帳號

### 🤝 貢獻

歡迎提交 Issues 和 Pull Requests！

1. Fork 這個專案
2. 建立你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟一個 Pull Request

---

## English

### 📱 Features

- ✅ Google Sign-In/Sign-Out
- ✅ Firebase Authentication Integration
- ✅ User Profile Display (Avatar, Name, Email)
- ✅ Authentication State Management
- ✅ Error Handling
- ✅ Loading State Indicators
- ✅ Android & iOS Support

### 🚀 Getting Started

#### 1. Requirements

- Flutter SDK 3.6.1 or higher
- Dart SDK 3.0 or higher
- Android Studio / VS Code
- Firebase Project

#### 2. Installation

```bash
# Clone the repository
git clone https://github.com/haunchen/google_signin_example.git

# Navigate to project directory
cd google_signin_example

# Install dependencies
flutter pub get
```

#### 3. Firebase Setup

##### Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project or select existing one
3. Enable Authentication service
4. Enable Google Sign-In in Authentication > Sign-in method

##### Android Setup
1. Add Android app in Firebase Console
2. Download `google-services.json` file
3. Place file in `android/app/` directory
4. Ensure necessary configurations are added in `android/app/build.gradle`

##### iOS Setup
1. Add iOS app in Firebase Console
2. Download `GoogleService-Info.plist` file
3. Place file in `ios/Runner/` directory
4. Ensure file is properly added to Xcode project

#### 4. Run the Project

```bash
# Check connected devices
flutter devices

# Run the project
flutter run
```

### 📚 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| [firebase_core](https://pub.dev/packages/firebase_core) | ^3.6.0 | Firebase Core |
| [firebase_auth](https://pub.dev/packages/firebase_auth) | ^5.3.1 | Firebase Authentication |
| [google_sign_in](https://pub.dev/packages/google_sign_in) | ^6.2.1 | Google Sign-In |

### 🤝 Contributing

Issues and Pull Requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
