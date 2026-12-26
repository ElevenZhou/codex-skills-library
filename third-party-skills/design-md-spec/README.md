# design-md-spec

上游：[google-labs-code/design.md](https://github.com/google-labs-code/design.md)，Apache-2.0，快照日期 2026-12-26。

DESIGN.md 是一份设计系统的纯文本表示：人读的说明 + 机器读的 YAML token（配色、字体、间距、圆角、动效），能和 `tokens.json`、Figma 变量、Tailwind 主题互转。作用是把视觉决策锁在文件里，跨会话、跨工具不再漂移。

- `spec.md`：格式规范（上游 `docs/spec.md`）。
- `example-atmospheric-glass.md`：一份填好的样例（玻璃质感）。**只作格式参考，不是本库的默认风格**——它和 `advanced-frontend-design` 的反模板取向相反。

本库的用法：项目里有 `DESIGN.md` 时，`advanced-frontend-design` 以它为 token 来源；没有时，用 `extract-design-md` 从现有源码或参考网站生成一份，经人确认后落盘。
