# Recipe Vault — 建置規格書

> 給 Claude Code 執行用。`chiling222/recipe-vault` repo 目前為空，從頭建立。
> 這份文件涵蓋完整的檔案結構、UI 設計、功能邏輯與部署設定。

---

## 目標

建立一個個人食譜收藏 PWA，部署至 GitHub Pages（`chiling222.github.io/recipe-vault/`）。
UI 風格為「溫暖手帳風」，米白底色、彩色低飽和分類色塊、分類優先的瀏覽流程。

**核心功能：**
- 貼上 IG / Threads / YouTube 文字或截圖，Claude API 自動解析成結構化食譜
- 依食材類型 / 料理方式分類瀏覽
- Google Drive 跨裝置同步（OAuth，單一 JSON 檔）
- PWA：可加入手機桌面，支援離線瀏覽已載入的食譜

---

## 設計語言

| 項目 | 規格 |
|------|------|
| 風格 | 溫暖手帳 / 日記感 |
| 頁面背景 | `#faf7f2`（米白） |
| 卡片背景 | `#ffffff` |
| 次要背景 | `#f3ede3` |
| 邊框色 | `#ece4d6` |
| 主文字 | `#2c1f0e` |
| 次要文字 | `#7a6650` |
| 輔助文字 | `#a8917a` |
| 字體 | `-apple-system, 'Helvetica Neue', sans-serif` |
| 卡片圓角 | `12px` |
| 按鈕圓角 | `8px` |
| pill 圓角 | `10px` |
| 陰影 | 無（只用 border） |

### 分類色塊（低飽和彩色）

每個食材 / 料理方式分類有專屬背景色與文字色：

| 分類 | 背景 | 文字（名稱） | 文字（次要） |
|------|------|-------------|-------------|
| 豬肉 | `#fde8d8` | `#8b3a1a` | `#c47a5a` |
| 蔬菜 | `#d8f0e0` | `#1a6b3a` | `#5a9a6a` |
| 海鮮 | `#d8eaf8` | `#1a4a7a` | `#5a7aaa` |
| 蛋/豆腐 | `#fef3d0` | `#7a5a10` | `#aa8a40` |
| 雞肉 | `#eeddf8` | `#5a2a7a` | `#8a5aaa` |
| 湯品 | `#fde8e8` | `#7a1a1a` | `#aa5a5a` |
| 快手菜 | `#d8f8f0` | `#1a5a4a` | `#4a8a7a` |
| 燉煮 | `#f8f0d8` | `#6a4a1a` | `#9a7a4a` |
| 涼拌 | `#e8d8f8` | `#4a1a6a` | `#7a4a9a` |

> 若 AI 解析出的分類不在上表，用豬肉的色票作為 fallback。

---

## 畫面規格

### 畫面 1：首頁（`view-home`）

**頂部 Header（sticky）**
- 左：`食譜庫`（20px, weight 700, `#2c1f0e`）
- 左下：`N 道料理`（11px, `#a8917a`）
- 右：Google Drive 同步按鈕（現有邏輯不變，只改樣式）
  - 未連線：pill 樣式，`#f3ede3` 背景，`#7a6650` 文字，`連接 Drive`
  - 已連線：同樣 pill，綠色文字 `#2d7a3a`，`已連接 Drive`

**搜尋列**
- 全寬，`#f3ede3` 背景，`border-radius: 8px`，padding `8px 12px 8px 34px`
- 左側 search icon `#a8917a`
- placeholder：`搜尋食譜或食材…`，顏色 `#c4aa90`

**切換 Toggle（依食材 / 依料理方式）**
- 兩個並排按鈕，各佔 50%
- 啟用：`#2c1f0e` 背景，`#faf7f2` 文字，`border-radius: 6px`
- 未啟用：`#f3ede3` 背景，`#7a6650` 文字
- 切換時重新渲染分類格狀

**分類格狀（2 欄 grid）**
- section label：`依食材分類` 或 `依料理方式`，9px，`#a8917a`，weight 600，letter-spacing 0.06em
- 每格 pill：`border-radius: 10px`，padding `10px 12px`，display flex，gap 8px
- pill 內容：
  - emoji icon（18px）
  - 分類名稱（11px, weight 700，對應色）
  - N 道（10px，對應次要色）
- 點擊進入 `view-category`

**AI 分類邏輯**
- 食材分類：Claude 解析食譜時，從 `ingredients` 陣列推斷主要食材類型，寫入 `category_ingredient` 欄位
- 料理方式：從 `tags` 或 `time` 推斷，寫入 `category_method` 欄位
- 首頁依目前 toggle 狀態決定用哪個欄位分組

**FAB（右下角）**
- 38×38px，`border-radius: 12px`，`#2c1f0e` 背景，白色 `+` icon
- 點擊：開啟 Add Sheet

---

### 畫面 2：分類列表（`view-category`）

**Header**
- 左側返回箭頭（24×24px 圓角方塊，`#f3ede3` 背景）
- 分類 emoji + 名稱（15px, weight 700）+ 道數（10px, `#a8917a`）

**食譜卡片列表**

每張卡片（`background: #ffffff`, `border: 0.5px solid #ece4d6`, `border-radius: 12px`, padding `12px`）：

```
[ emoji icon 40×40 圓角方塊（分類底色）]  [ 食譜名稱 13px weight 700          ]
                                          [ 食材預覽 10px #7a6650 truncate     ]
                                          [ ⏱ N分  [IG] or [YT] or [Thread] ]
```

