# @deepwhale-cn/dsh-mcp-audit

给在 agent 里配置了 MCP 服务的开发者和团队用：它扫描仓库里的 MCP 配置文件，报出未锁定版本的远端包、明文 `http://` 端点和指向本地可执行文件的条目，找不到配置时给出低级别提示。既可以作为 DSH 插件装进会话，也可以直接当命令行用。

## 这是什么

- **角色**：DSH 插件、命令行工具和规则包三合一。`package.json` 同时声明了 `dsh.bundle.patch`（`./cordis.patch.yml`，向花名册 `insert` 一行 `id: mcp-audit`）、`bin.dsh-mcp-audit`（`./bin/cli.mjs`）和 `main`（`./lib/index.js`）。
- **组成**：`lib/index.js` 用 `@deepwhale-cn/dsh-guard-core/plugin` 的 `createPlugin` 导出 `name`、`inject`、`apply`，把技能文件 `skill/mcp-audit.md` 和命令行 `bin/cli.mjs` 挂进会话；`bin/cli.mjs` 调 `@deepwhale-cn/dsh-guard-core/cli` 的 `runCli`。检查逻辑是 `rules/` 下的 4 个 JSON 规则，每条带 `id`、`severity`、`source`（依据）、`advice`（建议）和 `check`（匹配方式）。

```mermaid
flowchart LR
  pkg["package.json"] -->|dsh.bundle.patch| patch["cordis.patch.yml"]
  patch --> row["mcp-audit"]
  row --> idx["lib/index.js"]
  idx -->|skillFile| skill["skill/mcp-audit.md"]
  idx -->|binFile| cli["bin/cli.mjs"]
  cli --> core["@deepwhale-cn/dsh-guard-core/cli"]
```

- **适合**：仓库里有 `.mcp.json`、`mcp.json`、`settings.json`、`claude_desktop_config.json` 这类 MCP 配置，想在提交或上线前过一遍配置层面的风险；或者在会话里让模型按技能执行审计并解释依据。
- **不适合**：审查 MCP 服务本身的代码（会不会外发数据，本工具看不到）；判断一个已锁定版本的包是否恶意（锁定版本只防「上游悄悄改」）；查 npm 依赖的投毒面（那是 dsh-dep-audit 的分工）。

## 安装

前提条件（`engines`）：Node `>=18`，DSH `>=0.1.0-rc.6 <0.3.0`。

装成 DSH 插件：

```shell
dsh plugin --profile web add @deepwhale-cn/dsh-mcp-audit
```

不装插件、只当命令行用：

```shell
npx @deepwhale-cn/dsh-mcp-audit
```

包的 `dependencies` 里有 `@deepwhale-cn/dsh-guard-core`（`^0.6.1`），`peerDependencies` 里有 `@deepseek-ai/dsh-skill`（`*`）。

## 快速开始

先看检出效果和规则清单：

```shell
dsh-mcp-audit --demo
dsh-mcp-audit --list-rules
```

`--demo` 用内置样本跑一遍，终端输出里有（节选自 `docs/demo.html`）：

```text
【演示模式】使用内置样本，不是你的真实项目。
扫描范围   内置演示样本 · 故意有问题的项目
检查规则   4/4 条
命中       3 条
【高】2 条
  · MCP 服务用 npx -y 拉未锁定版本的远端包
    位置  mcp.json:3
  · MCP 端点使用明文 http://
    位置  mcp.json:4
【中】1 条
  · MCP 服务指向本地可执行文件或脚本
    位置  mcp.json:5
```

`--list-rules` 列出规则和依据：

```text
深鲸守护 · MCP 服务安全 —— 4 条规则
[high] MCP-UNPINNED-NPX
[high] MCP-PLAINTEXT-URL
[medium] MCP-LOCAL-EXEC
[low] MCP-NO-CONFIG
```

审自己的仓库：在仓库根目录运行并生成 HTML 报告，或像 `tests/run.sh` 那样用 `--root` 指定目录：

```shell
dsh-mcp-audit --html r.html
dsh-mcp-audit --root tests/fixtures/fail/demo-project --quiet
```

生成的 `r.html` 标题为「深鲸守护 · MCP 服务安全 · 检查报告」，顶部有「扫描文件 / 检查规则 / 命中 / 已跳过目录」四张卡片，正文表格的列是「级别 / 问题 / 位置 / 证据 / 建议」。

在 DSH 会话里，装好插件后直接对模型说：

```text
帮我审计这个仓库的 MCP 配置，并说明每条命中的依据。
```

技能文件 `skill/mcp-audit.md`（标题「MCP 服务安全」）里写给模型的用法就是 `--demo`、`--list-rules`、`--html r.html` 这三种，命令行路径由插件在运行时解析。

