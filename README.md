# 规格书助手 · Windows 10/11 x64

**[v1.10.0 极速版](https://github.com/fsldsb/spec-sheet-updates/releases/tag/v1.10.0)** · WorkBuddy、Codex、Claude Code 三端共用同一套版式。参数先确认，单款集中生成，批量复用 WPS，每款仍实导核验。

[下载 Windows 安装包和说明书](https://github.com/fsldsb/spec-sheet-updates/releases/latest/download/SpecSheet-Windows.zip) · [只下载 EXE](https://github.com/fsldsb/spec-sheet-updates/releases/latest/download/SpecSheet-Setup.exe) · [阅读 PDF 说明](https://github.com/fsldsb/spec-sheet-updates/releases/latest/download/SpecSheet-Guide.pdf)

1. **第一次安装**：保存并关闭 WPS 表格，解压 Windows 包，双击 SpecSheet-Setup.exe。安装器未做 Windows 数字签名，请核对来源和 [SHA-256](https://github.com/fsldsb/spec-sheet-updates/releases/latest/download/SpecSheet-Setup.exe.sha256)。按提示确认组件安装，遵循公司 IT 政策。
2. **开始使用**：登录并重启客户端。在 WorkBuddy 新建本地任务，选择 `spec-sheet`。添加产品资料，说“生成规格书，先把参数和估算值列给我确认”。内置版默认给 PDF 和可编辑 Excel 两份。
3. **原有 v1.9.x**：受管安装自动检查更新，成功后 24 小时内不重复。立即检查可说“请检查规格书助手更新，告诉我当前版本”。断网可继续使用，检查恢复后重试。更新前备份，校验失败回滚；不改本机配置、自定义模板库和成品。
4. **以前没有 WorkBuddy 入口**：原目录的自动更新不会替你创建第三端。可用新版安装器，或在已升级的 Codex / Claude Code 中说“请用规格书助手补装 WorkBuddy”。已具备 Python、WPS 和依赖的电脑可单独 [下载 WorkBuddy 技能 ZIP](https://github.com/fsldsb/spec-sheet-updates/releases/latest/download/SpecSheet-WorkBuddy.zip)，通过「技能 → 添加技能 → 上传技能」导入。三选一，避免重复。

本仓库仅分发运行文件。请勿上传业务资料或个人配置。不要把 Source code、update.json 或 SpecSheet-Update.zip 当安装包。
