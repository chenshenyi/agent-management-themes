# agent-management-themes

Agent Management 的主題：一個主題一個資料型 extension，淺色、深色各一組，只有一份 `theme.toml`，不含程式。

- `plugins/theme-*/theme.toml`：語意色彩（欄位與對比要求見 Agent Management 的 `docs/extensions.md`）。
- `plugins/theme-*/plugin.json`：名稱、說明、版本。改了內容就升版本，已安裝的才會提示更新。
- `.agent-management/marketplace.json`：市集清單，新的主題要加在這裡。

加入 `agent-management-plugins` 市集時，App 會一起加入旁邊的這個 repo。
