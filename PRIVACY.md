# 譯點 DotTranslate 隱私權政策 / Privacy Policy

最後更新：2026-12-20

## 中文

譯點是一個在你的瀏覽器裡執行的翻譯擴充功能。**開發者沒有任何伺服器，也不會收集、儲存或接收你的任何資料。**

**會送出哪些資料、送到哪裡**（只在你使用翻譯功能時，且只送出要翻譯的文字）：

| 你選的引擎 | 文字送到 |
|---|---|
| 免費（預設） | 不送出：由 Chrome 內建翻譯在你的電腦上處理。內建翻譯無法使用時，送到 MyMemory（api.mymemory.translated.net）。查單字時，單字本身送到 Free Dictionary API（api.dictionaryapi.dev）。 |
| Claude | 送到 Anthropic 的 Claude API（api.anthropic.com），使用你自己的 API 金鑰；截圖翻譯會送出你框選的畫面範圍。 |
| Google | 送到 Google Cloud Translation API（translation.googleapis.com），使用你自己的 API 金鑰；單字也會送到 Free Dictionary API。 |

這些服務依各自的隱私權政策處理資料。

**存在你電腦上的資料**（chrome.storage.local，不會上傳）：設定、你填的 API 金鑰（以 AES-GCM 加密，網頁無法讀取）、翻譯快取、本月用量統計。移除擴充功能時一併刪除。

**不做的事**：不追蹤瀏覽紀錄、不做分析或廣告、不出售或分享資料、不讀取你沒有要求翻譯的網頁內容以外的任何東西。整頁翻譯只在你按下翻譯（或把網站加入「總是翻譯」）時才讀取該頁文字。

## English

DotTranslate runs entirely in your browser. **The developer operates no servers and does not collect, store or receive any of your data.**

Text is sent only when you translate, and only the text being translated: with the Free engine it stays on your computer (Chrome's built-in translator), falling back to MyMemory (api.mymemory.translated.net) when the built-in translator is unavailable, and single words are looked up in the Free Dictionary API (api.dictionaryapi.dev). With the Claude or Google engine, text goes directly to Anthropic (api.anthropic.com) or Google Cloud Translation (translation.googleapis.com) using **your own** API key; screenshot translation sends the area you select. Those services handle data under their own privacy policies.

Stored locally only (chrome.storage.local): settings, your API keys (AES-GCM encrypted, not readable by web pages), a translation cache and this month's usage counters. Removing the extension deletes them. No tracking, analytics, ads, or selling or sharing of data.

Contact: （請填你的聯絡信箱 / your contact email）