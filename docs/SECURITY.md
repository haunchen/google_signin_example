# 安全性指南 / Security Guidelines

## 🔒 Firebase 配置檔案安全 / Firebase Configuration File Security

### ⚠️ 重要警告 / Important Warnings

**永遠不要將以下檔案提交到公開的儲存庫：**
**Never commit these files to public repositories:**

- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`
- `lib/firebase_options.dart`（包含 API 金鑰）

### ✅ 安全最佳實踐 / Security Best Practices

1. **使用環境變數 / Use Environment Variables**
   ```bash
   # 設定環境變數
   export FIREBASE_API_KEY="your-api-key"
   export FIREBASE_PROJECT_ID="your-project-id"
   ```

2. **配置 .gitignore**
   確保 `.gitignore` 檔案包含：
   ```
   # Firebase 配置檔案
   android/app/google-services.json
   ios/Runner/GoogleService-Info.plist
   firebase_options.dart
   ```

3. **使用 Firebase Security Rules**
   ```javascript
   // Firestore 安全規則範例
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

## 🔐 生產環境部署 / Production Deployment

### Android 發布 / Android Release

1. **生成發布金鑰**
   ```bash
   keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
   ```

2. **設定 key.properties**
   ```properties
   storePassword=<password>
   keyPassword=<password>
   keyAlias=upload
   storeFile=<location of the key store file>
   ```

3. **更新 SHA-1 憑證**
   在 Firebase Console 中更新生產環境的 SHA-1 憑證

### iOS 發布 / iOS Release

1. **配置 Bundle ID**
   確保 Xcode 中的 Bundle ID 與 Firebase 設定一致

2. **設定 URL Schemes**
   在 `Info.plist` 中正確設定 URL schemes

## 🛡️ 資料保護 / Data Protection

### 使用者資料處理 / User Data Handling

- 僅收集必要的使用者資料
- 遵循 GDPR 和當地隱私法規
- 提供資料刪除功能
- 實施資料加密

### 網路安全 / Network Security

```dart
// 使用 HTTPS 進行所有網路請求
class ApiService {
  static const String baseUrl = 'https://your-api.com';
  
  // 驗證 SSL 憑證
  static Future<http.Response> secureRequest(String endpoint) async {
    // 實施憑證固定
    return await http.get(Uri.parse('$baseUrl/$endpoint'));
  }
}
```

## 🔍 安全檢查清單 / Security Checklist

### 開發階段 / Development Phase
- [ ] Firebase 配置檔案已加入 .gitignore
- [ ] 不在程式碼中硬編碼 API 金鑰
- [ ] 使用最新版本的依賴套件
- [ ] 實施適當的錯誤處理

### 測試階段 / Testing Phase
- [ ] 測試認證流程的邊界情況
- [ ] 驗證使用者權限控制
- [ ] 檢查資料傳輸加密
- [ ] 進行安全性漏洞掃描

### 部署階段 / Deployment Phase
- [ ] 設定 Firebase Security Rules
- [ ] 配置適當的 CORS 設定
- [ ] 啟用 Firebase App Check
- [ ] 監控異常登入活動

## 🚨 事件回應 / Incident Response

### 安全事件處理流程 / Security Incident Handling

1. **立即行動 / Immediate Actions**
   - 識別並隔離受影響的系統
   - 通知相關團隊成員
   - 記錄事件詳情

2. **調查分析 / Investigation**
   - 分析日誌檔案
   - 確定攻擊向量
   - 評估影響範圍

3. **修復措施 / Remediation**
   - 修補安全漏洞
   - 更新認證憑證
   - 強化安全措施

4. **後續追蹤 / Follow-up**
   - 監控系統穩定性
   - 更新安全政策
   - 進行事後檢討

## 📞 回報安全問題 / Reporting Security Issues

如果您發現安全漏洞，請通過以下方式聯繫我們：
If you discover a security vulnerability, please contact us via:

- 📧 電子郵件 / Email: security@yourproject.com
- 🔒 加密通訊 / Encrypted: [PGP 公鑰]

**請不要在公開的 Issue 中回報安全問題！**
**Please do not report security issues in public issues!**
