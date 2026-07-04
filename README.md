# NotebookLM Cross-Review — 交叉分析 plugin（Claude Code）

在正式提案、上台簡報或 Demo 前，讓 **NotebookLM** 扮演「產品交叉審計官」，
自動比對你的「產品願景」與「正式企劃書」是否一致，揪出過度承諾、技術不誠實、
Demo 現場翻車風險，並反覆修正到 NotebookLM 明確蓋章核准為止。

> 審核官 = NotebookLM（嚴格、只看事實，不做摘要）。
> 執行者 = Claude Code（讀檔、整理問題、改文件、送審、產報告）。
> 核准唯一憑證 = NotebookLM 逐字輸出「可以了，生成核准章」。

---

## 這個 skill 適合誰

- 要交企劃書、上台簡報、比賽 Demo 前，想先自己抓一輪漏洞的人。
- 擔心企劃書寫得太漂亮、但技術根本做不到，怕被評審一問就穿幫。
- 想要有個「非人情、只看邏輯」的審核者，而不是自己審自己。

---

## 安裝前必看：這個 skill 需要兩個額外工具

跟一般 plugin 不一樣，這個 skill 需要 Claude Code 能操作 **NotebookLM** 網頁
（透過瀏覽器自動化），所以裝 plugin 之前，要先裝好兩個 MCP 工具。**這步驟只需要
做一次**，之後所有專案都能直接用。

打開終端機（Terminal，不是在 `claude` 對話裡面），依序執行：

```bash
claude mcp add --scope user notebooklm -- npx -y notebooklm-mcp@latest
claude mcp add --scope user playwright -- npx -y @playwright/mcp@latest
```

- 第一次連線時可能會顯示「Failed to connect」，這是正常的（`npx` 在背景下載套件），
  等 30 秒左右再用 `claude mcp list` 確認兩個工具都顯示已連線即可。
- 裝完不需要重開機，下次啟動 `claude` 就會生效。

### 還要準備：登入 NotebookLM ＋ 建立一個叫「交叉分析」的筆記本