## 配置

本包没有配置文件，也没有声明环境变量；可调整的是规则文件的字段、`package.json` 的清单字段和命令行参数。

### 规则字段（rules/*.json）

| 名称 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `id` | 字符串 | 如 `MCP-UNPINNED-NPX` | 规则 id，也是 `--json` 输出里 `findings[].ruleId` 的取值 |
| `title` | 字符串 | 如 `MCP 服务用 npx -y 拉未锁定版本的远端包` | 报告里的问题标题 |
| `severity` | 字符串 | `high`、`medium`、`low` | 级别，`--list-rules` 里显示为 `[high]` 这类方括号 |
| `source` | 字符串 | 见各规则文件 | 依据；`tests/run.sh` 会检查每条规则都带 `source` |
| `advice` | 字符串 | 见各规则文件 | 报告里的建议 |
| `check.type` | 字符串 | `file-pattern`（01–03）、`files-lack`（04） | 按正则匹配文件内容；或在没有文件匹配时报告 |
| `check.pattern` | 正则字符串 | 见各规则文件 | 匹配内容 |
| `check.flags` | 字符串 | `g`（02、03）、`i`（04） | 正则标志 |
| `check.wholeFile` | 布尔 | 仅 01 为 `true` | 按整个文件匹配，而不是逐行 |
| `check.paths` | 字符串数组 | 见下表 | 参与检查的文件路径 glob |
| `check.max` | 数字 | `20` | 报出条数的上限 |
| `check.evidence` | 字符串 | 仅 04：`没有任何文件里出现 mcpServers` | 报告里显示的证据文案 |

`check.paths` 的取值：

| 规则 id | `paths` |
|---|---|
| `MCP-UNPINNED-NPX`、`MCP-NO-CONFIG` | `**/mcp*.json`、`**/*mcp*.json`、`**/claude_desktop_config.json`、`**/.mcp.json`、`**/settings.json`、`mcp.json`、`.mcp.json` |
| `MCP-PLAINTEXT-URL`、`MCP-LOCAL-EXEC` | 同上的前五项，不含根目录的 `mcp.json`、`.mcp.json` |

### 清单字段与插件选项

| 名称 | 位置 | 类型 | 默认值 | 作用 |
|---|---|---|---|---|
| `dsh.bundle.patch` | `package.json` | 字符串 | `"./cordis.patch.yml"` | bundle 携带的 patch，向花名册 `insert` 一行 `id: mcp-audit` |
| `bin.dsh-mcp-audit` | `package.json` | 字符串 | `"./bin/cli.mjs"` | 命令行入口 |
| `main`、`exports["."]` | `package.json` | 字符串 | `"./lib/index.js"` | 插件入口 |
| `dependencies` | `package.json` | 对象 | `"@deepwhale-cn/dsh-guard-core": "^0.6.1"` | 提供 `createPlugin` 与 `runCli` |
| `peerDependencies` | `package.json` | 对象 | `"@deepseek-ai/dsh-skill": "*"` | 技能插件的 peer 依赖 |
| `name` | `lib/index.js` | 字符串 | `'mcp-audit'` | 传给 `createPlugin` 的插件名 |
| `skillFile` | `lib/index.js` | 字符串 | `'skill/mcp-audit.md'` | 挂进会话的技能文件 |
| `binFile` | `lib/index.js` | 字符串 | `'bin/cli.mjs'` | 命令行文件 |
| `description` | `lib/index.js` | 字符串 | `审计 MCP 配置：未锁定的远端包、明文端点、可执行本地服务 —— MCP 是 agent 的新攻击面` | 插件描述 |
| `whenToUse` | `lib/index.js` | 字符串 | 当前是一句编写提醒，不是可用的触发说明 | 何时使用本技能 |
| `meta.name` | `bin/cli.mjs` | 字符串 | `深鲸守护 · MCP 服务安全` | 终端报告里显示的名称 |

### 命令行参数

| 参数 | 作用 |
|---|---|
| `--demo` | 用内置样本演示检出效果 |
| `--list-rules` | 列出规则和依据 |
| `--html` | 后跟输出文件名（如 `r.html`），生成 HTML 检查报告 |
| `--root` | 后跟目录路径，指定扫描的根目录 |
| `--quiet` | 精简输出，输出以命中条数开头 |
| `--json` | 输出 JSON，`findings` 数组里每项带 `ruleId` |

这些参数由 `@deepwhale-cn/dsh-guard-core/cli` 的 `runCli` 提供；本包的 README、技能文件和 `tests/run.sh` 里出现了上面这些。

