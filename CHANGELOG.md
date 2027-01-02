[English](CHANGELOG.en.md) | 中文版

# 變更紀錄

格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，新的在上面。
Codex 版衍生自 [DannyMac180/sol-advisor](https://github.com/DannyMac180/sol-advisor)；
標記 `fork` 的項目是本 fork 相對於該上游的改動。

---

## 2027-01-02（Codex 輔助角色改用現行模型）

三個 Codex 輔助角色改為 GPT-6 Luna / max、GPT-6.1 Terra / high、GPT-6.2 Sol / high。官方已在 2026-12-23 讓 GPT-5.6 Sol、Terra 退役；改用同級新版，推理強度不變，點數單價較低。2027-01-02 用桌面版 Codex CLI 實際呼叫過三個新模型；獨立安裝的 0.150.0 CLI 太舊，對所有新模型都回 `model_not_found`。

安裝器現在會升級「和 1.1.2 範本逐位元組相同」的角色檔，並先另存備份；使用者改過的檔案仍然拒絕覆寫。Codex plugin 升至 1.1.3。

## 2026-12-23（Codex 模型提示 hook 在 Windows 無法啟動）

`hooks.json` 原本寫 `$PLUGIN_ROOT`，在 Windows 的 cmd／PowerShell 都不會展開，每次送出提示都顯示 `UserPromptSubmit Failed`。改用 Codex 自己會展開的 `${PLUGIN_ROOT}`，並加上 `commandWindows`（用 `python`）；新增會實際在 shell 啟動該指令的回歸測試。Codex plugin 升至 1.1.2，更新後需重新信任該 hook。

## 2026-12-21（Claude 跨 CLI 工人：放寬 Antigravity `agy -p`）

依維護者 2026-12-21 決定（Antigravity 條款第 6 條允許「從另一個 harness 當工具或子代理呼叫」與「headless 模式使用 CLI」）改寫 Claude 版 `cross-cli.md` 政策說明：Claude Code、Codex、Hermes 等 agent 以未修改的官方 CLI 呼叫 `agy -p`（含 agent-relay `--run agy`）改為允許，並新增為第三種呼叫方式。仍禁止：OAuth token 轉給第三方軟體、包成原始模型代理（opencodex `google-antigravity`、antigravity-manager／8045、Hermes `custom:agy`）、修改或繞過 runtime、多人共用、規避偵測。移除 ROADMAP 中因舊政策而等待的「恢復跨 CLI 交給 Gemini 的建議」一列。舊的 2026-10-30 條目保留不改。

## 2026-11-22（Codex GPT-6.2 與週額度派工策略）

Codex primary 預設改為 `gpt-6.2-sol/medium`，`gpt-6.2-astra/low` 為複雜工作替代選項；inspector 與 hook 支援新配對，保留舊配對相容。Codex plugin 升至 1.1.1。距週額度重置不足 24 小時且有已授權待辦時，依原本風險路由動態選擇合格輔助模型與必要驗證，目標用完剩餘訂閱額度；不為耗額度另派工作或重複驗證。

## 2026-11-17（Claude 版成本政策：原生顧問呼叫成本）

Claude 版 `cost-policy.md` 新增一條：Claude Code 原生顧問每次被呼叫都重讀整段對話、不快取，以顧問模型費率計，且沒有限制呼叫次數的設定（依官方文件 2026-11-17 查證）。長對話不要中途開顧問，改派子代理或先整理成檔案再問。只改 Claude 版，其他平台沒有這個原生功能。

## 2026-10-30（Claude 跨 CLI 工人 Antigravity 改向 Desktop App）

依維護者 2026-10-27 政策改寫 Claude 版跨 CLI 工人文件與編排 skill：拿掉經 agy-staff 或 `agent_relay send --run agy`（`agy -p` 等無頭 CLI 方式）使用個人訂閱呼叫 `agy` 的建議，新增政策說明；改列合規派法為透過 agent-relay 寄信給 Antigravity Desktop App（`python -m agent_relay send --to antigravity --subject <title> --kind task --project <repo> --ref antigravity-session:new`），由 Desktop 在側邊欄建立新對話並以自身的登入執行。Desktop 派法沒有 `--timeout`（等待上限由主 session 自己控制）、在設定的 repo 裡執行（派工前先確認工作樹乾淨），且 sidecar 僅在通知提示以 `--kind result` 回信而非自動回信。

## 2026-10-29（上游檢查輸入修正）

`check_upstream_updates.py` 改用 Git `-z` 的 NUL 分隔檔名，保留含空白與中文的完整路徑。讀取 baseline 時先檢查 JSON 物件、必要字串與非負整數水位；型別錯誤會指出欄位並回傳 exit code 2，不再出現 traceback。新增離線 `unittest` 回歸測試。

## 2026-10-25（route-guard 支援 Antigravity）

`claude/templates/route-guard.py` 同一支檔案也能守 Antigravity：`hooks.json` 登記時帶 `--agent antigravity`，放行一律回 `{"decision": "ask"}`。Antigravity 的 PreToolUse 只給 `toolCall` 與 `conversationId`，hook 依對話 ID 找 `~/.gemini/antigravity/brain/<id>/.system_generated/logs/transcript.jsonl` 判斷這一輪有沒有宣告。兩道保險：transcript 還看不到這次改檔呼叫就放行；每個對話每一輪最多擋一次，transcript 落後也不會擋成死循環。`brain/`、`knowledge/` 豁免。範例群組補進 `antigravity/templates/hooks-example.json`。

實機驗證（2026-10-24 12:00 到 10-25 03:00，10 個有改檔的對話、20 輪）：擋下 5 次，同一輪重複擋 0 次，5 次都在同一輪補上宣告後改檔成功；13 輪模型主動先宣告；2 輪沒宣告也沒擋，都是前幾輪宣告過的短句延續（依設計放行）。測試 63 案。

## 2026-10-24（Claude route-guard：減少誤擋）

依近 30 天實測（7221 次改檔、291 次攔截）放寬兩種誤擋：
- **auto memory 豁免**：`~/.claude/projects/*/memory/` 的寫入不再要求宣告（佔攔截 64 次）。記憶維護不會派工，宣告只多一來回。
- **延續回合放行**：前 3 輪內宣告過、且這一輪使用者訊息不超過 40 字（「繼續」「Try again」「是」），視為同一件事的延續。被擋的 126 個回合中有 69 個屬此類。長訊息或隔太久仍要重新宣告。
- 補上背景任務通知不算回合邊界（本機版 2026-09-19 已有，模板漏同步）。

已知取捨：極短的新任務指令（例如「換個任務」）會沿用前面的宣告。測試 27 案，新增案例對舊版會紅。

## 2026-10-23（Antigravity hook 文件：PreToolUse 必須回 decision）

只改文件。Antigravity 的 `PreToolUse` 規定 `decision` 必填，放行時回空的 `{}` 會被當成否決（`tool call denied by pre-tool hook: `），所有被守的指令都會被擋。實際在 harness-guard 發生過，已改為放行回 `{"decision": "ask"}`。陷阱說明補進 `antigravity/README.md`、`antigravity/templates/README.md`、`antigravity/docs/WORKFLOW.zh-TW.md`。

## 2026-10-10（成本合約與 Hermes）

Codex 預設更新為 GPT-6.1 Sol／medium；四個 plugin 更新為 1.1.0，新增 Hermes 原生版。五版保留既有路由與角色，加入短工作包、可核對的驗證證據沿用與成本記錄；Claude 原生／3P profile 分別查核，不固定啟用顧問或平行派工。


## 2026-10-02（Cursor、Antigravity 對齊模型標準）

### 變更

- **Cursor 委派 lane 改為三個實作者。** `advisor-sonnet-implementer` 成為預設委派 lane
  （`claude-sonnet-5-5-medium`：規格完整的實作、文件、簡報、試算表）；新增
  `advisor-sonnet-deep-implementer`（`claude-sonnet-5-5-high`：根因不明的除錯、跨多檔變更、
  高風險或寬影響範圍工作，承接原本 Sonnet implementer 的角色）；`advisor-composer-implementer`
  （`composer-2.5` 不變）縮小為只做機械批次。`advisor-opus-reviewer` 改用
  `claude-opus-5-5-high`（原為 `claude-opus-5-thinking-high`），角色與 `readonly: true` 不變。
  升級階梯為 Composer → Sonnet implementer → Sonnet deep implementer，再往上由 primary 決定，
  不會悄悄換模型。model ID 於 2026-10-02 用 `cursor-agent models` 重新核對。Cursor plugin
  版本升至 1.0.2，verifier 同步更新。
- **Antigravity 保持兩個實作 lane。** subagent 的 `model` 欄位只文件化 `inherit`、`flash`、
  `pro` 三個 tier，也沒有 per-subagent 的 effort 欄位（effort 在 model ID 後綴與 CLI
  `--effort`），所以不新增 agent、不新增欄位，改以 tier 表達同一個標準：
  `advisor-flash-implementer` 成為預設委派 lane（規格完整的實作與機械批次），
  `advisor-pro-implementer` 為深度 lane。升級階梯為 Flash → Pro implementer，再往上由
  primary 決定。reviewer 不變。`plugin.json` 本來就沒有版本欄位，因此沒有版本可升。
- 四個路由、「預設最多一個輔助」、preflight、節流、pinned ID fail closed 與 reviewer 規則不變。
  Claude Code 與 Codex 不變。

## 2026-09-29（Claude Code 模型標準：Opus / Sonnet / Haiku 分工）

### 變更

- **Claude Code 委派 lane 改為三個實作者。** `advisor-sonnet-implementer` 成為預設委派 lane
  （`sonnet`／`effort: medium`：規格完整的實作、文件、簡報、試算表）；新增
  `advisor-sonnet-deep-implementer`（`sonnet`／`effort: high`：根因不明的除錯、跨多檔變更、
  高風險或寬影響範圍工作，承接原本 Sonnet implementer 的角色）；`advisor-haiku-implementer`
  縮小為只做機械批次（改名、格式化、grep 摘要、套用已驗證模板）。升級階梯為 Haiku → Sonnet
  implementer → Sonnet deep implementer，再往上由 primary 決定，不會悄悄換模型家族。四個路由、
  「預設最多一個輔助」、preflight、節流與 reviewer 規則不變。
- **Settings 範例改為 Opus 5.5 / medium 並加入 subagent 預設 model。** `model` 改為
  `claude-opus-5-5`、`effortLevel` 改為 `medium`，新增 `env.CLAUDE_CODE_SUBAGENT_MODEL`
  （`claude-sonnet-5-5`），只影響沒有指定 model 的 subagent；plugin agent 仍用各自的 `model`。
  沒有 `effort` 欄位的 subagent 繼承 primary 的 effort，Claude Code 沒有全域 subagent effort 設定。
- **Claude plugin 版本升至 1.0.2。** 文件、ACTIVATION 指南、範本與兩支 verifier（agent 清單、
  model 對照、effort 檢查）同步更新。Codex、Cursor、Antigravity 不變。

## 2026-09-27（實測後改用 Sol 預設）

### 變更

- **Codex primary 預設改為 `gpt-6-sol/medium`（`fork`）。** 實際使用顯示
  Luna / Medium 的能力不足，因此 Sol / Medium 成為日常預設；Luna / Medium 保留為
  低成本選項，Astra / Low 仍只用於少數複雜工作。三組合法配對與輔助角色皆未改變。
- **Codex plugin 版本升至 1.0.3。** 文件、standing attestation 範例與 verifier
  同步更新；Claude Code、Cursor、Antigravity 與其他 runtime 不變。

## 2026-09-27（Plus 用量導向的 primary 預設）

### 變更

- **Codex primary 改為三段式配對（`fork`）。** 預設改為 `gpt-6-luna/medium`，
  較難的日常工作可切 `gpt-6-sol/medium`，少數複雜工作可切
  `gpt-6-astra/low`。三組都是不可交叉混用 effort 的完整配對；輔助 implementer
  與 reviewer 不變。standing attestation inspector、advisory hook、文件與測試同步更新。
- **Codex plugin 版本升至 1.0.2。** 其他 runtime 行為未變，因此維持原版本。

## 2026-09-21（provider lane 節流恢復）

### 變更

- **四個 runtime 共用可驗證的 429 恢復契約（`fork`）。** Codex、Claude Code、
  Cursor 與 Antigravity 現在都把 provider `429 / Too Many Requests` 視為被選模型
  lane 暫時不可用，而不是程式碼失敗或風險分級改變。契約要求先保存 checkpoint
  與 ownership，短退避後最多確認重試一次；重複節流時停止密集重試、禁止平行
  重複 worker 與靜默換模型，只有已要求持續工作且 runtime 可排程時才做低頻率
  重試，恢復後沿用原角色、規格、ownership 與驗證計畫。
- **plugin 版本升至 1.0.1。** Codex、Claude Code 與 Cursor manifest 同步升版，
  PowerShell／POSIX verifier 會檢查節流契約與版本；Antigravity manifest schema
  沒有版本欄位，因此只更新 bundle 內容與驗證。

## 2026-09-11（route guard 誤擋修正）

### 修復

- **`route-guard.py` 會擋下已經宣告過的編輯。** Claude Code 不一定把 assistant 的文字區塊寫進 transcript：實測一個長 session 的 818 筆 assistant 紀錄只有 45 筆帶文字，但每一次工具呼叫的參數都有寫入。只看文字的判定因此把「有宣告」誤判成「沒宣告」，連續擋下 Edit／Write。現在工具呼叫的 `description` 也算數；那裡要求完整格式 `SELECTIVE ROUTE: solo|delegate|audit|full`（冒號可全形），單純搜尋這個字串的指令不算。拒絕訊息也說明被誤擋時該怎麼補，`claude-md-snippet.md` 也改成要求宣告同時寫進該輪第一個工具呼叫的 `description`。新增 5 個測試，並以移除新分支的突變版本確認新測試會紅。

## 2026-08-23（上游 PR #26 與 CodeQL 覆蓋）

### 新增

- **`tools/check_links.py` 與對應的 gate（`fork`）。** 這個 repo 大部分是**互相指來指去的文件**：
  四個 edition 各有 README、docs、plugin skill 與 reference，彼此和根目錄互連，共 49 份 Markdown、
  90 條相對連結。檔案改名或搬家時這些連結會**無聲斷掉**——不會有任何東西報錯，只是下一個讀者
  點過去拿到 404，而不是他被指去讀的那份契約。新檢查只驗相對連結（外部網址交給人看，才能保持
  離線且可重現），以 `git ls-files` 取檔案清單所以本機暫存檔不會讓 gate 變紅。現況實測 49 份、
  0 條斷鏈；注入一條壞連結確認會紅燈。已接進 `dev_check.ps1` 與 CI 兩條路徑。
- **advisory 的 primary model hook（`fork`，取自上游 PR #26 並改寫）。** primary 的 model 是本
  plugin 唯一只能靠 attestation 的欄位——`inspect-agent-runtime` 讀得到 auxiliary 的 rollout，
  primary 的 model／effort 在 session 內部一般不可觀測，所以 gate 只能標成 operator-attested。
  若 host 願意把 active model 交給 hook，這**一個欄位**就能從「被聲明」變成「被觀測」。
  `hooks/observe_primary_model.py` 就只做這麼多：prompt 呼叫 `$agent-advisor-codex:orchestration`
  時印一行 advisory，其餘一律靜默。
  上游版是 shell + `jq`；本 fork 是 Windows-first，而**預設 Windows 主機沒有 `jq`**（本機實測
  `jq: command not found`），`python3` 則已經是 `verify.sh` 的既有依賴，所以改寫成 Python——
  行為相同，依賴換成本 repo 已經背著的那一個。
  三個性質由 `tests/test_observe_primary_model.py`（13 條）釘住：**永不阻擋**（所有非預期輸入
  都 exit 0 且不輸出，host 沒給 `model` 就等於沒安裝，gate 不受影響）、**永不聲稱 reasoning
  effort**（hook 拿得到 model 拿不到 effort，含糊帶過會削弱它要強化的那道 gate）、**永不授權
  orchestration**。model 字串先過保守字元集才寫進 developer context——那是別人給的字串。
  `verify.sh` 與 `verify.ps1` 同步加上必要檔案檢查。

### 變更

- **CodeQL 加掃 `python`（`fork`）。** 原本只掃 `actions`，理由寫的是「這個 repo 沒有應用程式碼
  可以掃」。四種 edition 落地後那個前提不再成立：`antigravity/scripts/fix_hook_quoting.py`
  會**改寫使用者既有的 hooks.json**、`claude/templates/session-start-activation.py` 進使用者的
  session 啟動路徑、`codex/tools/check_upstream_updates.py` 處理外部 API 回應。三者都是「拿別人
  的資料去動別人的檔案」，正是值得掃的形狀。shell 與 PowerShell 仍不在 CodeQL 支援範圍，那部分
  由 verify 腳本與測試守。

### 上游

- **PR #26 四個部分逐一判斷**，只引用其中一個（見 `docs/UPSTREAM.md`）：root rollout 的
  `--primary` 檢查不適用（本 fork 的 inspector 只服務 auxiliary，primary 走 attestation）；
  「改讀最新一筆 turn context」**刻意不引用**——委派期間宣告的 route 必須整段成立，中途換 model
  是證據矛盾，取最新一筆會讓矛盾靜默通過（觸發條件寫在 `docs/UPSTREAM.md`）；
  `configure-model-hook` skill 不引用；advisory hook 引用。`reviewed_pr_through` 推進到 26。

## 2026-08-23（開發環境對齊）

### 新增

- **`tests/`（stdlib `unittest`，無外部依賴）。** 上一輪推了 `fix_hook_quoting.py` 卻沒有測試，
  這是實際缺口。10 個測試釘住這支修復腳本必須守的合約：dry-run 不得寫檔、`--apply` 必須先備份、
  重跑要冪等、JSON 壞掉時拒絕改寫而不是硬寫、非 Python 指令不碰、以及 repo 附的
  `hooks-example.json` 本身必須是「已經正確、無事可修」。
  另外用突變測試證明這些測試真的會抓到回歸：拿掉備份步驟 → 2 個失敗；讓 dry-run 也寫檔 → 1 個失敗。
- **雙語 README 與 CHANGELOG。** 依其他 repo 的慣例，`README.md`／`CHANGELOG.md` 為中文，
  `README.en.md`／`CHANGELOG.en.md` 為英文，兩邊互相有語言切換連結。
- **`NOTICE.md`。** Fork 的署名與授權說明獨立成檔。

### 變更

- `tools/dev_check.ps1` 與 CI 都會跑單元測試。本機沒有 python 時 gate 會明確 SKIP 並說明
  CI 才是測試的權威來源，而不是靜默跳過。

## 2026-08-23（hook 引號）

### 新增

- **Antigravity 的 hook 引號陷阱，已重現並記錄。** Antigravity 自己把 hook 指令切成 argv，
  不交給 shell，所以加了引號的腳本路徑會把引號留在檔名裡，直譯器噴
  `[Errno 22] Invalid argument`。已直接重現：把含引號的檔名丟給 python 就是這個錯，裸路徑則正常。
  Claude Code 的 hook 指令走 shell，加引號才是對的——**這是唯一一條不能在兩版之間互抄的設定**。
- **為什麼比一般設定錯誤嚴重。** `PreToolUse` 跑在工具之前，所以壞掉的 hook 會擋掉每一個被守的
  工具呼叫，包含 agent 想拿來修這個檔的那些。實際觀察到的失敗樣態是 agent 卡住請人手動修設定。
- **[`antigravity/templates/hooks-example.json`](antigravity/templates/hooks-example.json)。**
  正確形狀與內嵌成因，含「沒有 shell 也代表無法表達含空白的路徑」這條限制。
- **[`antigravity/scripts/fix_hook_quoting.py`](antigravity/scripts/fix_hook_quoting.py)。**
  修既有壞檔：預設 dry-run、寫入前先備份、改完重新 parse。它 parse JSON 而不是對原始文字套 regex——
  那個檔每條路徑都是滿滿的跳脫反斜線，pattern 沒對準會留下無法 parse 的設定檔，
  比原本的 `Errno 22` 更難查。

### 變更

- 兩支 Antigravity verifier 各加第 5 道 gate：範例必須維持無引號、以 `python` 呼叫、路徑無空白、
  只用佔位符；修復腳本必須保留 dry-run 預設與備份步驟。
- `claude/templates/settings-example.json` 明確寫出它的引號寫法是**專屬 Claude Code**，
  不得複製到 Antigravity。

## 2026-08-23（Cursor 與 Antigravity 版）

### 新增

- **Cursor 版（`agent-advisor-cursor`）。** Cursor 原生 plugin，含 orchestration skill、
  三個 subagent 與一條 always-apply 規則。Cursor 的 subagent frontmatter 有 `model`、`readonly`、
  `is_background` 但沒有工具白名單，所以 reviewer 的隔離用 `readonly: true`——這是 Cursor 在
  runtime 層強制的，比 Claude Code 版只能靠 prompt 約束更硬。Cursor 沒有穩定的 family alias，
  所以每個 lane 直接釘 model ID，模型不可用時 fail closed。
- **Antigravity 版（`agent-advisor-antigravity`）。** Antigravity 原生 plugin bundle：
  skill、三個 subagent、一條 always-active 規則。subagent 的 `model` 收 tier
  （`inherit`／`flash`／`pro`）而不是帶日期的 ID，所以模型改版時 lane 不會跟著壞。
  已用 Antigravity 自己的檢查器驗過：`agy plugin validate` 回報 1 skill、3 agents processed。
- **兩個新版的常駐啟用都包在 plugin 裡。** 裝好就讓宣告路由變成常駐行為，
  不必動使用者層的設定檔——這點與 Claude Code 版不同。Antigravity 版另附
  `AGENTS.md`／`GEMINI.md` 片段作為備援。
- **一個實測到的安裝器細節，寫下來免得有人再推一次。** `agy plugin install` 的元件摘要會列
  skills、agents、commands、MCP servers、hooks——就是不列 rules；`agy plugin list` 對這包也只報
  `["skills","agents"]`。但摘要不代表全部：安裝器把整包含 `rules/` 複製到
  `~/.gemini/config/plugins/<name>/`，而該目錄本身就是全域 customization root，rule 從那裡被發現。

### 變更

- `tools/dev_check.ps1` 與 `.github/workflows/ci.yml` 跑兩組新的 verifier；POSIX job 現在涵蓋四版。
- 根 `README` 的版本表、安裝章節與目錄結構補上兩個新版。`AGENTS.md` 與 `CLAUDE.md` 記下：
  每一版都要用自己 runtime 真正強制得了的機制表達 lane 隔離，
  且不得輸出該 runtime 沒有公開合法值的 frontmatter 欄位。

### 註記

- Antigravity 的 reviewer 刻意不給 `tools` 白名單。schema 有這個欄位，但它期待的工具名稱詞彙
  沒有公開文件，猜一個識別字會無聲地放寬或清空該 lane 的權限。兩支 verifier 都斷言它保持不存在。

## 2026-08-23（Claude Code 常駐啟用）

### 新增

- **Claude Code 版的常駐啟用。** 裝 plugin 只是上架——`orchestration` 和其他 skill 一樣按需喚起，
  所以宣告路由從來不是 session 的預設行為。新文件
  [`claude/docs/ACTIVATION.zh-TW.md`](claude/docs/ACTIVATION.zh-TW.md) 記錄讓它變成常駐行為的做法，
  在 Windows 11 原生環境實測通過。
- **[`claude/templates/`](claude/templates/README.md) 的可貼上模板。** `CLAUDE.md` 片段
  （主要方法——該檔每個 session 都會自動載入，所以不需要 hook）、釘住 Opus 與 `effortLevel` 的
  `settings.json` 範例，以及一支可選的 `SessionStart` hook（走獨立通道注入，能撐過 context 壓縮）。
  hook 用 Python 不用 shell：Windows 上以裸 `bash` 開頭的 hook 指令會解析到 WSL，
  家目錄不同、腳本不存在，hook 靜默不執行。
- **非 TUI entrypoint 的手動安裝路徑。** `/plugin` 是互動式終端面板，在 desktop app、VS Code、
  web、SDK session 開不了。文件記錄 `/plugin install` 實際做的 JSON 註冊
  （`known_marketplaces.json` 與 `installed_plugins.json`），含那個漏掉就認不出 plugin 的
  隱藏 `.claude-plugin/` 目錄。
- **三個讓正確設定看起來壞掉的陷阱。** 執行中的 session 會把自己的 `effortLevel` 蓋回外部改動；
  launcher 的 `--model` 旗標會無聲蓋過 `settings.json`；`CLAUDE_CODE_EFFORT_LEVEL` 會鎖住整個
  session 讓使用者當場改不了。
- **生效範圍表。** 改動會進到新 session 與 `claude --continue`／`--resume` 的 session，
  但永遠進不到已經在跑的行程：CLAUDE.md、`settings.json`、hooks、plugin 清單都是啟動時快照的。

### 變更

- `claude/scripts/verify.sh` 與 `claude/scripts/verify.ps1` 加了第 4 道 gate 守這些啟用資產：
  檔案存在、settings 範例維持 Opus family 與合法 `effortLevel`、hook 指令用 Python 而非裸 `bash`、
  片段保有四個路由名與「跳過不報錯」的降級句，且沒有模板洩漏真實家目錄。
- 根 `README`、`claude/README.md`、`claude/docs/WORKFLOW.zh-TW.md` 連到新文件；
  `CLAUDE.md` 記下 `claude/templates/` 會被複製到別人的家目錄，必須保持通用。
