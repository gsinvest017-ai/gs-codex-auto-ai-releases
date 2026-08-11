# gs-codex-auto-ai-releases
CodexAutoAI 桌面 App / VS Code extension 發行鏡像（原始碼私有於 gs-codex-auto-ai，僅放 release 與安裝檔/vsix 供自動更新用）

---

## ⚠️ 退場計畫（2026-08-11 標註）

本鏡像 repo 之所以存在，是因為**私有 repo 的 release 沒有 token 就不能給自動更新用**——匿名打
`api.github.com/repos/.../releases/latest` 會 404，終端使用者的更新檢查會壞。所以把安裝檔複製一份
到公開 GitHub。這個做法的代價是：同一批安裝檔存兩份、版本會漂移、而且把公司內部工具的安裝檔
放在公開網際網路上。

內部已建置 **gs-release-hub**（私有自架 release artifact server）：內網單一下載入口，並提供
**GitHub 相容**的 `/repos/{owner}/{repo}/releases/latest`，consumer 只需改 base URL 一行即可改指向內網。
它從設計上就消除了「必須有一個公開鏡像」的理由。

**待 gs-release-hub 穩定運行後，本 repo 將停止更新並封存。**

現階段**一切照舊**：

- 本 repo 仍會持續收到新版本
- 已安裝的 client 不受影響，**不需要任何動作**
- 實際停止更新與封存前會另行公告

若你是從自動更新流程找到這裡，現在什麼都不用改。
