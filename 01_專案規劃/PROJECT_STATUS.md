# 福星AI工廠 PROJECT STATUS

更新日期：2026-06-16  
工作區：`C:\Users\ian09\福星AI工廠`

這份文件是給下一位 AI 接手用的狀態摘要。請先讀完本檔，再依照「下一步建議」繼續工作。

## 目前定位

福星AI工廠是一套個人內容工廠，用來把「福星何大師」的定位轉成可發布內容。

核心身份：

1. AI 老師
2. 命理師
3. 減重教練

目前目標不是全自動發布，而是先建立一個穩定的半自動內容流程：

```text
主題
-> FB 貼文
-> Threads 貼文
-> 圖片 Prompt
-> 影片 Prompt
-> 人工確認
-> 發布或進入剪輯流程
```

## 1. 已安裝的 Skills

### 本機 Codex skills

已在 `C:\Users\ian09\.codex\skills` 看到下列 skills：

- `ai-media-generator`：已安裝，負責 AI 圖片、影片、音樂等生成提示詞與工作流。
- `social-post`：已安裝，負責社群貼文、FB / IG / Threads / X 文案與語氣學習。
- `html-slide-builder`
- `humanizer`
- `ig-caption-writer`
- `interactive-occult-webapp`
- `weekly-github-ig-poster`
- `frontend-design`
- `find-skills`
- `playwright`
- `publish-static-site`
- `sora`
- `doc`
- `pdf`
- `startup-sync`
- `shutdown-sync`
- `project-init-sync`
- `.system`
- `codex-primary-runtime`

### 本機 agents skills

已在 `C:\Users\ian09\.agents\skills` 看到下列 skills：

- `higgsfield-generate`
- `higgsfield-marketplace-cards`
- `higgsfield-product-photoshoot`
- `higgsfield-soul-id`

### 工作區內已下載的 skill / repo

位於 `02_GitHub專案/`：

- `ai-media-generator`：含 `SKILL.md`，已同步安裝到 Codex skills。
- `claude-skill-social-post`：payload 位於 `social-post/`，已同步安裝為 `social-post`。
- `claude-skill-code-cleanup`：含 `code-cleanup-helper/SKILL.md`，目前看起來是已下載，未確認已安裝到 `.codex/skills`。
- `video-autopilot-kit`：影片自動化工具包，已下載，尚未進入實作整合。
- `openai-cookbook`：OpenAI 範例庫，已下載作參考。
- `openai-quickstart-node`：OpenAI Node 快速開始範例，已下載作參考。
- `remotion`：程式化影片工具，已下載作參考。

## 2. 已建立的文件

### 根目錄文件

- `HAO_START_HERE.md`：早期總起點文件，但目前讀取時有明顯編碼亂碼，必要時建議重整。
- `INSTALL_LOG.md`：安裝紀錄；記錄 `social-post` 與 `ai-media-generator` 的安裝過程，但部分內容有編碼亂碼。
- `video-autopilot-kit_新手版導讀.md`：影片自動化工具包的新手導讀。

### `01_專案規劃/`

- `福星內容工廠V1.md`
- `福星內容工廠V1操作手冊.md`
- `福星內容工廠V2 Roadmap.md`
- `福星內容工廠V2_MVP.md`
- `PROJECT_STATUS.md`：本檔，最新接手狀態。

### `02_GitHub專案/`

- `00_Hao專案總覽.md`：整理主要 repo 與用途，但部分內容有編碼亂碼。
- `01_安裝順序建議.md`
- 多個已 clone 的 GitHub 專案資料夾，見上方「工作區內已下載的 skill / repo」。

### `04_提示詞/`

- `福星FB風格模板.md`：目前最重要的語氣模板。這是 V1 身份定位版，尚未讀取真實 FB 貼文樣本。
- `福星主題庫.md`：已建立 AI 老師、命理師、減重教練三大類主題庫，各 50 個主題。

### `05_成果輸出/`

已有下列成果文件：

- `AI不會取代你_ai-media-generator測試.md`
- `AI不會取代你_社群貼文.md`
- `八字不是宿命_內容工廠V1.md`
- `2026-06-16_八字不是宿命/`

`2026-06-16_八字不是宿命/` 是目前最完整的一組內容包，內含：

- `01_FB貼文.md`
- `02_Threads貼文.md`
- `03_電影調光海報Prompt.md`
- `04_多巴胺高飽和圖卡Prompt.md`
- `05_15秒短影音Prompt.md`
- `06_檢查清單.md`
- `README.md`

## 3. 目前工作流

目前採用 V2 MVP 工作流。

輸入格式建議：

```text
請使用福星內容工廠V2_MVP流程：
主題：{一句主題}
角度：{AI老師 / 命理師 / 減重教練 / 福星整合觀點}
目標：{FB貼文 / Threads / 圖片Prompt / 影片Prompt / 全部}
語氣：福星何大師，親切、直接、白話、有老師提醒感，不誇大、不恐嚇、不硬銷
```

標準輸出資料夾：

```text
05_成果輸出/YYYY-MM-DD_主題名稱/
```

標準輸出檔案：

```text
01_FB貼文.md
02_Threads貼文.md
03_電影調光海報Prompt.md
04_多巴胺高飽和圖卡Prompt.md
05_15秒短影音Prompt.md
06_檢查清單.md
README.md
```

