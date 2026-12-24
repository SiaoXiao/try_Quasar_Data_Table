<h1 align="center">Quasar Data Table</h1>
<p align="center">
  <img src="https://img.shields.io/badge/npm-v8.15.0-blue" >
  <img src="https://img.shields.io/badge/vue-v3.5.48-green">
  <img src="https://img.shields.io/badge/quasar-v2.37.0-yellow">
</p>

![This is the demo page](./preview.jpg)

![This is the demo page](./preview_2.jpg)

## 📄 Description

This project utilizes Quasar as the build tool, Vue3 as the front-end framework, and combines them to create a highly customizable data table application. Quasar is a versatile framework that supports various front-end application development, and its flexibility allows developers to quickly build their own data table applications and customize them as needed.


## 📋 Project Structure

1. Sorting: Supports sorting, helping users quickly analyze data.
2. Filtering: Supports filtering for each column, allowing users to filter data according to their needs.
3. Pagination: Supports customizing the number of items displayed per page for paginated data display.

## 🚀 Features

- The page is developed with Vue.js framework.
- Use Quasar Table as the data table library, implementing a variety of table features.
- There is no database required.


## 📦 Setup & Development Server

1. Run `npm i` or `npm install` to install the Node.js dependencies.
2. Run `npm run dev` to run server. Server is listening on localhost:5173.
3. Open `http://localhost:8080/` in your browser.

## 🔒 異動紀錄

### 2026-12-24：安全性重大更新

**原因**

GitHub Dependabot 在本專案偵測到 213 則安全警示，其中 7 則為嚴重等級。

**更新內容**

| 項目 | 更新前 | 更新後 |
| --- | --- | --- |
| quasar | 2.13.1 | 2.37.0 |
| @quasar/app-webpack | 3.11.3 | 3.15.1 |
| vue | 3.3.8 | 3.5.48 |
| axios | 1.6.1 | 1.23.0 |
| Node.js 需求 | 12.22.1 以上 | 20.19.0 以上 |

其他有漏洞的間接相依套件也一併更新到修補版本。

**配合調整的程式碼**

- 以 `overrides` 將 webpack-dev-server、websocket-driver 等間接相依套件指定到修補版本
- `src/css/app.scss` 補上圖示字型樣式，避免新版 Quasar 的圖示顯示成文字

**結果**：更新後 `npm audit` 回報 0 個漏洞，打包成功，主要頁面與更新前比對顯示正常。

### 2026-12-24：倉庫由公開改為私人

**評估原因**

GitHub Dependabot 在本專案偵測到安全漏洞（以下為通知中列出的部分），因此在更新完成前，先將倉庫改為私人。

| 套件 | 嚴重程度 | CVE | 風險 |
| --- | --- | --- | --- |
| websocket-driver | 嚴重 | CVE-2026-140004 | 惡意訊息可造成訊息損毀或服務中斷 |
| webpack-dev-middleware | 高 | CVE-2026-76844 | 路徑穿越，可能讀取到輸出目錄以外的檔案 |
| cross-spawn | 高 | CVE-2026-137197 | 在 Windows 上可能被注入指令 |
| node-forge | 高 | CVE-2026-85393、CVE-2026-119192 | RSA 簽章可能被偽造 |

**解決做法**

這些都是間接相依套件，先將 @quasar/app-webpack 更新到最新版，再確認下列套件是否達到修補版本；若仍未達到，在 package.json 用 overrides 指定版本。

| 套件 | 修補版本 |
| --- | --- |
| websocket-driver | 0.8.0 以上 |
| webpack-dev-middleware | 7.4.6 以上，8.x 則需 8.3.0 以上 |
| cross-spawn | 7.1.1 以上，6.x 則需 6.0.8 以上 |
| node-forge | 1.4.1 以上 |

更新後執行 npm run dev 與 npm run build 確認功能正常。修復完成前，不要將開發伺服器開放到網路上。

**狀態**：已完成。漏洞已於同日修復，見上方「安全性重大更新」。
