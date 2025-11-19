# 🔍 對話紀錄查詢器 (Chat History Search Tool)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Status](https://img.shields.io/badge/Status-Active-success)

這是一個輕量級的 Python 桌面應用程式，專為快速搜尋與瀏覽大量的對話紀錄而設計。它支援讀取 JSON 格式的對話資料，並提供強大的關鍵字邏輯搜尋功能，讓您能從海量訊息中迅速找到重點。

## ✨ 功能亮點

* **📂 JSON 資料載入**：支援讀取標準格式的對話紀錄檔。
* **📅 自動時序排列**：載入檔案後，系統會自動依據時間戳記將訊息重新排序，確保閱讀順暢。
* **🔎 進階搜尋邏輯**：
    * **AND (且)**：使用空格分隔 (例如：`專案 預算` = 同時包含這兩個詞)。
    * **OR (或)**：使用 OR 連結 (例如：`報價 OR 合約` = 包含其中任一詞)。
    * **NOT (非)**：使用減號排除 (例如：`會議 -取消` = 包含會議但不包含取消)。
* **👤 發話者篩選**：可指定僅搜尋特定人員的發言。
* **🖥️ 直觀 GUI 介面**：基於 PySimpleGUI 構建，操作簡單直覺。

## 🛠️ 安裝與執行

### 環境需求
* Python 3.8 或更高版本

### 安裝依賴套件
請開啟終端機 (Terminal/CMD)，執行以下指令安裝必要的套件：

```bash
pip install PySimpleGUI