使用規則：

- 寫 FB / Threads 時優先參考 `04_提示詞/福星FB風格模板.md`。
- 選題時優先參考 `04_提示詞/福星主題庫.md`。
- 產圖片、影片、音樂 prompt 時使用 `ai-media-generator` skill。
- 產社群貼文時使用 `social-post` skill。
- 所有發布前內容都要人工確認，不自動發布。
- 避免「保證改命」「神準」「保證減重」「直銷硬銷」等高風險說法。
- 不要在 FB 正文直接放外部連結；必要時放留言或私訊。

## 4. 已完成的成果

### 已完成基礎建設

- 已建立工作區主結構：`01_專案規劃`、`02_GitHub專案`、`03_我的產品`、`04_提示詞`、`05_成果輸出`。
- 已下載主要參考 repo：`ai-media-generator`、`claude-skill-social-post`、`claude-skill-code-cleanup`、`video-autopilot-kit`、`openai-cookbook`、`openai-quickstart-node`、`remotion`。
- 已安裝並可用的核心 skills：`social-post`、`ai-media-generator`。
- 已建立福星何大師 FB 風格模板 V1。
- 已建立福星主題庫，包含 AI 老師、命理師、減重教練三大類主題。

### 已完成第一組 MVP 內容包

主題：`八字不是宿命，而是人生使用說明書`

位置：

```text
05_成果輸出/2026-06-16_八字不是宿命/
```

已完成：

- FB 貼文
- Threads 貼文
- 電影調光海報 Prompt
- 多巴胺高飽和圖卡 Prompt
- 15 秒短影音 Prompt
- 檢查清單
- README

檢查結果：

- 內容已符合「福星何大師 / AI老師 / 命理師 / 減重教練」定位。
- 沒有使用「賀寶芙」或直銷相關字眼。
- 沒有保證減重、改命、神準等高風險說法。
- 發布前仍需要人工確認語氣、圖片平台、影片平台與最終發布版本。

## 5. 下一步建議

### 優先順序 1：把第一組內容包跑完實際生成

從這兩個檔案開始：

```text
05_成果輸出/2026-06-16_八字不是宿命/03_電影調光海報Prompt.md
05_成果輸出/2026-06-16_八字不是宿命/05_15秒短影音Prompt.md
```

建議先做：

1. 用 `03_電影調光海報Prompt.md` 生成一張主視覺。
2. 用 `05_15秒短影音Prompt.md` 生成一支 15 秒短影音。
3. 人工檢查中文字、字幕、命理語氣與品牌安全。
4. 把實際生成結果記錄回同一個成果資料夾。

### 優先順序 2：補齊真實語氣樣本

目前 `福星FB風格模板.md` 是身份定位版，不是真實樣本分析版。

下一步可請使用者提供：

1. 過去 20 篇 FB 貼文
2. 最喜歡的 3 篇貼文
3. 不想再出現的語氣
4. 常用稱呼與口頭禪
5. 主要產品或服務說明

取得後，把 `福星FB風格模板.md` 升級成 V2。

### 優先順序 3：修復或重整亂碼文件

下列文件讀取時有明顯亂碼，建議不要直接當作唯一事實來源：

- `HAO_START_HERE.md`
- `INSTALL_LOG.md`
- `01_專案規劃/福星內容工廠V2_MVP.md`
- `02_GitHub專案/00_Hao專案總覽.md`

可用目前結構與本 `PROJECT_STATUS.md` 反向重建乾淨版本。

### 優先順序 4：確認 `claude-skill-code-cleanup` 是否要安裝成 Codex skill

目前工作區已下載：

```text
02_GitHub專案/claude-skill-code-cleanup/code-cleanup-helper/SKILL.md
```

但 `.codex/skills` 清單中未看到對應的 `code-cleanup-helper` 或 `claude-skill-code-cleanup`。若之後要用它整理 prompt、README、AGENTS 或專案文件，建議先確認是否要安裝。

### 優先順序 5：建立專案級 AGENTS.md

工作區目前不是 Git repo 根目錄，且未看到專案級 `AGENTS.md`。建議新增：

```text
AGENTS.md
```

用途：

- 固定福星AI工廠的工作流。
- 指定新 AI 優先閱讀 `PROJECT_STATUS.md`、`福星FB風格模板.md`、`福星主題庫.md`。
- 規定所有成果輸出到 `05_成果輸出/YYYY-MM-DD_主題/`。
- 規定發布前必須人工確認。

## 給下一位 AI 的接手指令

請先讀：

1. `01_專案規劃/PROJECT_STATUS.md`
2. `04_提示詞/福星FB風格模板.md`
3. `04_提示詞/福星主題庫.md`
4. `05_成果輸出/2026-06-16_八字不是宿命/README.md`
5. `05_成果輸出/2026-06-16_八字不是宿命/06_檢查清單.md`

接手時不要重頭規劃。請直接延續目前 MVP：

```text
一句主題
-> FB 貼文
-> Threads 貼文
-> 海報 Prompt
-> 圖卡 Prompt
-> 15 秒短影音 Prompt
-> 檢查清單
-> README
```

除非使用者明確要求，否則不要自動發布、不要刪除既有資料、不要覆蓋舊成果。若同主題要重做，請建立 `_v2` 資料夾。
