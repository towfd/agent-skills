# agent-skills

本倉庫收錄一套新功能開發與錯誤修正流程的 agent skill，並附上一支安裝程式。在專案資料夾中執行一道指令，即可將 skill 安裝至該專案的 `.claude/skills/`。

## 收錄的 skill

| skill | 用途 | 啟動方式 |
|---|---|---|
| `dev-flow` | 開發流程的入口：確認目標、拆分模組，再逐一完成每個模組的簡報、釐清、規格、實作、驗收與回報 | 需要時自動載入，或輸入 `/dev-flow` |
| `bug-flow` | 錯誤修正的入口：釐清問題與影響、實際重現、以執行證據縮小至單一原因，再修正、重新驗證並提交報告 | 需要時自動載入，或輸入 `/bug-flow` |
| `design-flow` | 設計一個畫面或功能：釐清使用場景、尋找參考、確認需求清單、製作可操作的設計稿，直到定稿 | 輸入 `/design-flow` |
| `brainstorm-flow` | 目標或問題尚不明確時，釐清問題、比較做法，收斂為一個方向 | 需要時自動載入，或輸入 `/brainstorm-flow` |
| `codebase` | 將目標拆分為模組，規範職責、介面與依賴方向，並以自動檢查確保落實 | 需要時自動載入，或輸入 `/codebase` |
| `verify` | 制定驗收標準、執行驗證，並提交附有證據的驗收報告 | 需要時自動載入，或輸入 `/verify` |

`dev-flow` 會使用 `brainstorm-flow`、`codebase` 與 `verify`，並以 `design-flow` 產出的 `design.md` 作為畫面的設計依據，`bug-flow` 會使用 `verify`，因此建議全部安裝。其餘四個 skill 皆可單獨使用。

開發過程產生的文件統一存放於專案的 `.scratch/`，不會放在專案根目錄。

## 安裝

請在要使用的專案資料夾中執行：

```bash
npx github:towfd/agent-skills add --all            # 安裝全部（建議）
npx github:towfd/agent-skills list                 # 列出可安裝的 skill
npx github:towfd/agent-skills add                  # 顯示清單供您挑選
npx github:towfd/agent-skills add codebase verify  # 安裝指定的 skill
```

| 選項 | 說明 |
|---|---|
| `--dir <專案資料夾>` | 安裝至指定的專案；未指定時，安裝至目前所在的資料夾 |
| `--global` | 安裝至 `~/.claude/skills/`，所有專案皆可使用 |
| `--force` | 若已有同名的 skill，以新的內容覆蓋；未指定時會略過 |
| `--link` | 以連結取代複製，僅適用於從本機倉庫執行的情況：`node bin/cli.mjs add --all --link --dir <專案>` |

安裝完成後，需開啟新的對話才會載入新的 skill。執行環境需要 Node 18 以上版本，不需另外安裝其他套件。

## 參考來源

部分做法參考以下作品的概念，內容為重新撰寫：

- [pstack](https://github.com/cursor/plugins/tree/main/pstack)（Lauren Tan）
- [mattpocock/skills](https://github.com/mattpocock/skills)（Matt Pocock）
- 《A Philosophy of Software Design》（John Ousterhout）
