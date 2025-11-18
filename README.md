# Flutter Firebase Google Sign-In Authentication Example 🔐

[![Flutter](https://img.shields.io/badge/Flutter-3.6.1+-blue.svg)](https://flutter.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-Latest-orange.svg)](https://firebase.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![GitHub stars](https://img.shields.io/github/stars/haunchen/google_signin_example.svg?style=social&label=Star)](https://github.com/haunchen/google_signin_example)

> **一個完整的 Flutter Google 登入範例專案** - 學習如何使用 Firebase Authentication 和 Google Sign-In API 實作跨平台行動應用程式身份驗證。本專案提供生產級程式碼範例，支援 Android 和 iOS 平台，適合 Flutter 開發者學習 OAuth 2.0 身份驗證流程。

> **A Complete Flutter Google Sign-In Example Project** - Learn how to implement cross-platform mobile app authentication using Firebase Authentication and Google Sign-In API. This project provides production-ready code examples for Android and iOS, perfect for Flutter developers learning OAuth 2.0 authentication flow.

## 🎯 What is This Project?

This **Flutter Firebase Google Authentication** project is a comprehensive, ready-to-use example demonstrating how to integrate **Google Sign-In** functionality into your Flutter mobile applications using **Firebase Authentication**. Whether you're building a new Flutter app or adding authentication to an existing one, this repository serves as your complete guide to implementing secure, user-friendly Google OAuth authentication.

**Keywords**: Flutter Google Sign-In, Firebase Authentication, Flutter OAuth, Mobile Authentication, Cross-platform Login, Flutter Firebase Integration, Google API Authentication

---

## 📑 Table of Contents

### 中文 (Chinese)
- [專案介紹](#🎯-what-is-this-project)
- [為什麼選擇此專案](#-為什麼選擇此專案--why-choose-this-project)
- [預覽截圖](#-預覽--preview)
- [詳細文檔](#-詳細文檔--detailed-documentation)
- [功能特色](#-功能特色)
- [快速開始](#-快速開始)
- [專案結構](#️-專案結構)
- [使用的套件](#-使用的套件)
- [安全性注意事項](#-安全性注意事項)
- [常見問題](#-常見問題)
- [貢獻指南](#-貢獻)

### English
- [Project Introduction](#🎯-what-is-this-project)
- [Why Choose This Project](#-為什麼選擇此專案--why-choose-this-project)
- [Preview Screenshots](#-預覽--preview)
- [Detailed Documentation](#-詳細文檔--detailed-documentation)
- [Features](#-features)
- [Getting Started](#-getting-started)
- [Project Structure](#-專案結構)
- [Dependencies](#-dependencies)
- [Security Guidelines](#-安全性注意事項)
- [FAQ](#-常見問題)
- [Contributing](#-contributing)
- [License](#-license)

---

## ⭐ 為什麼選擇此專案 / Why Choose This Project?

### 中文版優勢

✨ **生產級程式碼品質** - 不只是簡單的教學範例，本專案提供可直接用於生產環境的程式碼

🎓 **完整的學習資源** - 包含詳細的中英文文檔、程式碼註解和常見問題解答

🚀 **快速整合** - 只需幾個步驟就能將 Google 登入功能整合到你的 Flutter 專案

🔒 **安全性最佳實踐** - 遵循 Firebase 和 Google OAuth 2.0 的安全性建議

📱 **跨平台支援** - 同時支援 Android 和 iOS，一次開發，雙平台部署

🛠️ **持續維護** - 定期更新依賴套件，確保與最新版本的 Flutter 和 Firebase 相容

### English Version Benefits

✨ **Production-Ready Code Quality** - Not just a simple tutorial, this project provides code ready for production use

🎓 **Comprehensive Learning Resources** - Includes detailed bilingual documentation, code comments, and FAQ

🚀 **Quick Integration** - Integrate Google Sign-In into your Flutter project in just a few steps

🔒 **Security Best Practices** - Follows Firebase and Google OAuth 2.0 security recommendations

📱 **Cross-Platform Support** - Supports both Android and iOS, develop once, deploy everywhere

🛠️ **Actively Maintained** - Regular dependency updates ensuring compatibility with latest Flutter and Firebase versions

---

## 📸 預覽 / Preview

<div align="center">
  <img src="screenshot/screenshot.png" alt="Flutter Google Sign-In Authentication Example - Firebase OAuth Integration for Android and iOS Mobile Apps" width="300" />

  <p><em>Flutter Firebase Google Authentication 應用程式截圖 - 展示使用者登入介面與個人資料顯示<br/>Flutter Firebase Google Authentication App Screenshot - Displaying User Sign-In Interface and Profile Information</em></p>
</div>

---

## 📚 詳細文檔 / Detailed Documentation

深入了解專案的各個方面 | Explore comprehensive guides for every aspect of the project:

| 文檔 Document | 描述 Description | 適合對象 Audience |
|--------------|-----------------|------------------|
| 📖 [專案概述 / Project Overview](docs/PROJECT_OVERVIEW.md) | 專案架構、設計理念與技術選擇 / Project architecture, design philosophy and technical choices | 所有開發者 / All developers |
| 🚀 [部署指南 / Deployment Guide](docs/DEPLOYMENT.md) | Android 與 iOS 部署步驟與最佳實踐 / Android and iOS deployment steps and best practices | DevOps 工程師 / DevOps engineers |
| 🔒 [安全性指南 / Security Guidelines](docs/SECURITY.md) | Firebase 安全規則與身份驗證最佳實踐 / Firebase security rules and authentication best practices | 資安工程師 / Security engineers |
| 💻 [程式碼範例 / Code Examples](docs/CODE_EXAMPLES.md) | 完整的程式碼範例與使用案例 / Complete code examples and use cases | Flutter 開發者 / Flutter developers |
| 🤝 [貢獻指南 / Contributing Guide](CONTRIBUTING.md) | 如何為專案做出貢獻 / How to contribute to the project | 開源貢獻者 / Open source contributors |
| 📋 [變更日誌 / Changelog](CHANGELOG.md) | 版本更新記錄與新功能 / Version updates and new features | 專案維護者 / Project maintainers |

---

[English](#english) | [中文](#中文)

## 中文

### 📱 功能特色

本 Flutter Google 登入專案包含以下完整功能，適用於任何需要使用者身份驗證的 Flutter 行動應用程式：

#### 核心認證功能
- ✅ **Google OAuth 2.0 登入** - 使用官方 Google Sign-In SDK 實現安全登入
- ✅ **Google 帳號登出** - 完整的登出流程，包含 Token 清除
- ✅ **Firebase Authentication 整合** - 與 Firebase 無縫整合，支援多種認證方式
- ✅ **自動登入狀態管理** - 使用 Firebase Auth State Listener 自動追蹤登入狀態

#### 使用者體驗功能
- ✅ **使用者個人資料顯示** - 自動獲取並顯示 Google 帳號頭像、姓名、Email
- ✅ **載入狀態指示器** - 友善的使用者介面回饋
- ✅ **完整錯誤處理** - 優雅的錯誤提示與異常處理機制
- ✅ **響應式設計** - 適配不同螢幕尺寸的行動裝置

#### 平台支援
- ✅ **Android 原生支援** - 完整的 Android 設定與整合
- ✅ **iOS 原生支援** - 完整的 iOS 設定與整合
- ✅ **跨平台一致性** - 在 Android 和 iOS 上提供相同的使用者體驗

### 🚀 快速開始

跟隨以下步驟，在 10 分鐘內將 Google 登入功能加入你的 Flutter 專案：

#### 1. 環境需求與系統要求

在開始之前，請確保你的開發環境符合以下要求：

**必要軟體與工具：**
- **Flutter SDK**: 3.6.1 或更新版本（建議使用最新穩定版）
- **Dart SDK**: 3.0 或更新版本
- **IDE 開發工具**: Android Studio、IntelliJ IDEA 或 Visual Studio Code
- **Firebase 專案**: 需要有效的 Firebase 帳號與專案

**Android 開發需求：**
- Android Studio 或 Android SDK Command-line Tools
- Android SDK Platform API 21 或更高版本
- Java Development Kit (JDK) 11 或更新版本

**iOS 開發需求：**
- macOS 作業系統
- Xcode 14.0 或更新版本
- CocoaPods 1.11.0 或更新版本
- 有效的 Apple Developer 帳號（用於實機測試）

**驗證開發環境：**
```bash
# 檢查 Flutter 安裝與相依性
flutter doctor -v

# 確認所有必要元件都已正確安裝
```

#### 2. 下載與安裝專案

使用以下指令快速建立你的 Flutter Google 登入專案：

```bash
# 方法 1: 使用 Git 複製完整專案
git clone https://github.com/haunchen/google_signin_example.git

# 進入專案目錄
cd google_signin_example

# 安裝 Flutter 依賴套件
flutter pub get

# 方法 2: 下載 ZIP 檔案
# 從 GitHub 下載專案後解壓縮，然後執行：
# cd google_signin_example && flutter pub get
```

#### 3. Firebase 設定與 Google Sign-In 配置

Firebase Authentication 是本專案的核心服務。以下是完整的設定步驟：

##### 步驟 3.1: 建立 Firebase 專案

1. **訪問 Firebase Console**
   - 前往 [Firebase Console](https://console.firebase.google.com/)
   - 使用你的 Google 帳號登入

2. **建立新專案**
   - 點擊「新增專案」(Add Project)
   - 輸入專案名稱（例如：`my-flutter-auth-app`）
   - 選擇是否啟用 Google Analytics（建議啟用）
   - 完成專案建立流程

3. **啟用 Firebase Authentication**
   - 在 Firebase Console 左側選單選擇「Authentication」
   - 點擊「開始使用」(Get Started)
   - 切換到「Sign-in method」分頁

4. **啟用 Google 登入方式**
   - 找到「Google」登入提供者
   - 點擊「啟用」(Enable)
   - 設定專案的公開名稱和支援電子郵件
   - 儲存設定

##### 步驟 3.2: Android 平台設定

完整的 Android Firebase 整合步驟：

1. **註冊 Android 應用程式**
   - 在 Firebase Console 點擊 Android 圖示
   - 輸入 Android 套件名稱（package name）
     ```
     預設值: com.example.google_signin_example
     可在 android/app/build.gradle 中找到 applicationId
     ```

2. **設定 SHA-1 憑證指紋**（重要！）
   ```bash
   # 獲取開發環境的 SHA-1 憑證
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android

   # 將 SHA-1 憑證貼到 Firebase Console
   ```

3. **下載設定檔**
   - 下載 `google-services.json` 檔案
   - 將檔案放置在 `android/app/` 目錄下
   - **確認檔案路徑**：`android/app/google-services.json`

4. **驗證 Gradle 設定**
   - 檔案 `android/build.gradle` 應包含：
     ```gradle
     classpath 'com.google.gms:google-services:4.3.15'
     ```
   - 檔案 `android/app/build.gradle` 應包含：
     ```gradle
     apply plugin: 'com.google.gms.google-services'
     ```

##### 步驟 3.3: iOS 平台設定

完整的 iOS Firebase 整合步驟：

1. **註冊 iOS 應用程式**
   - 在 Firebase Console 點擊 iOS 圖示
   - 輸入 iOS Bundle ID
     ```
     預設值: com.example.googleSigninExample
     可在 ios/Runner/Info.plist 中找到 CFBundleIdentifier
     ```

2. **下載設定檔**
   - 下載 `GoogleService-Info.plist` 檔案
   - 使用 Xcode 開啟專案：`ios/Runner.xcworkspace`
   - 將 `GoogleService-Info.plist` 拖曳到 Xcode 的 Runner 資料夾
   - ⚠️ 確保選擇「Copy items if needed」

3. **設定 URL Schemes**（自動完成）
   - 專案已預先設定好 URL Schemes
   - 可在 `ios/Runner/Info.plist` 中驗證

4. **安裝 CocoaPods 依賴**
   ```bash
   cd ios
   pod install
   cd ..
   ```

#### 4. 執行與測試專案

完成所有設定後，即可執行你的 Flutter Google 登入應用程式：

```bash
# 步驟 1: 檢查可用的裝置（Android 模擬器、iOS 模擬器或實體裝置）
flutter devices

# 步驟 2: 在預設裝置上執行專案
flutter run

# 步驟 3: 指定特定裝置執行（選擇性）
flutter run -d <device_id>

# 步驟 4: 以發布模式執行（測試效能）
flutter run --release

# 建議: 使用熱重載進行開發
# 執行後按 'r' 進行熱重載，'R' 進行完整重啟
```

**首次執行檢查清單：**
- ✅ 確認 `google-services.json` 已放在 `android/app/` 目錄
- ✅ 確認 `GoogleService-Info.plist` 已加入 iOS 專案
- ✅ Android SHA-1 憑證已在 Firebase Console 設定
- ✅ 裝置或模擬器已連線並可被 Flutter 偵測
- ✅ 網路連線正常（需要連線 Firebase 服務）

### 📚 使用的套件與技術棧

本專案使用以下經過驗證的 Flutter 套件，均為 Google 官方或社群維護的高品質套件：

| 套件名稱 | 版本 | 功能說明 | 文檔連結 |
|---------|------|---------|---------|
| [firebase_core](https://pub.dev/packages/firebase_core) | ^3.6.0 | Firebase 核心功能與初始化服務 | [查看文檔](https://firebase.google.com/docs/flutter/setup) |
| [firebase_auth](https://pub.dev/packages/firebase_auth) | ^5.3.1 | Firebase 身份驗證服務與使用者管理 | [查看文檔](https://firebase.google.com/docs/auth/flutter/start) |
| [google_sign_in](https://pub.dev/packages/google_sign_in) | ^6.2.1 | Google OAuth 登入整合與 API 存取 | [查看文檔](https://pub.dev/packages/google_sign_in) |

**技術棧詳細資訊：**
- **前端框架**: Flutter SDK (Dart)
- **後端服務**: Firebase Authentication
- **認證協議**: OAuth 2.0
- **支援平台**: Android, iOS
- **狀態管理**: StreamBuilder (Firebase Auth State)
- **UI 框架**: Material Design 3

**為什麼選擇這些套件？**
1. ✅ **官方支援** - 由 Firebase 和 Google 官方團隊維護
2. ✅ **高穩定性** - 數百萬應用程式的生產環境驗證
3. ✅ **活躍更新** - 定期更新以支援最新的 Flutter 版本
4. ✅ **完整文檔** - 詳盡的官方文檔與範例程式碼
5. ✅ **社群支援** - 龐大的開發者社群提供協助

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

### 🔒 安全性注意事項與最佳實踐

保護使用者資料是首要任務。請遵循以下 Firebase Authentication 安全性最佳實踐：

#### 設定檔安全管理
⚠️ **重要**: `google-services.json` 和 `GoogleService-Info.plist` 包含敏感資訊
- ❌ **不要** 將這些檔案提交到公開的 Git 儲存庫
- ✅ **建議** 將它們加入 `.gitignore`（本專案已預設配置）
- ✅ **建議** 使用環境變數或加密儲存於 CI/CD 系統

#### Firebase Security Rules
為了保護 Firestore 和 Storage，請設定適當的安全規則：

```javascript
// Firestore Security Rules 範例
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // 僅允許已認證使用者讀寫自己的資料
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

#### 套件安全更新
- 🔄 **定期更新** Flutter 和 Firebase 套件以獲得安全修復
  ```bash
  flutter pub upgrade
  flutter pub outdated
  ```
- 📊 **監控漏洞** 使用 `flutter pub audit` 檢查已知漏洞
- 🔔 **訂閱通知** 關注 Firebase 和 Flutter 的安全公告

#### OAuth 安全性
- ✅ 使用 HTTPS 進行所有網路通信
- ✅ 實施 Token 過期與刷新機制（Firebase Auth 自動處理）
- ✅ 不要在客戶端儲存敏感的使用者資訊
- ✅ 實施適當的錯誤處理，避免洩露系統資訊

#### 生產環境檢查清單
在將應用程式部署到生產環境前：
- [ ] 移除所有 debug 日誌與 console.log
- [ ] 啟用 ProGuard/R8 程式碼混淆（Android）
- [ ] 設定適當的 App Transport Security（iOS）
- [ ] 實施憑證固定（Certificate Pinning）
- [ ] 配置 Firebase App Check 防止濫用
- [ ] 進行安全性測試與漏洞掃描

更多資訊請參閱：[安全性指南文檔](docs/SECURITY.md)

### 🐛 常見問題與疑難排解 (FAQ)

這裡收集了開發者在整合 Flutter Firebase Google 登入時最常遇到的問題與解決方案：

#### Q1: Android 上無法登入 Google，顯示「Developer Error」或「API not enabled」
**症狀**: 點擊登入按鈕後出現錯誤訊息，無法顯示 Google 帳號選擇畫面

**解決方案**:
1. ✅ **檢查設定檔**: 確認 `google-services.json` 已正確放置在 `android/app/` 目錄
2. ✅ **驗證 SHA-1**: 這是最常見的問題！確認 SHA-1 憑證指紋已在 Firebase Console 設定
   ```bash
   # 重新獲取 SHA-1 憑證
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey
   ```
3. ✅ **檢查套件名稱**: 確認 Firebase 專案中的 Android 套件名稱與 `android/app/build.gradle` 中的 `applicationId` 一致
4. ✅ **Google Play Services**: 確認測試裝置已安裝 Google Play Services
5. ✅ **重新建置**: 完成設定後執行 `flutter clean && flutter pub get && flutter run`

#### Q2: iOS 上無法登入 Google，應用程式閃退或無回應
**症狀**: iOS 裝置或模擬器上點擊登入按鈕後應用程式當掉

**解決方案**:
1. ✅ **檢查 Plist 檔案**: 確認 `GoogleService-Info.plist` 已透過 Xcode 正確加入專案（不是只複製到資料夾）
2. ✅ **URL Schemes 設定**: 檢查 `ios/Runner/Info.plist` 中的 URL Schemes 是否正確
3. ✅ **CocoaPods 更新**: 執行以下指令更新依賴
   ```bash
   cd ios
   pod deintegrate
   pod install
   cd ..
   ```
4. ✅ **Bundle ID 一致性**: 確認 Firebase 中的 iOS Bundle ID 與 Xcode 專案設定一致
5. ✅ **模擬器登入**: 確保 iOS 模擬器已登入有效的 Google 帳號（設定 > 密碼 > Google）

#### Q3: 登入成功但無法取得使用者資訊（顯示 null）
**症狀**: Firebase Authentication 顯示已登入，但無法取得使用者名稱或 Email

**解決方案**:
1. ✅ **檢查權限**: 確認已在 Google Cloud Console 啟用必要的 API（Google+ API, People API）
2. ✅ **Scope 設定**: 驗證 Google Sign-In 的 scope 包含必要權限
   ```dart
   final GoogleSignIn _googleSignIn = GoogleSignIn(
     scopes: ['email', 'profile'],
   );
   ```
3. ✅ **重新登入**: 嘗試登出後重新登入，清除快取的認證資訊

#### Q4: `PlatformException` 或 `DEVELOPER_ERROR` 錯誤
**解決方案**: 這通常表示 Firebase 專案設定問題
- 確認已在 Firebase Console 啟用 Google 登入方式
- 檢查 OAuth 2.0 Client ID 是否正確配置
- Android: 驗證 SHA-1 和套件名稱
- iOS: 驗證 Bundle ID 和 URL Schemes

#### Q5: 如何在多個環境（開發、測試、生產）使用不同的 Firebase 專案？
**解決方案**: 使用 Firebase Flavors 或環境配置
```bash
# 建立不同的 flavor
flutter run --flavor dev
flutter run --flavor prod
```
詳細設定請參考：[部署指南](docs/DEPLOYMENT.md)

#### Q6: 執行 `flutter run` 時出現 Gradle 建置錯誤
**解決方案**:
```bash
# 清除建置快取
cd android
./gradlew clean
cd ..
flutter clean
flutter pub get

# 重新建置
flutter run
```

#### Q7: Google 登入在發布版本（Release Build）無法運作
**解決方案**:
- 需要為 release keystore 生成 SHA-1 憑證並加入 Firebase Console
  ```bash
  # 獲取 release SHA-1
  keytool -list -v -keystore /path/to/your/release.keystore -alias your_alias
  ```
- 將 release SHA-1 加入 Firebase 專案設定

#### Q8: 如何實現自動登入（記住登入狀態）？
**解決方案**: Firebase Authentication 預設會自動保持登入狀態
```dart
// 監聽認證狀態變化
FirebaseAuth.instance.authStateChanges().listen((User? user) {
  if (user != null) {
    print('使用者已登入: ${user.email}');
  } else {
    print('使用者未登入');
  }
});
```

**還有其他問題？**
- 📖 查看 [程式碼範例文檔](docs/CODE_EXAMPLES.md)
- 🔍 搜尋 [GitHub Issues](https://github.com/haunchen/google_signin_example/issues)
- 💬 在 [Firebase 官方論壇](https://firebase.google.com/support) 尋求協助
- 📚 閱讀 [Flutter 官方文檔](https://flutter.dev/docs)

### 🤝 貢獻

歡迎提交 Issues 和 Pull Requests！

1. Fork 這個專案
2. 建立你的功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟一個 Pull Request

---

## English

### 📱 Features & Capabilities

This Flutter Google Sign-In project includes comprehensive features suitable for any Flutter mobile application requiring user authentication:

#### Core Authentication Features
- ✅ **Google OAuth 2.0 Sign-In** - Secure authentication using official Google Sign-In SDK
- ✅ **Google Account Sign-Out** - Complete sign-out flow with token clearing
- ✅ **Firebase Authentication Integration** - Seamless integration with Firebase supporting multiple auth methods
- ✅ **Automatic Sign-In State Management** - Automatic authentication tracking using Firebase Auth State Listener

#### User Experience Features
- ✅ **User Profile Display** - Automatically fetch and display Google account avatar, name, and email
- ✅ **Loading State Indicators** - User-friendly UI feedback during authentication
- ✅ **Comprehensive Error Handling** - Elegant error messages and exception handling
- ✅ **Responsive Design** - Adapts to different mobile device screen sizes

#### Platform Support
- ✅ **Native Android Support** - Complete Android setup and integration
- ✅ **Native iOS Support** - Complete iOS setup and integration
- ✅ **Cross-Platform Consistency** - Identical user experience on Android and iOS

### 🚀 Getting Started - Complete Setup Guide

Follow these steps to add Google Sign-In to your Flutter project in 10 minutes:

#### 1. System Requirements & Prerequisites

Before you begin, ensure your development environment meets the following requirements:

**Required Software & Tools:**
- **Flutter SDK**: Version 3.6.1 or higher (latest stable recommended)
- **Dart SDK**: Version 3.0 or higher
- **IDE**: Android Studio, IntelliJ IDEA, or Visual Studio Code
- **Firebase Project**: Valid Firebase account and project

**Android Development Requirements:**
- Android Studio or Android SDK Command-line Tools
- Android SDK Platform API 21 or higher
- Java Development Kit (JDK) 11 or higher

**iOS Development Requirements:**
- macOS operating system
- Xcode 14.0 or higher
- CocoaPods 1.11.0 or higher
- Valid Apple Developer account (for device testing)

**Verify Your Environment:**
```bash
# Check Flutter installation and dependencies
flutter doctor -v

# Ensure all required components are properly installed
```

#### 2. Download & Install Project

Use the following commands to quickly set up your Flutter Google Sign-In project:

```bash
# Method 1: Clone complete project using Git
git clone https://github.com/haunchen/google_signin_example.git

# Navigate to project directory
cd google_signin_example

# Install Flutter dependencies
flutter pub get

# Method 2: Download ZIP file
# After downloading from GitHub and extracting, run:
# cd google_signin_example && flutter pub get
```

#### 3. Firebase Configuration & Google Sign-In Setup

Firebase Authentication is the core service of this project. Follow these complete setup steps:

##### Step 3.1: Create Firebase Project

1. **Access Firebase Console**
   - Visit [Firebase Console](https://console.firebase.google.com/)
   - Sign in with your Google account

2. **Create New Project**
   - Click "Add Project"
   - Enter project name (e.g., `my-flutter-auth-app`)
   - Choose whether to enable Google Analytics (recommended)
   - Complete project creation flow

3. **Enable Firebase Authentication**
   - Select "Authentication" from the Firebase Console sidebar
   - Click "Get Started"
   - Switch to the "Sign-in method" tab

4. **Enable Google Sign-In Provider**
   - Find the "Google" sign-in provider
   - Click "Enable"
   - Set project public name and support email
   - Save configuration

##### Step 3.2: Android Platform Setup

Complete Android Firebase integration steps:

1. **Register Android App**
   - Click the Android icon in Firebase Console
   - Enter Android package name
     ```
     Default: com.example.google_signin_example
     Found in android/app/build.gradle as applicationId
     ```

2. **Configure SHA-1 Certificate Fingerprint** (Important!)
   ```bash
   # Get development environment SHA-1 certificate
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android

   # Paste SHA-1 certificate into Firebase Console
   ```

3. **Download Configuration File**
   - Download `google-services.json` file
   - Place file in `android/app/` directory
   - **Verify file path**: `android/app/google-services.json`

4. **Verify Gradle Configuration**
   - File `android/build.gradle` should contain:
     ```gradle
     classpath 'com.google.gms:google-services:4.3.15'
     ```
   - File `android/app/build.gradle` should contain:
     ```gradle
     apply plugin: 'com.google.gms.google-services'
     ```

##### Step 3.3: iOS Platform Setup

Complete iOS Firebase integration steps:

1. **Register iOS App**
   - Click the iOS icon in Firebase Console
   - Enter iOS Bundle ID
     ```
     Default: com.example.googleSigninExample
     Found in ios/Runner/Info.plist as CFBundleIdentifier
     ```

2. **Download Configuration File**
   - Download `GoogleService-Info.plist` file
   - Open project in Xcode: `ios/Runner.xcworkspace`
   - Drag `GoogleService-Info.plist` into Xcode's Runner folder
   - ⚠️ Ensure "Copy items if needed" is selected

3. **Configure URL Schemes** (Pre-configured)
   - URL Schemes are already set up in the project
   - Can verify in `ios/Runner/Info.plist`

4. **Install CocoaPods Dependencies**
   ```bash
   cd ios
   pod install
   cd ..
   ```

#### 4. Run & Test Project

After completing all setup, you can run your Flutter Google Sign-In application:

```bash
# Step 1: Check available devices (Android emulator, iOS simulator, or physical device)
flutter devices

# Step 2: Run project on default device
flutter run

# Step 3: Run on specific device (optional)
flutter run -d <device_id>

# Step 4: Run in release mode (test performance)
flutter run --release

# Tip: Use hot reload for development
# Press 'r' for hot reload, 'R' for full restart after running
```

**First Run Checklist:**
- ✅ Confirm `google-services.json` is in `android/app/` directory
- ✅ Confirm `GoogleService-Info.plist` is added to iOS project
- ✅ Android SHA-1 certificate is configured in Firebase Console
- ✅ Device or simulator is connected and detected by Flutter
- ✅ Network connection is active (required for Firebase services)

### 📚 Dependencies & Technology Stack

This project uses the following verified Flutter packages, all maintained by Google or the community:

| Package Name | Version | Description | Documentation |
|-------------|---------|-------------|---------------|
| [firebase_core](https://pub.dev/packages/firebase_core) | ^3.6.0 | Firebase core functionality and initialization | [View Docs](https://firebase.google.com/docs/flutter/setup) |
| [firebase_auth](https://pub.dev/packages/firebase_auth) | ^5.3.1 | Firebase authentication services and user management | [View Docs](https://firebase.google.com/docs/auth/flutter/start) |
| [google_sign_in](https://pub.dev/packages/google_sign_in) | ^6.2.1 | Google OAuth integration and API access | [View Docs](https://pub.dev/packages/google_sign_in) |

**Technology Stack Details:**
- **Frontend Framework**: Flutter SDK (Dart)
- **Backend Service**: Firebase Authentication
- **Authentication Protocol**: OAuth 2.0
- **Supported Platforms**: Android, iOS
- **State Management**: StreamBuilder (Firebase Auth State)
- **UI Framework**: Material Design 3

**Why Choose These Packages?**
1. ✅ **Official Support** - Maintained by Firebase and Google teams
2. ✅ **High Stability** - Production-tested in millions of applications
3. ✅ **Active Updates** - Regular updates for latest Flutter versions
4. ✅ **Complete Documentation** - Comprehensive official docs and code examples
5. ✅ **Community Support** - Large developer community for assistance

### 🤝 Contributing

Issues and Pull Requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🔗 相關資源與學習資源 / Related Resources & Learning Materials

### 官方文檔 / Official Documentation
- 📘 [Flutter Official Documentation](https://flutter.dev/docs) - Complete Flutter development guide
- 🔥 [Firebase Documentation](https://firebase.google.com/docs) - Firebase services and integration guides
- 🔐 [Firebase Authentication Docs](https://firebase.google.com/docs/auth) - Authentication service documentation
- 🔑 [Google Sign-In API](https://developers.google.com/identity) - Google Identity platform documentation
- 📦 [Pub.dev Flutter Packages](https://pub.dev/flutter) - Official Flutter package repository

### 教學文章與指南 / Tutorials & Guides
- 🎓 [Flutter Firebase Authentication Tutorial](https://firebase.google.com/codelabs/firebase-auth-in-flutter-apps)
- 💡 [OAuth 2.0 Explained](https://oauth.net/2/) - Understanding OAuth authentication flow
- 🛡️ [Firebase Security Best Practices](https://firebase.google.com/docs/rules/best-practices)
- 📱 [Building Production Flutter Apps](https://flutter.dev/docs/deployment)

### 社群與支援 / Community & Support
- 💬 [Flutter Community](https://flutter.dev/community) - Join Flutter developer community
- 🐛 [Stack Overflow - Flutter Tag](https://stackoverflow.com/questions/tagged/flutter) - Q&A platform
- 💻 [GitHub Flutter Repository](https://github.com/flutter/flutter) - Flutter framework source code
- 🗣️ [Firebase Community Slack](https://firebase.community/) - Connect with Firebase developers

### 影片教學 / Video Tutorials
- 🎥 [Flutter & Firebase YouTube Playlist](https://www.youtube.com/playlist?list=PLjxrf2q8roU1quF6ny8oFHJ2gBdrYN_AK)
- 📺 [Google Sign-In Implementation Video](https://www.youtube.com/results?search_query=flutter+google+signin+firebase)

### 相關專案 / Related Projects
- 🔗 [FlutterFire](https://github.com/firebase/flutterfire) - Official Firebase plugins for Flutter
- 🔗 [Firebase UI Auth](https://github.com/firebase/FirebaseUI-Flutter) - Pre-built authentication UI
- 🔗 [Flutter Samples](https://github.com/flutter/samples) - Official Flutter sample projects

### 開發工具 / Development Tools
- 🛠️ [FlutterFire CLI](https://firebase.flutter.dev/docs/cli/) - Configure Firebase for Flutter projects
- 🔧 [Android Studio](https://developer.android.com/studio) - Recommended IDE for Flutter development
- 💻 [VS Code Flutter Extension](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) - Flutter support for VS Code
- 🍎 [Xcode](https://developer.apple.com/xcode/) - Required for iOS development

---

## 📊 專案統計 / Project Stats

![GitHub last commit](https://img.shields.io/github/last-commit/haunchen/google_signin_example)
![GitHub issues](https://img.shields.io/github/issues/haunchen/google_signin_example)
![GitHub pull requests](https://img.shields.io/github/issues-pr/haunchen/google_signin_example)
![GitHub repo size](https://img.shields.io/github/repo-size/haunchen/google_signin_example)

---

## 🏷️ 關鍵字標籤 / Keywords & Tags

`Flutter` `Firebase` `Google Sign-In` `Authentication` `OAuth 2.0` `Mobile Development` `Cross-Platform` `Android` `iOS` `Dart` `Firebase Auth` `Google API` `User Authentication` `Login System` `Mobile App Security` `Firebase Integration` `Flutter Tutorial` `Flutter Example` `Firebase Example` `Google OAuth` `Social Login` `Single Sign-On` `SSO` `Identity Management` `User Management` `Flutter Firebase` `Firebase Flutter` `Google Sign-In Flutter` `Flutter Authentication` `行動應用程式` `身份驗證` `跨平台開發`

---

**⭐ 如果這個專案對你有幫助，請給它一個星星！/ If this project helps you, please give it a star!**

Made with ❤️ by Flutter developers, for Flutter developers.
