---
name: file-agent-tools
description: 檔案處理 Agent 工具包（Word/Excel/PPT/PDF 自動化），包含 Windows PowerShell 核心 uv 套件一鍵安裝。
---

# 🛠️ 檔案處理 Agent 工具包 (File Agent Tools)

本技能整合三師爸 Sense Bar 《AI Agent 基本功 EP03》的精華。它能協助 AI Agent（如 Claude Code, Codex, Antigravity, OpenCode 等）快速且安全地安裝 Word/Excel/PPT/PDF 及其他自動化處理套件，讓 AI 真正發揮「手腳」功能來批次處理本機檔案。

---

## 🎯 給 Agent 的必要安裝規則（請照做）

當使用者要求「依這份檔案安裝」時，請遵守：

1. **只在本 repo 內工作**：以本技能所在資料夾為專案根目錄，不要搜尋其他磁碟或其他 Agent 的資料夾。
2. **只執行核心安裝**：不要安裝選用工具與系統工具，除非使用者明確點名用途。
3. **不要使用全域 `pip install`**：核心套件安裝到本 repo 的 `.venv`，避免污染使用者原有全域 Python。
4. **不要逐項上網研究**：套件與版本交給 `uv` 解析；不要為每個套件另開網頁、產生長篇計畫或重複說明。
5. **最多重試一次**：失敗時先回報原始錯誤與建議，不要反覆改指令、重裝或自動改用系統管理員權限。
6. **不自動切換執行環境**：Windows、WSL、沙盒是不同環境；不要為了安裝而自行改用 WSL、Docker 或另一個 Agent。

---

## 🚀 核心安裝步驟（預設只做這段）

在專案根目錄執行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\install_windows.ps1"
```

安裝腳本會自動完成：
1. 找到 `uv`；若沒有，透過 WinGet 安裝官方 `astral-sh.uv`。
2. 以 Python 3.12 建立本 repo 專用的 `.venv`；本機沒有 3.12 時由 `uv` 下載。
3. 依 `requirements-core.txt` 一次安裝核心套件。
4. 執行 `verify_core.py`；只做一次匯入驗證並回報結果。

### ✅ 核心必裝套件

這一組涵蓋研習最常見的 Word、Excel、PowerPoint、PDF、圖片、圖表、QR Code 與教材轉 Markdown：

| 套件 | 用途 |
|------|------|
| `python-docx` | 生成／讀寫 Word |
| `openpyxl` | 讀寫與格式化 Excel |
| `python-pptx` | 生成／改寫 PowerPoint |
| `pypdf` | PDF 合併、拆分、浮水印 |
| `PyMuPDF` (fitz) | PDF 抽文字、抽頁、轉圖片 |
| `reportlab` | 生成 PDF 與浮水印圖層 |
| `pillow` | 圖片裁切、去白邊、合成 |
| `matplotlib` | 產生統計圖表 |
| `qrcode[pil]` | 產生 QR Code |
| `markitdown[pdf,docx,pptx,xlsx]` | 將 PDF／Word／PPT／Excel 轉成 Markdown |

---

## 📋 裝好之後

直接用白話告訴 AI 你要對哪些檔案做什麼即可，不用記套件名稱。三個好習慣：原檔先備份、先拿一份試做、做完抽查幾份。
（2026-12-10 移除原「痛點 ➔ 一句話 Prompt 對照表」：對照測試顯示直接請 AI 做得一樣好，對照表反而讓回覆塞滿套件名。原文見 git 歷史。）
