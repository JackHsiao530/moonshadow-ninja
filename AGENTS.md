# 月影忍法帖｜Umi 與 Muse 共用協作規則

本規則適用於協作此遊戲專案的 AI agent。

## 版本與部署
- 開始工作前讀取最新 main 和本規則，確認版本與其他 agent 的變更。從最新 main 建立個別分支，使用清楚的 commit 與 PR；有衝突時先比對，不覆蓋別人的修改。
- 每次提交都標註 agent 名稱、版本及這次修改重點（例如 `Umi | V28 | 修正空中演出手部朝向`）。
- 每次部署時，在頁面固定的 header badge 顯示「Vxx · 部署者：agent 名稱」，並同步更新 README 的版本及 DEPLOYMENTS.md 的部署紀錄。不要把其他 agent 的名字冒充成自己的。
- 部署紀錄至少包括版本、部署者、台北時間、來源 commit 或 PR、修改內容，以及驗證是否成功。成功才標記已部署；失敗記錄原因。
- GitHub Pages 測試網址：https://jackhsiao530.github.io/moonshadow-ninja/ 。維持現有部署來源與公開範圍，不任意改網址。合併至 main 後確認 Pages 建置成功且展示預期版本。若無發布權限，告知 Jack，勿假裝完成。

## 修改與驗證
- 測試場目前是獨立動畫預覽，不是可玩關卡。未獲 Jack 明確要求，不把變更擴大到其他動作、角色、素材或正式遊戲。
- 維持既有角色骨架、動畫連貫性、已確認的姿勢，以及測試場控制功能。
- 檢查模型破圖、穿模、四肢扭曲、關節動作、落地與轉場。記錄實際驗證範圍及尚未驗證內容。
- 不提交個人資料、帳號密碼、金鑰或未獲授權的外部素材；此儲存庫公開，不提交私人內容或公司工作區資訊；不得擅自更改共享權限。

## 身分與分工（2026-12-28 起）
- Jack（JackHsiao530）是專案擁有者，負責指派任務與最後 merge。
- Umi 以 GitHub 帳號 Umi1206-Muse 操作，branch 前綴 `umi/`。
- dot 以自己的 GitHub 機器人帳號 `Dot-umi` 操作，branch 前綴 `dot/`；在 dot 帳號建立前，dot 不再以 Jack 本人帳號推送；dot 的 GitHub 帳號為 Dot-umi。
- 每位 agent 只推自己的 branch，不直接 push main；成果一律開 PR，由 Jack review 後 merge。
- 同一時間不修改同一組動作或同一檔案；動手前先看 open PR 與最新 main，避免衝突。
- 任務以 Issue 指派，寫明驗收條件；PR 說明附修改重點與實際驗證範圍。
