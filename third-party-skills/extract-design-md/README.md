# extract-design-md

上游：[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) 的 `plugins/stitch-design/skills/extract-design-md`，Apache-2.0，快照日期 2026-12-26。文件原样保留，未改内容。

从现有前端源码（只读文件，不需要构建）或一个网址（本地 puppeteer 渲染，页面不发往第三方）提取一份 DESIGN.md。

## 在本库里用时的两处改动（上游原文是给 Stitch 写的）

1. 输出模板末尾的「Stitch Generation Notes」改成「给本库技能的说明」：写明哪些 token 已确认、哪些是推断、和现有代码不一致的地方。产物交给 `advanced-frontend-design` 使用，不发给 Stitch。
2. 网址模式依赖 `puppeteer`。本机没有时跳过网址模式，只走源码模式，并在产物里注明「未做实机渲染核对」。不要为了它往用户项目里装依赖。