- emoji icon：對應分類的淡彩背景，`border-radius: 8px`
- 食材預覽：前 4 個食材，逗號分隔，超出 truncate
- 時間：clock icon + 時間文字，10px，`#a8917a`
- 來源 badge：
  - IG → `#fde8d8` 背景，`#8b3a1a` 文字，`IG`
  - YouTube → `#fde8e8` 背景，`#8b1a1a` 文字，`YT`
  - Threads → `#f3ede3` 背景，`#5a4a3a` 文字，`Th`
  - 無來源 → 不顯示

- 點擊卡片 → 開啟 `view-detail`

**FAB** 同首頁

---

### 畫面 3：食譜詳細（`view-detail`，全螢幕 slide-in）

從右滑入（`transform: translateX(100%)` → `translateX(0)`）

**頂部**
- 返回按鈕（左）
- 食譜名稱（中，15px weight 600）

**內容**
```
[ emoji 大圖 48px ]
[ 食譜名稱 24px weight 700 ]
[ ⏱ N分   👥 N人份 ]
[ tags row ]

食材
  pill 列表（每個食材一個 #f3ede3 pill）

步驟
  1. [step text]
  2. [step text]  ← 數字用 #2c1f0e 實心圓 badge
  ...

備註（如有）
  淡色文字區塊，#f3ede3 背景

來源（如有）
  連結文字，#8b3a1a

[ 刪除按鈕 ] ← 底部，outline 樣式，紅色文字
```

---

### 畫面 4：新增食譜（Add Sheet，bottom sheet）

overlay 半透明黑背景 + sheet 從底部滑入

**Sheet 內容**
- handle bar（頂部置中，36×4px，`#ece4d6`）
- 標題：`新增食譜`（16px, weight 700）
- 副標：`貼文字或截圖，AI 幫你整理`（11px, `#a8917a`）

**textarea**
- `background: #ffffff`, `border: 0.5px solid #ece4d6`, `border-radius: 10px`
- min-height: `100px`
- placeholder：`貼上 IG 文字、YouTube 說明、或任何食譜描述…`

**按鈕列（兩格並排）**
- 左：「上傳截圖」— `#f3ede3` 背景，photo icon，`#7a6650` 文字
- 右：「AI 解析並儲存」— `#2c1f0e` 背景，sparkles icon，`#faf7f2` 文字

**支援格式提示（3 行）**
- IG / Threads 貼文文字
- YouTube 食譜說明欄
- 截圖直接上傳辨識

**狀態列**（現有邏輯，只改樣式）
- loading：`#f3ede3` 背景，spinner + 文字
- success：`#d8f0e0` 背景，`#1a6b3a` 文字
- error：`#fde8e8` 背景，`#7a1a1a` 文字

---

## 資料結構變更

在現有 recipe JSON 物件新增兩個欄位，由 Claude API system prompt 產出：

```json
{
  "category_ingredient": "豬肉",
  "category_method": "燉煮"
}
```

更新 system prompt，要求 Claude 回傳這兩個欄位：

```
"category_ingredient": 從以下選一個最符合的：豬肉、雞肉、牛肉、海鮮、蛋/豆腐、蔬菜、其他
"category_method": 從以下選一個最符合的：快手菜、燉煮、涼拌、湯品、烘焙、炒、其他
```

舊食譜（沒有這兩個欄位）：從 `tags` 或 `ingredients` 做 best-effort 推斷，或歸入「其他」。

---

## 動畫

| 元素 | 動畫 |
|------|------|
| Add Sheet 開 / 關 | `transform translateY` 0.3s `cubic-bezier(0.32, 0.72, 0, 1)` |
| Detail 頁進入 | `transform translateX` 0.3s `cubic-bezier(0.32, 0.72, 0, 1)` |
| 分類 toggle 切換 | 無動畫，直接重渲染 |
| 卡片點擊 | `scale(0.98)` active state |

---

## 需建立的檔案

| 檔案 | 說明 |
|------|------|
| `index.html` | 主程式，所有 UI + JS 邏輯 |
| `manifest.json` | PWA manifest，`start_url: /recipe-vault/` |
| `sw.js` | Service Worker，network-first for API，cache-first for assets |
| `icons/icon-192.png` | PWA icon |
| `icons/icon-512.png` | PWA icon |
| `.github/workflows/deploy.yml` | GitHub Actions，push to main → deploy to Pages |

**技術選型：**
- 純 HTML / CSS / Vanilla JS，無框架，無 build step
- Google Identity Services（`accounts.google.com/gsi/client`）做 OAuth
- `localStorage` 本地快取 + Google Drive JSON 檔同步
- Claude API：`claude-sonnet-4-20250514`，`/v1/messages`，key 由瀏覽器呼叫（不需後端）

---

## 完成條件

- [ ] 首頁顯示分類格狀（2 欄），有 toggle 切換食材 / 料理方式
- [ ] 點分類進入列表，卡片顯示 emoji、食材預覽、時間、來源 badge
- [ ] 詳細頁從右滑入，有食材 pill、步驟編號、刪除按鈕
- [ ] Add Sheet 從底部滑入，text + 截圖 + AI 解析完整可用
- [ ] Google Drive 同步按鈕樣式更新，功能不變
- [ ] 整體色調為米白 `#faf7f2`，分類 pill 使用對應彩色
- [ ] 舊食譜資料不遺失，自動補 `category_ingredient` / `category_method`
