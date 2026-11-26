# TabPilot

**Bring your own API key. Chat with AI and let it operate browser tabs.**

TabPilot 是 Chrome 側邊欄 AI 助手，支援自備 API key（BYOK）。可作純對話，或讓 Agent 在目前分頁及該次任務自行建立的分頁上操作。

> **目前版本：v0.3.1 · 開發版**
> 本 repository 提供可載入的 extension ZIP，不提供完整開發專案、測試程式或任何 API key。

## 下載與安裝

1. 從 [Releases](https://github.com/chingnami/TabPilot-Extension/releases/latest) 下載 `TabPilot-v0.3.1.zip`。
2. 解壓 ZIP，得到 `TabPilot` 資料夾；內有 `manifest.json`。
3. 在 Chrome 開啟 `chrome://extensions/`，開啟 **開發人員模式**。
4. 按 **載入未封裝項目（Load unpacked）**，選取該 `TabPilot` 資料夾。
5. 在工具列開啟 TabPilot icon，進入側邊欄，按右上角 **⚙️** 設定 AI。

這是手動安裝的開發版，尚未在 Chrome Web Store 發佈。請勿刪除已載入的資料夾。

## 功能

- **側邊欄對話**：純聊天或 Agent 瀏覽器操作模式。
- **對話紀錄**：側邊欄顯示最近三次 sessions；其他歷史保留在本機，設定頁可管理及匯出。
- **多個 AI 設定檔**：各自設定 provider、endpoint、API key、model 與 API 格式。
- **Providers**：Custom OpenAI-compatible、OpenAI、OpenRouter、DeepSeek，以及 Gemini／Anthropic 原生 API adapters。
- **推理力度**：兼容 API 可選 model 支援的 level；設定檔可限制可用選項。Gemini／Anthropic 原生 adapters 目前不傳送推理設定。
- **Vision**：可沿用目前模型或另設 vision profile；Agent 可按需要截圖分析。
- **確認模式**：逐次詢問，或自動執行已支援操作。
- **狀態與外觀**：Agent 執行時頁面邊緣彩光，可關閉；Light／Dark／跟隨系統。
- **語言**：繁體中文／English 介面，以及獨立的 AI 回答語言設定。

## 設定 AI

在設定頁新增 profile，填寫：

- Provider 與 **Base URL**；preset 可以協助填入，也可自行編輯。
- 自己的 **API key**。
- 完整的 **model identifier**；Custom endpoint 可能使用 deployment 名稱，請依服務商設定填寫。
- **Chat Completions／Responses**，或對應 provider 的原生 API。
- Model 是否支援 **工具呼叫**與 **vision**，以及兼容 API 的推理力度。

使用 **Test text／Test tools／Test vision** 檢查實際連線。Provider 名稱不代表其所有模型都支援 vision、tools 或 reasoning；不支援的參數可能返回 HTTP 400。測試 vision 回傳文字僅表示請求取得回應，不是模型視覺辨識正確率的驗證。

**更換 provider 或 endpoint origin 時，需重新輸入該服務的 key。** 同一 provider／origin 的原有 key 可保持遮罩、留空保留。

## 使用 Agent

1. 開啟你要操作的普通 HTTP(S) 網頁，再點 TabPilot icon。
2. 選擇 AI profile、**Agent** mode、推理設定及確認模式。
3. 輸入任務，例如搜尋資料、填寫一般表單或導航網頁。
4. 首次讀取網站時，按提示授予該網站權限；Chrome 的原生權限確認不能繞過。
5. 使用 **Pause／Resume／Stop** 控制任務。

Agent 僅操作任務開始時的分頁及該次任務建立的分頁；你切換到其他既有分頁不會自動擴大控制範圍。

### 自動執行風險

**Always allow** 可不經逐次確認而點擊按鈕。網站可能因此提交資料、發送訊息、刪除內容或購買。只在你理解任務及網站行為時啟用；操作結果仍需自行核對。網站權限、敏感欄位阻擋、有限工具及步數上限仍然保留。

## 私隱與安全

- API keys 儲存在本機 Chrome 的 `chrome.storage.local`，僅供 trusted extension contexts 存取；**不是加密保險庫**。
- Keys 發往 profile 指定的 AI endpoint，不同步到 Chrome Sync，也不隨 ZIP 提供。Extension 沒有自建後端或 telemetry。
- 純對話不會自動讀取頁面；勾選附加頁面或開始 Agent 任務時，網頁資料會發往你選擇的 AI 服務。
- Vision 截圖會遮蓋辨識到的輸入區域，但**不能保證遮蓋所有頁面敏感內容**。請勿在銀行、密碼、付款或其他私密頁面使用截圖分析。
- 密碼、付款、OTP、API key／token 等辨識出的敏感欄位不能由 Agent 操作；這不是完整的秘密資料偵測系統。
- 網頁內容視為不可信；prompt injection 風險仍不能完全消除。
- 不提供任意模型生成 JavaScript 執行、檔案上傳或自動登入。
- 本 repository 不包含使用者資料、API keys 或瀏覽器 profile。

## 已知限制與測試範圍

- 不保證跨 iframe／shadow DOM 或特殊自訂 widgets；Chrome 內部頁面、CAPTCHA 及登入驗證不支援。
- 截圖須具備 Chrome 的 activeTab 權限；在目標分頁點 extension icon。直接將側邊欄 HTML 開成普通分頁不會授予該權限。
- Anthropic 直接瀏覽器存取受 provider／帳戶政策限制，部分配置即使請求格式正確仍可能拒絕。
- v0.3.1 開發專案完整自動測試 **135／135 通過**。Chrome 已實測 profile 新增／儲存／重新開啟、新對話圖示及推理選擇保存；`high` 確實送入本機測試 API 請求。
- 先前 browser integration 已測原生 Gemini／Anthropic 格式與串流、Agent 操作及彩光。API 回應使用**明確標記的本機模擬服務**，不是 live provider 認證。
- **沒有使用真 provider 帳戶驗證各家 API、CORS 或每個 model 的 tools／vision／reasoning 能力。** 不應將 transport 測試視為所有模型功能的保證。

## 更新

1. 下載新 ZIP，先備份目前 extension 資料夾。
2. 將新 `TabPilot` 內容覆蓋到你目前已載入的 extension 資料夾，保持原路徑。
3. 在 `chrome://extensions/` 按 TabPilot 的 **重新載入 ↻**，確認版本。
4. 關閉並重新開啟側邊欄。

通常不需移除 extension；移除可能刪除其本機設定及 sessions。

## v0.3.1 修正

- 修正新增／載入 profile 的控制項初始化錯誤。
- 新對話保持 compact **＋** icon；語言切換只更新提示及 accessible label。
- 推理選項不再無說明地全部鎖住；提供能力設定入口及不支援參數的提示。
- 推理选择保存於 session，重新開啟後仍保留。

遇到問題可在 [Issues](https://github.com/chingnami/TabPilot-Extension/issues) 回報版本、Chrome 版本、重現步驟及遮罩後錯誤。**請勿提交 API key、token、私密對話或含敏感資料的截圖。**
