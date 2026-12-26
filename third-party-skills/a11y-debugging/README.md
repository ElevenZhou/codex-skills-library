# a11y-debugging

上游：[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 的 `skills/a11y-debugging`，BSD-3-Clause，快照日期 2026-12-26。`SKILL.md` 和 `references/a11y-snippets.md` 原样保留，未改内容。

用 Chrome DevTools MCP 做无障碍审计：语义结构、ARIA 标签、焦点状态、键盘导航、点击区域、颜色对比度，流程包括 Lighthouse 审计和辅助功能树快照（`take_snapshot`、`lighthouse_audit`、`press_key` 等）。

**依赖**：必须装了 Chrome DevTools MCP 才跑得起来。本机未装时，这个技能无事可做，不要用别的方式硬模拟。

**和本库的分工**：`advanced-frontend-design` 的 `references/states-and-a11y.md` 是规则清单，`scripts/verify_frontend.py` 是静态 HTML 扫描；这个技能是在真实浏览器里审计。两者互补，静态检查发现不了的（焦点顺序、键盘路径、实际对比度）归这里。
