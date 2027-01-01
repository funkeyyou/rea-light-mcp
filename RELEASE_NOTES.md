REA Light MCP v1.5.0

- 更新内置 REA 至 7.2.0；288 个后端工具按需访问，Codex 仍只常驻加载 4 个入口。
- Windows 实测工具定义由 477,790 字符降至 2,784 字符，减少约 99.42%；不是精确 token 数。
- 修复 MCP 握手始终显示 1.0.0 的问题。版本号现在从 package.json 读取，安装时自动校验。
- REA 7.x 可能按默认预算返回摘要。请在需要完整 Evidence 时显式指定 `detail: "complete"`（限支持的工具），或按 `delivery.next` 读取保留结果。适配器不会替换上游摘要、错误或限制。
- 完整 inline Evidence 回传的 smoke test 明确设置较高输入额度；正式安装不提高默认额度。
- 安装器保留已有 skill 与参考文件，备份 Codex 配置，并使用独立版本目录。

需要 Node.js ^22.23.4、^24.22.1 或 >=26.12.1。安装后完全退出并重开 Codex，再开新任务。

验证项目：18 项单元测试、真实 REA JavaScript 分析、目标状态保留、Evidence 复用、分页与引用回传；Windows CI 另测 PowerShell 安装与卸载。
