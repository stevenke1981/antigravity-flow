# Antigravity Flow（`antigravity-flow`）

[English](./README.md) | **繁體中文**

這是一個 Antigravity 外掛，讓 AI 代理透過 Antigravity 內建的 `browser` 子代理，幫你操作 **Google Flow**（[flow.google.com](https://flow.google.com)）來製作 AI 影片：從故事構想、分鏡規劃、角色與素材建立、鏡頭生成，到剪輯成片與下載，一路完成。

不需要安裝任何 MCP 伺服器或 Playwright，只要有 Antigravity（`agy`）和一個 Google Flow 帳號即可。

---

## 安裝

### 方法一：從 GitHub 安裝（推薦）

```bash
agy plugin install https://github.com/stevenke1981/antigravity-flow
```

確認安裝成功：

```bash
agy plugin list
```

看到 `antigravity-flow (enabled, …)` 與 `6 skills, 1 rule` 就代表完成。

### 方法二：本機開發（修改後立即生效）

macOS / Linux：

```bash
git clone https://github.com/stevenke1981/antigravity-flow.git
ln -s "$(pwd)/antigravity-flow" ~/.gemini/config/plugins/antigravity-flow
```

Windows（PowerShell，使用 junction，不需要系統管理員權限）：

```powershell
git clone https://github.com/stevenke1981/antigravity-flow.git
cmd /c mklink /J "$env:USERPROFILE\.gemini\config\plugins\antigravity-flow" "$PWD\antigravity-flow"
```

檢查外掛結構是否正確：

```bash
agy plugin validate . --strict
```

### 更新、停用與移除

| 動作 | 指令 |
| :--- | :--- |
| 更新到最新版（方法一安裝者） | 再執行一次 `agy plugin install https://github.com/stevenke1981/antigravity-flow` |
| 暫時停用 | `agy plugin disable antigravity-flow` |
| 重新啟用 | `agy plugin enable antigravity-flow` |
| 移除 | `agy plugin uninstall antigravity-flow` |

也可以在 Antigravity 的 **Customizations** 頁面開關外掛。

---

## 使用前準備

1. **Google Flow 帳號**：第一次使用時，代理會打開瀏覽器窗格。如果尚未登入，請**自己在窗格裡登入 Google**（代理不會也不能幫你輸入帳密），登入後告訴代理「好了」即可繼續。
2. **Credits（點數）**：生成影片、圖片、延長片段、4K 匯出都可能消耗 Flow credits，實際花費依你的方案而定。代理一律以 Flow 畫面上的 `Generating will use <N> credits` 為準，不會假設免費。
3. **本機素材（選用）**：如果有角色設定圖、產品照片、關鍵影格，先放在專案資料夾裡，告訴代理檔案路徑即可。

---

## 快速開始：三步驟做出一支短片

你可以直接用中文下指令，代理會自動挑選對應的技能。

**第 1 步：規劃分鏡（不花任何 credits）**

> 幫我規劃一支 4 個鏡頭的科幻短片，主角是在雨夜東京追查線索的女偵探，16:9，用 Google Flow 製作。

代理會產出 `storyboard.md`，包含角色／素材清單、每個鏡頭的 prompt、運鏡、音效與建議模型。你可以先修改這份檔案再往下做。

**第 2 步：建立角色與素材**

> 依照 storyboard.md 在 Google Flow 建立專案，並上傳 `./refs/detective.png` 當作主角。

**第 3 步：生成鏡頭並剪成一支影片**

> 依照 storyboard.md 生成所有鏡頭，然後組成一個 Scene 並下載 1080p 成品到 `./outputs/final/`。

預設是**檢查點模式**：代理會先列出每個鏡頭的模型、長度與**實際 credits 花費**，等你確認才按下生成。

---

## 六個技能

| 技能 | 用途 | 會花 credits 嗎？ | 你可以這樣說 |
| :--- | :--- | :--- | :--- |
| `flow-director` | 把故事、腳本或構想轉成 `storyboard.md` 分鏡表 | 不會 | 「幫我把這段腳本拆成 Flow 分鏡」 |
| `flow-ingredients` | 建立／開啟專案、上傳參考圖、建立角色（Characters）、生成可重複使用的圖片素材 | 上傳不會；生成可能會 | 「在 Flow 幫我建立一個叫『雨夜偵探』的角色」 |
| `flow-generate` | 生成單一鏡頭或整份分鏡的影片、檢查成果、下載片段 | 會 | 「生成 S01 和 S02，各出 2 個版本」 |
| `flow-scene-builder` | 把片段排進 Scene、擷取影格、延長片段（Extend）、影片編輯、下載成片 | 排列與下載不會；Extend／編輯會 | 「把 S01 到 S04 組成一個 Scene 並下載」 |
| `flow-tools` | 使用 Flow 的 `Explore tools`（34 個官方模板與社群工具），或用 `Create tool` 自建小工具 | 建立工具不會；工具內生成可能會 | 「用 Video Resizer 把這支影片改成 9:16」 |
| `flow-sync` | 維護用：唯讀檢查 Flow 網站的最新變化，並更新本外掛 | 不會 | 只能輸入 `/flow-sync` 觸發 |

### 下載畫質選項

| 選項 | 費用 |
| :--- | :--- |
| `270p Animated GIF` | 免費 |
| `720p Original size` | 免費 |
| `1080p Upscaled` | 免費（建議預設） |
| `4K Upscaled · 50 credits` | 50 credits（檢查點模式會先問你） |

---

## 兩種執行模式

### 檢查點模式（預設）

代理會自動完成所有準備工作（開專案、切到手動模式、設定模型與解析度），但在**每次花 credits 之前停下來**，列出實際花費等你確認。

- 單一鏡頭：每次生成前確認。
- 批次生成（例如「生成所有鏡頭」）：一次列出整批的總花費，**只確認一次**。

### 全自動模式

在指令裡加上以下任一說法（任何語言皆可），代理就會一路做到底，不逐步詢問：

- 「自動模式」、「全自動」、「不用問我」、「無人值守」
- `auto mode`、`full-auto`、`run unattended`、`without asking`

做到一半也可以回覆「切換到自動模式」。

**建議同時設定 credits 上限：**

> 用全自動模式依照 storyboard.md 生成所有鏡頭並組成 Scene，最多花 200 credits。

全自動模式的保護機制：

- 開始前會先算出**預估總花費**並告訴你。
- 你有設上限就以上限為準；沒設就以預估總額為上限。
- 自動重試也計入花費，**快超過上限時會停下來問你**。

> 注意：只說「生成所有鏡頭」**不會**進入全自動模式，仍是檢查點模式。

---

## 一定會停下來交給你的情況

不論哪種模式，遇到以下情況代理都會暫停：

- **Google 登入**：請自己在瀏覽器窗格內登入。
- **CAPTCHA／機器人驗證**：請自己完成驗證，代理不會嘗試破解。
- **Credits 不足或付款頁面**：請自行儲值，或改用較便宜的模型（例如 `360p` 或 `Veo 3.1 - Lite`）。

**內容政策阻擋**：如果某個鏡頭被 Flow 的安全過濾擋下，代理**不會**改寫 prompt 嘗試繞過，而是標記為 `blocked`、跳過並繼續其他鏡頭，最後統一列給你決定怎麼修改。

---

## 分鏡檔 `storyboard.md` 的使用技巧

- 每個鏡頭都有 `Status` 欄位：`pending`、`generated`、`favorited`、`added-to-scene`、`downloaded`、`blocked`、`failed`。
- **中斷後可以接續**：再說一次「依照 storyboard.md 生成鏡頭」，代理只會處理 `pending` 和 `failed` 的鏡頭。
- 想重拍某個鏡頭，把它的 `Status` 改回 `pending` 即可。
- 檔頭的 `Credit Budget` 可以直接寫上限，例如 `200 credits`。
- Flow **沒有**獨立的運鏡控制選單，所有運鏡（推軌、環繞、搖鏡等）都要寫在 prompt 裡；`flow-director` 會自動幫你寫好。

---

## 模型建議（2026-11 校準）

| 用途 | 建議模型 |
| :--- | :--- |
| 正式影片 | `Omni 1.2 Flash`（`720p`，角色與場景一致性最好） |
| 便宜草稿／測時間 | `Veo 3.1 - Lite [Lower Priority]`、`Veo 3.1 - Lite`，或 `Omni 1.2 Flash` 的 `360p` |
| 圖片素材 | `Nano Banana 2.1`（預設）、`Nano Banana 2 Lite`、`Nano Banana Pro` |

**即將下架（2026-12-05）**：`Omni 1.1 Flash`、`Veo 3.1 - Fast`、`Veo 3.1 - Quality`。外掛不會再推薦這些模型，分鏡裡若寫到會自動提醒並建議改用 `Omni 1.2 Flash`。

---

## 讓外掛跟上 Flow 的更新：`/flow-sync`

Google Flow 的介面與模型更新得很快。當你發現代理找不到按鈕，或 Flow 推出新功能時，輸入：

```
/flow-sync
```

代理會用**完全唯讀、不花 credits** 的方式檢查 Flow 網站的 7 個主要畫面，比對外掛內容後：新增新功能、修正改名的按鈕、移除已下架的模型，最後回報變更清單。

- 這個技能**只能手動觸發**，一般對話不會自動執行。
- 檢查時只會使用你現有的專案，不會建立新專案、角色或 Scene。

---

## 常見問題

**Q：代理一直要我登入，但我已經登入了？**
外掛會先檢查頁面上是否有 `Account details` 頭像與 `+ New project` 按鈕；確認已登入就會直接跳過。如果仍被要求登入，代表瀏覽器窗格的工作階段確實未登入，請在窗格內登入一次。

**Q：下載的檔案在哪裡？**
代理會回報瀏覽器下載的路徑，並依你的要求整理到專案資料夾，例如 `./outputs/shots/S01.mp4`、`./outputs/final/<片名>.mp4`。

**Q：可以只用 Flow 的工具，不做影片嗎？**
可以。例如「用 Flow 的 Shot Explorer 幫這張圖找新角度」，或「用 Create tool 做一個復古像素風濾鏡工具」（建立工具目前不花 credits）。

**Q：我修改了外掛檔案，為什麼沒生效？**
用方法一安裝的是一份複本，修改原始碼後需要重新執行 `agy plugin install …`。想要即時生效，請改用方法二的連結方式。
