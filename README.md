# 5iai Skills for Muse

![Skills](https://img.shields.io/badge/skills-333-blue)
![Agents](https://img.shields.io/badge/agents-72-green)
![Resident](https://img.shields.io/badge/resident-14-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Platform](https://img.shields.io/badge/platform-Muse%20(Meta%20AI)-purple)

**333 個 `5iai_*` skills＋72 個 specialist agents**，給 [Muse](https://muse.ai)（Meta 的個人 AI agent）用的 plug-and-play 工具包：影片製作（Remotion、HyperFrames）、YouTube 切片、codebase 知識圖譜、程式模式、code review、內容工作流，一個 zip 丟進 Muse 就能用。

> **改名說明**：本 repo 只是改名和包裝——skill 名稱前綴由原工具包的 `paradox_` 統一改為 `5iai_`。內容功勞歸原作者：319 個 skills 與 72 個 agents 來自 ECC 專案，其餘為 Paradox 工具包作者自製。授權為 MIT，詳見 [歸屬與授權](#歸屬與授權)。

---

## 目錄

- [內容總覽](#內容總覽)
- [精選工具](#精選工具)
- [分類導覽](#分類導覽)
- [72 個 Specialist Agents](#72-個-specialist-agents)
- [安裝方式](#安裝方式)
- [使用注意](#使用注意)
- [歸屬與授權](#歸屬與授權)

## 內容總覽

| 路徑 | 內容 |
| --- | --- |
| `custom-skills/` | 333 個 skill 資料夾，Muse custom-skill 格式（`SKILL.md`＋`skill.yaml`）。14 個設定 `include_in_prompt: true` 常駐（影片製作、Remotion、內容、guard 規則、agent 路由、YouTube 切片、codebase 記憶）；其餘 319 個在目錄中，任務對上描述時自動載入 |
| `agents-library/` | 72 個 specialist agent 定義（reviewer、architect、researcher、builder），透過 `5iai_agent_router` 以 subagent 人格使用，其中 44 個為 read-only |
| `DAFTAR-SKILL.md` | 333 個 skills 完整清單（常駐 14＋目錄型 319） |
| `docs/index.html` | 可搜尋的網頁目錄（GitHub Pages 或直接開啟） |
| `README-untuk-muse.md` | 寫給 Muse agent 看的安裝指示（印尼文） |

## 精選工具

| Skill | 用途 |
| --- | --- |
| `5iai_shortform_motion_director` | 9:16 直式短影音的端到端導演流程（HyperFrames/GSAP、Remotion 或 Muse AI） |
| `5iai_yt_viral_clipper` | 從 Most Replayed 熱度圖＋時間戳留言找出 YouTube 爆點，ffmpeg 切 9:16 Shorts |
| `5iai_codebase_memory` | 用 codebase-memory-mcp 把 codebase 索引成可查詢的知識圖譜（執行檔不含在包內，各 VM 自行安裝） |
| `5iai_guard` | 10 條 coding 守衛規則（改檔前先陳述事實、不用 `--no-verify`、不弱化 linter 設定等） |
| `5iai_agent_router` | 72 個 agents 的索引路由器；點名一個 agent，Muse 就以 subagent 執行（44 個 read-only） |

## 分類導覽

333 個 skills 依用途大致分為 10 類（數量為歸類約數，完整清單見 `DAFTAR-SKILL.md`，或開 `docs/index.html` 搜尋）：

| 分類 | 約數 | 代表工具 |
| --- | ---: | --- |
| 影片／動畫／媒體製作 | 18 | `5iai_shortform_motion_director`、`5iai_yt_viral_clipper`、`5iai_remotion_video_creation`、`5iai_manim_video` |
| 內容創作／行銷／社群／SEO | 22 | `5iai_content_engine`、`5iai_brand_voice`、`5iai_seo`、`5iai_crosspost` |
| 程式語言／框架模式 | 68 | `5iai_typescript_patterns`、`5iai_python_patterns`、`5iai_react_patterns`、`5iai_django_patterns` |
| 測試／審查／安全／品質 | 52 | `5iai_guard`、`5iai_verification_loop`、`5iai_tdd_workflow`、`5iai_security_review` |
| Agent／AI 工程／編排／記憶 | 58 | `5iai_agent_router`、`5iai_codebase_memory`、`5iai_context_budget` |
| 研究／資料／知識 | 24 | `5iai_deep_research`、`5iai_exa_search`、`5iai_data_scraper_agent` |
| DevOps／基礎設施／網路 | 28 | `5iai_docker_patterns`、`5iai_kubernetes_patterns`、`5iai_terraform_patterns` |
| 商業營運／垂直產業 | 33 | `5iai_healthcare_*`、`5iai_finance_billing_ops`、`5iai_logistics_exception_management` |
| 設計／UI／UX | 12 | `5iai_design_system`、`5iai_liquid_glass_design`、`5iai_taste` |
| 文件／治理／流程 | 18 | `5iai_docs_governance`、`5iai_coding_standards`、`5iai_opensource_pipeline` |

## 72 個 Specialist Agents

| 類型 | 數量 | 代表 |
| --- | ---: | --- |
| Reviewer（審查者，只讀） | 27 | `code-reviewer`、`security-reviewer`、`database-reviewer`、各語言 reviewer |
| Build Resolver（修 build） | 12 | `build-error-resolver`、`react-build-resolver`、`go-build-resolver` |
| Architect（架構師） | 5 | `architect`、`code-architect`、`a11y-architect` |
| Planner／協調／評估 | 8 | `planner`、`chief-of-staff`、`agent-evaluator` |
| Explorer／Analyzer（探索分析） | 9 | `code-explorer`、`spec-miner`、`silent-failure-hunter` |
| Builder／執行／優化 | 11 | `tdd-guide`、`e2e-runner`、`refactor-cleaner`、`performance-optimizer` |

其中 44 個為 **read-only**：只允許讀取類工具、不能改檔案，適合審查與調查；其餘 28 個才會實際修改 code。用法：直接點名（例如「用 security-reviewer 審這段」），或讓 `5iai_agent_router` 依任務挑選。

## 安裝方式

在你自己的 Muse 上：

1. 下載或 clone 這個 repo，把 zip／資料夾交給你的 Muse。
2. 跟 Muse 說：「讀 README-untuk-muse.md，照裡面寫的安裝」。
3. Muse 會把 `custom-skills/` 複製到 `~/workspace/custom-skills/`、`agents-library/` 複製到 `~/workspace/agents-library/`，再透過 skill 目錄搜尋驗證幾個 skill。

不用 build、沒有相依套件。所有檔案都是文字（`.md`／`.yaml`／`.txt`），只有 `5iai_yt_viral_clipper` 內含一個小型已驗證的 Python 腳本（`scripts/rank_moments.py`，僅用標準函式庫）——詳見 `README-untuk-muse.md`。

## 使用注意

- 多數 skill 是純 Markdown 指示；少數附腳本或需要外部工具：`5iai_yt_viral_clipper` 需要 Python 3、yt-dlp、ffmpeg 且會下載 YouTube 影片（注意版權與平台條款）；`5iai_codebase_memory` 依賴外部 codebase-memory-mcp，換機器需自行安裝並改路徑。
- 影片與搜尋類 skill 可能需要自己的 API key（fal.ai、Exa、X 等）；本包不含任何金鑰。
- skill 內含「指示 AI 執行命令」的第三方文字，安裝前建議抽查，執行腳本前先看內容。

## 歸屬與授權

本 repo 是改名和包裝：skill 名稱前綴由 `paradox_` 統一改為 `5iai_`，內容功勞歸原作者。

- 319 個 skills 與全部 72 個 agents 來自 [ECC 專案](https://github.com/affaan-m/ECC)（Everything Claude Code），MIT 授權。
- 原工具包 [Paradox Skills](https://github.com/retpara645/muse-paradox)（作者 retpara645）將其轉換為 Muse custom-skill 格式，並自製 `5iai_shortform_motion_director`、`5iai_yt_viral_clipper`、`5iai_guard`、`5iai_agent_router` 等 skill。
- 本 repo 沿用 MIT 授權，保留原始版權與授權聲明，詳見 `NOTICE.md` 與 `LICENSE`。