## 它能做什么

| 规则 id | 规则文件 | 级别 | 查什么 | 建议要点 |
|---|---|---|---|---|
| `MCP-UNPINNED-NPX` | `rules/01-unpinned-npx.json` | high | `"-y"` 后面跟的包名没有 `@` 加数字的版本号 | 改成 `some-mcp-server@1.2.3` 这样的锁定写法，才有版本记录可回滚 |
| `MCP-PLAINTEXT-URL` | `rules/02-plaintext-endpoint.json` | high | 引号里的 `http://` 地址，已排除 `localhost`、`127.0.0.1`、`0.0.0.0`、`[::1]` | 改为 `https://`，明文会被中间人看到或改写 |
| `MCP-LOCAL-EXEC` | `rules/03-local-executable.json` | medium | `command` 指向 `./`、`.sh`、`.py`、`.js`、`.mjs`、`/usr/local/bin` 或 `/opt/` | 确认它是不是自己写的、读写目录范围、来源 |
| `MCP-NO-CONFIG` | `rules/04-no-config-found.json` | low | 没有任何文件里出现 `mcpServers` | 把不含密钥的配置模板纳入版本控制 |

除规则外，包里还有这些入口和产物：

- **命令**：`dsh-mcp-audit`（`bin/cli.mjs`），参数见「配置」。
- **技能**：`skill/mcp-audit.md`，六节——为什么 MCP 是新的攻击面、它查什么、怎么用、判据来源、边界、覆盖面。
- **插件**：`cordis.patch.yml` 里的 `mcp-audit` 行，加 `lib/index.js` 导出的 `name`、`inject`、`apply`。
- **输出**：终端报告、HTML 检查报告（`--html`）、JSON（`--json`）。
- **自检**：`tests/run.sh`。它对 `tests/fixtures/fail/demo-project` 要求至少 3 条命中，且 `MCP-UNPINNED-NPX`、`MCP-PLAINTEXT-URL`、`MCP-LOCAL-EXEC` 都报出；对 `tests/fixtures/pass/clean-project` 要求 0 命中；再把样本里的 `@2024.11.0` 去掉做反向验证，要求立刻报出。

## 常见问题

**1. 报了 `MCP-NO-CONFIG`（仓库里找不到 MCP 配置），但我确实在用 MCP。**
规则的含义是配置不在版本控制里：团队成员的配置可能不一致，也没人审查过这些服务要什么权限。建议按 `advice` 所说，把配置模板（不含密钥）纳入版本控制。它只在 `check.paths` 列出的文件名里找 `mcpServers`，文件名不在列表里的配置查不到。

**2. `http://localhost` 或 `http://127.0.0.1` 会被 `MCP-PLAINTEXT-URL` 报吗？**
不会。规则的正则用否定前瞻排除了 `localhost`、`127.0.0.1`、`0.0.0.0`、`[::1]`，`advice` 里也写明本地回环不算。

**3. 我已经锁了版本，为什么还报 `MCP-UNPINNED-NPX`？**
规则匹配 `"-y"` 后面紧跟的包名，版本号要写成 `@` 加数字的形式。`tests/fixtures/pass/clean-project/mcp.json` 里的 `@modelcontextprotocol/server-filesystem@2024.11.0` 是 0 命中的写法；去掉 `@2024.11.0` 后，`tests/run.sh` 要求立刻报出。

**4. 单条规则报出的条数有上限吗？**
有，四条规则的 `check.max` 都是 `20`。

**5. HTML 报告顶部出现「扫描到的文件很少，请确认扫描目录是否正确 —— 不要因「全绿」就放心。」**
这是报告自带的提醒，说明扫描到的文件很少。先确认运行目录或 `--root` 指向的是仓库根目录，再看结果。

**6. 锁了版本就安全了吗？**
不是。锁定版本只防「上游悄悄改」，防不了「这个包本来就是恶意的」。本工具只审配置，MCP 服务的代码里有什么、会不会外发数据，它看不到。

**7. 和 dsh-dep-audit 有什么区别？**
dsh-dep-audit 查 npm 依赖的投毒面，本插件查 MCP 服务的配置风险。

**8. 在脚本里怎么取结果？**
`--quiet` 的输出以命中条数开头，`tests/run.sh` 用 `grep -oE '^[0-9]+'` 取这个数；`--json` 输出的对象里有 `findings` 数组，每项的 `ruleId` 对应规则 `id`。

## 许可

MIT。`package.json` 的 `license` 字段为 `MIT`，`LICENSE` 文件是 MIT License，版权声明为「Copyright (c) 2026 深鲸 DeepWhale」。
