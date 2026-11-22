<div align="center">

<img src="extension/icons/128.png" width="88" alt="GitHub Bilingual 图标">

# GitHub Bilingual

**Issue 和 PR 写一次，中英两版都在里面；谁来读，就先看到谁的语言。**

[![Chrome 应用商店](https://img.shields.io/badge/Chrome%20应用商店-安装-4285F4?logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/github-bilingual/agiebjlbdphklogpdblkpkhcocmdholf) [![油猴脚本](https://img.shields.io/badge/油猴-脚本-00485B)](https://raw.githubusercontent.com/xiaoyaner0201/github-bilingual/main/userscript/github-bilingual.user.js) [![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-8A2BE2)](skills/github-bilingual/SKILL.md) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[English](README.md) · 简体中文

</div>

---

<img src="docs/images/before-after-zh.png" alt="同一条 Issue，中文读者看到的样子。左边没装插件：英文正文，中文折叠在最底下。右边装了 GitHub Bilingual：直接显示中文版，顶部可以一键切回英文原文。">

<sub>示例 Issue 和仓库都是虚构的。右图是插件的真实代码在左图页面上跑出来的效果。</sub>

给开源项目提 Issue、PR 时常碰到这种两难：维护者看英文，社区里很多人看中文。两种都写，GitHub 又不会按读者切换，总有人得先翻过一整段自己用不上的内容。

GitHub Bilingual 从两头解决：

- 🧩 **读的人**装一个[浏览器插件](#-读的人装插件)或油猴脚本。打开双语帖子，自动显示和浏览器语言一致的那一版，一键能看原文
- 🤖 **写的人**给自己的编程 Agent 装上 [Skill](#-写的人装-skill)（Claude Code、Codex、Cursor、Gemini CLI、Hermes 等）。Agent 会按约定格式写好两版，发布前用自带脚本检查一遍

> [!NOTE]
> 没装插件的人看到的也是一篇正常帖子：主文在前，完整译文折叠在下面。没人装插件，帖子也不会坏。

## 🧩 读的人：装插件

| 浏览器 | 安装方式 |
|---|---|
| Chrome、Edge、Brave、Arc | **[从 Chrome 应用商店安装](https://chromewebstore.google.com/detail/github-bilingual/agiebjlbdphklogpdblkpkhcocmdholf)** |
| 装了油猴（Tampermonkey / Violentmonkey）的任何浏览器 | 点开 [`github-bilingual.user.js`](https://raw.githubusercontent.com/xiaoyaner0201/github-bilingual/main/userscript/github-bilingual.user.js)，油猴会弹出安装页 |
| 想固定版本、不走商店 | 在[最新 Release](https://github.com/xiaoyaner0201/github-bilingual/releases/latest) 下载 `github-bilingual-extension.zip` 并解压，打开 `chrome://extensions`，开「开发者模式」，点「加载已解压的扩展程序」 |

默认跟随浏览器语言。想固定某种语言，点工具栏里的插件图标；油猴脚本在油猴菜单里切（跟随浏览器 / 总是中文 / 总是英文）。

**隐私：**只在 `github.com` 上运行，只申请 `storage` 一个权限（用来记住你选的语言），不往任何地方发数据。完整说明见 [PRIVACY.md](PRIVACY.md)。

## 🤖 写的人：装 Skill

用跨 Agent 的安装器（[skills.sh](https://skills.sh)）：

```bash
npx skills add xiaoyaner0201/github-bilingual                          # 装到当前项目
npx skills add xiaoyaner0201/github-bilingual -g                       # 装到全局
npx skills add xiaoyaner0201/github-bilingual -a codex -a claude-code  # 指定 Agent
```

装好后跟 Agent 说一句「帮我提个 PR，中英双语」就行。

也可以用各家自己的命令：

| Agent | 安装方式 | `SKILL.md` 装到哪 |
|---|---|---|
| Claude Code | `/plugin marketplace add xiaoyaner0201/github-bilingual`<br>`/plugin install github-bilingual@github-bilingual` | Claude Code 的插件缓存 |
| OpenAI Codex | `npx skills add … -a codex` | `.agents/skills/` |
| Cursor | `npx skills add … -a cursor` | `.agents/skills/` |
| Gemini CLI | `gemini skills install https://github.com/xiaoyaner0201/github-bilingual.git --path skills/github-bilingual` | `~/.gemini/skills/` |
| OpenCode | `npx skills add … -a opencode` | `.agents/skills/` |
| GitHub Copilot CLI | `npx skills add … -a github-copilot` | `.agents/skills/` |
| Windsurf | `npx skills add … -a windsurf` | `.windsurf/skills/`（链接到 `.agents/skills/`） |
| Hermes Agent | `npx skills add … -a hermes-agent` | `.hermes/skills/` |
| DeepSeek Harness（dsh） | 拷贝 `skills/github-bilingual/` 目录 | `.agents/skills/` 或 `.dsh/skills/` |
| Google Antigravity | 拷贝 `skills/github-bilingual/` 目录 | `.agents/skills/` |

<details>
<summary>哪些实测过，以及 Hermes 的说明</summary>

表里带命令的每一行，都在 2026 年 11 月用本仓库 `main` 在干净目录里实际跑过（skills CLI 1.9、Claude Code 插件安装、Gemini CLI 0.26、Hermes），`SKILL.md` 都落在表里写的位置。dsh 和 Antigravity 两行按这两家文档里的 skill 目录写，没有在这里实跑。

`hermes skills install xiaoyaner0201/github-bilingual/skills/github-bilingual` 也能装，但 Hermes 对社区 skill 的安全扫描很严，会把检查脚本里的一个正则表达式当成 shell 命令拦下来。看过[脚本](skills/github-bilingual/scripts/bilingual_body.py)后加 `--force` 重跑，或者直接用表里的 `npx skills` 那条。

</details>

## 📐 格式约定

```markdown
## Summary
英文主文，完整，带英文配图。

Closes #42

<details>
<summary>中文说明</summary>

## 概述
完整的中文正文和中文配图。

</details>
```

只有一条硬规定：**折叠段的标题**。折叠的是中文就写 `中文说明`，折叠的是英文就写 `English`（中文优先的项目用这种），一个字都不能多。这个折叠段要放在正文最外层的最后，所以帖子里别的折叠段，比如「Logs」「截图」，都不会触发切换。

为什么不用隐藏标记？GitHub 渲染时会删掉 HTML 注释和自定义属性，标记只能是看得见的文字，正好人也读得懂。

两版各配各的图，说明图也跟着换语言：

<img src="docs/images/compare-infographic.png" alt="同一张说明图的英文版和中文版">

## 🛠️ 检查脚本

Skill 里带一个零依赖的脚本（Python 3.8 以上），Agent 发布前先跑一遍：

```bash
python3 skills/github-bilingual/scripts/bilingual_body.py check body.md
python3 skills/github-bilingual/scripts/bilingual_body.py normalize old.md -o new.md
python3 skills/github-bilingual/scripts/bilingual_body.py swap body.md -o body.md
```

- `check`：确认只有一个标记折叠段、在最外层、排在最后，空行也符合 GitHub 的渲染要求；`Closes #42` 这类关闭关键词只能写在主文里
- `normalize`：把老写法（`English summary`、`中文版` 等）改成标准标题，单独折叠的译文配图合并进标记折叠段
- `swap`：把折叠的语言换成主文，比如项目要求英文在前时用

## 🔍 工作原理

```mermaid
flowchart LR
  A[GitHub 渲染正文] --> B{最外层最后一个折叠段<br/>标题是 中文说明 或 English？}
  B -- 否 --> Z[不动]
  B -- 是 --> C{折叠段的语言<br/>= 读者语言？}
  C -- 否 --> Z
  C -- 是 --> D[隐藏主文<br/>展开折叠段<br/>顶部加切回按钮]
```

- 你写帖子时的编辑框和预览不会被改动
- 每条评论单独判断；GitHub 页内跳转、评论陆续加载时也会跟着切换
- 简体、繁体中文浏览器（`zh-CN`、`zh-TW`、`zh-HK`）都按中文处理
- 切换逻辑本身不发网络请求。油猴可能会检查脚本的更新地址，Chrome 可能在你的设备间同步语言设置

## 🧪 开发

```bash
npm install
npm test              # DOM 测试（jsdom）+ 检查脚本测试
npm run build         # 从 src/core.js 生成 extension/core.js 和油猴脚本
npm run package       # 打包 dist/github-bilingual-extension.zip
CHROMIUM_PATH=/path/to/chromium npm run test:e2e   # 在真实 PR 页面上加载扩展做端到端测试
```

切换逻辑只有 `src/core.js` 一份，插件和油猴脚本都从它生成。顶部截图里那条 Issue 的原文是 [`docs/demo/issue-128.md`](docs/demo/issue-128.md)。

## 🗺️ 后续计划

- 上架 Firefox 附加组件
- 支持更多语言（标记表里每种语言只要加一行）

## 许可证

[MIT](LICENSE)
