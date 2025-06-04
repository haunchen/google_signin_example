# 貢獻指南 / Contributing Guide

感謝您對這個專案的興趣！我們歡迎所有形式的貢獻。
Thank you for your interest in this project! We welcome all forms of contributions.

## 如何貢獻 / How to Contribute

### 回報問題 / Reporting Issues

如果您發現錯誤或有功能請求，請：
If you find a bug or have a feature request, please:

1. 檢查是否已有相關的 issue
   Check if there's already a related issue
2. 如果沒有，請建立新的 issue 並提供：
   If not, create a new issue and provide:
   - 清楚的問題描述 / Clear description of the issue
   - 重現步驟 / Steps to reproduce
   - 預期行為 / Expected behavior
   - 實際行為 / Actual behavior
   - 環境資訊（Flutter 版本、平台等）/ Environment info (Flutter version, platform, etc.)

### 提交程式碼 / Submitting Code

1. Fork 這個儲存庫 / Fork the repository
2. 建立功能分支 / Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. 進行您的修改 / Make your changes
4. 確保程式碼品質 / Ensure code quality:
   ```bash
   # 執行格式化
   flutter format .
   
   # 執行分析
   flutter analyze
   
   # 執行測試（如果有）
   flutter test
   ```
5. 提交您的修改 / Commit your changes:
   ```bash
   git commit -m "Add: 簡潔描述您的修改"
   ```
6. 推送到您的分支 / Push to your branch:
   ```bash
   git push origin feature/your-feature-name
   ```
7. 建立 Pull Request / Create a Pull Request

### 程式碼規範 / Code Standards

- 使用 Dart 官方程式碼風格 / Follow official Dart code style
- 為公開 API 添加文件註解 / Add documentation comments for public APIs
- 保持中英文註解的一致性 / Maintain consistency in Chinese and English comments
- 確保新功能有適當的錯誤處理 / Ensure new features have proper error handling

### Pull Request 指南 / Pull Request Guidelines

- 提供清楚的 PR 標題和描述 / Provide clear PR title and description
- 解釋您的修改內容和原因 / Explain what you changed and why
- 包含相關的 issue 編號（如果有）/ Include related issue numbers (if any)
- 確保 CI 檢查通過 / Ensure CI checks pass

## 開發環境設定 / Development Environment Setup

1. 確保您有正確的 Flutter 環境：
   Ensure you have the correct Flutter environment:
   ```bash
   flutter doctor
   ```

2. 安裝專案依賴：
   Install project dependencies:
   ```bash
   flutter pub get
   ```

3. 設定 Firebase（參考 README.md）
   Set up Firebase (refer to README.md)

## 需要幫助？/ Need Help?

如果您在貢獻過程中遇到任何問題，請隨時：
If you encounter any issues while contributing, please feel free to:

- 建立 issue 尋求協助 / Create an issue for help
- 在 Pull Request 中詢問問題 / Ask questions in your Pull Request

再次感謝您的貢獻！🙏
Thank you again for your contribution! 🙏