1. 到 [notebooklm.google.com](https://notebooklm.google.com) 建立一個**名稱為
   「交叉分析」**的筆記本（名字要一模一樣，這是 skill 找筆記本的依據）。
2. 第一次實際使用這個 skill（見下方「怎麼用」）時，如果你的 Google 帳號還沒
   在 NotebookLM 登入過，Claude Code 會自動偵測到並跳出瀏覽器視窗引導你登入——
   帳密由你自己在瀏覽器裡輸入，Claude 不會代替你輸入或看到密碼。
3. **第一次使用時，這個登入畫面可能會跳出兩次，這是正常的，不是重複或卡住**：
   這個 skill 背後用了兩個各自獨立、各自有自己瀏覽器身分的工具（NotebookLM
   本身一次、負責自動清理與備援上傳的瀏覽器自動化一次），所以可能會被要求
   登入 Google 帳號兩次，都用同一個帳號登入即可。兩次都登入完成後，之後每次
   使用都不用再登入。
4. 不需要額外先做什麼「觸發」的動作，直接照下方「怎麼用」開始使用即可，登入
   跟找筆記本都是 skill 自己第一次執行時會處理的事。

---

## 安裝（兩種方式擇一，或都裝也可以）

兩種方式差別在於**之後打指令想打多短**，先看下面對照表再選：

| | Plugin 安裝 | 手動複製安裝 |
|---|---|---|
| 好處 | 之後可以透過 plugin 機制一鍵更新 | 指令最短，跟作者本人用的完全一樣 |
| 缺點 | 明確指令要多打一段 plugin 名稱 | 之後 skill 更新要自己重新複製一次 |
| 自然語言呼叫 | ✅（例如「幫我審一下企劃書」） | ✅（例如「幫我審一下企劃書」） |
| 明確指令呼叫 | `/notebooklm-cross-review:交叉分析skill` | `/交叉分析skill` |

不確定選哪個就選「方式 A」，兩種都裝也不會衝突。

### 方式 A — Plugin 安裝（推薦，之後好更新）

**從 GitHub（最方便分享）**，在 Claude Code 裡：

```
/plugin marketplace add yongcheese/notebooklm-cross-review
/plugin install notebooklm-cross-review@notebooklm-cross-review
```

或直接打 `/plugin`，在面板裡找到 **NotebookLM Cross-Review** 按 **Install**。

**或從本機資料夾（不用 GitHub）**：把這個資料夾放到電腦任一處，然後：

```
/plugin marketplace add /path/to/notebooklm-cross-review
/plugin install notebooklm-cross-review@notebooklm-cross-review
```

裝完**重開 Claude Code**。

### 方式 B — 手動複製安裝（想打跟作者一樣的短指令 `/交叉分析skill`）

1. 下載這個 repo，不需要會用 git，兩種方式擇一：
   - **不會用 git 的人**：打開 [GitHub 頁面](https://github.com/yongcheese/notebooklm-cross-review)，
     按右上角綠色的 **Code** 按鈕 → **Download ZIP**，下載後解壓縮即可。
   - **習慣用 git 的人**：
     ```
     git clone https://github.com/yongcheese/notebooklm-cross-review.git
     ```
2. 把裡面的 `plugins/notebooklm-cross-review/skills/交叉分析skill` 整個資料夾，
   複製到你自己的 `~/.claude/skills/` 資料夾底下（複製過去後路徑會變成
   `~/.claude/skills/交叉分析skill`）。
3. **重開 Claude Code**。

這樣裝完之後就能直接打 `/交叉分析skill`，不需要任何 plugin 名稱前綴。缺點是
以後這個 skill 有更新，不會自動跟著更新，要重新下載一次、把資料夾覆蓋過去。

---

## 怎麼用

裝好（方式 A 或 B 都算裝好）、也建立好「交叉分析」筆記本之後，有兩種方式可以
叫它動起來：

**方式一（推薦，不用背指令）**：直接跟 Claude Code 說類似：

- 「幫我審一下企劃書」
- 「這份 Demo 會不會翻車」
- 「交叉分析一下我的願景文件和企劃書」

Claude Code 會自動認出這是要用這個 skill，不需要打任何指令，不管你是用方式 A
還是方式 B 安裝都一樣。

**方式二（明確指定，適合怕講的話 Claude 聽不懂的人）**：直接打指令，
指令長怎樣要看你當初怎麼安裝的（見上方安裝章節的對照表）：

- 用**方式 A（plugin）**安裝：`/notebooklm-cross-review:交叉分析skill`
- 用**方式 B（手動複製）**安裝：`/交叉分析skill`

不確定裝好了沒、或忘記指令長怎樣，可以打 `/` 叫出選單找找看。

不管用哪一種方式，Claude Code 都會問你要交叉分析哪些檔案，至少需要準備：

1. **原始發想 / 願景概念文件** — 最早期的產品想法、功能願景、使用情境。
2. **正式企劃書 / 產品規格書** — 對外提案、競賽企劃、上台簡報內容。

如果有技術限制文件或 Demo 截圖說明，也可以一併提供，會分析得更準。

---

## 會發生什麼事

1. Claude Code 把兩份文件送進「交叉分析」筆記本，請 NotebookLM 針對四個維度審核：
   願景 vs 企劃是否一致、有沒有過度承諾、技術限制會不會讓 Demo 翻車、實機展示
   跟願景/使用者旅程有沒有衝突。
2. NotebookLM 給出 PASS / FAIL / 警示的審計報告。
3. Claude Code 依報告修正企劃書，另存新版（`_cross_review_v1`、`v2`…），絕對不會
   覆蓋你的原始檔案。
4. 修正版再送回 NotebookLM 覆核，直到拿到 NotebookLM 逐字輸出的核准句
   「可以了，生成核准章」（最多循環 5 輪，若都不過會列出人工處理清單）。
5. 產生一份簡短報告，說明原本哪裡有問題、改了什麼、為什麼可以過關。
6. 自動清理：刪掉過程版本檔案（只留原始檔＋核准版＋報告），也會清空這次匯入
   NotebookLM 的來源與對話紀錄，不會留垃圾在你的筆記本裡。

---

## 常見狀況

- **NotebookLM 原生上傳檔案偶爾不穩**：skill 會自動改用瀏覽器自動化上傳，不需要
  你介入。
- **筆記本找不到「交叉分析」**：請確認名稱完全一致（含全形/半形字），或讓 Claude
  Code 引導你建立。
- **審核卡住不核准**：這是 NotebookLM 真的覺得有問題，不是 bug——看它給的理由，
  照建議修改即可。

---

## 授權

MIT。
