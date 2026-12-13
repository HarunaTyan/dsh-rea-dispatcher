# dsh-rea-dispatcher

DeepSeek Harness 插件。把 [REA](https://github.com/morluto/rea)（逆向 MCP 服务，npm 包 `rea-agents`，后端 [Ghidra](https://ghidra-sre.org/)、[Hopper](https://www.hopperapp.com/)、[IDA](https://hex-rays.com/ida-pro/)）的 285 个工具折叠成 3 条命令，另有 6 个只读域入口。常驻约 5.5 KB，直挂约 412 KB。

## 体积

| 接入方式 | 工具数 | 进入上下文 | 折算 token |
| --- | --- | --- | --- |
| 直接挂载 REA | 285 | 411,766 B（411,749 字符） | 约 10 万至 12 万 |
| 本插件（默认） | 9 | 3,561 字符 / 5,573 B | 约 1.4–1.6 K |
| 本插件（`domainTools: false`） | 3 | 1,541 字符 / 2,293 B | 可忽略 |

> 数字按 `{name, description, parameters}` 序列化后计算，字符数与 UTF-8 字节数分开给；直挂一侧按官方 `dsh-mcp-client` 的注册形状算，工具名带 `mcp__rea__` 前缀。
> 目录快照取自 `rea-agents` 7.1.0（285 个工具）。离线复算：`node test/ab-surface.mjs`，不需要装 REA；B 侧数字是宿主编译产物，装了宿主包才会打印。
> 按工具名整词归域后：native 107、apk 40、web 32、mobile 24、firmware 14、通用 68。域入口只决定列出哪批名字，不改变 `rea_call` 的能力范围。

## 工具

| 工具 | 作用 |
| --- | --- |
| `rea_tools` | 列工具名与标题，按域分组，支持 `filter` |
| `rea_help` | 单个工具的必填项、已知陷阱、参数 schema |
| `rea_call` | 调用工具，参数原样透传 |
| `rea_native` `rea_web` `rea_apk` `rea_mobile` `rea_firmware` `rea_general` | 只读域清单，只列本域工具 |

域入口只列名字，不执行。执行一律走 `rea_call`。

## 安装

先自备依赖，插件不代装引擎。

| 依赖 | 用途 |
| --- | --- |
| DSH | 宿主 |
| Node.js 22 或 24 | 运行 REA 的 MCP 入口 |
| rea-agents | 提供这 285 个逆向工具（7.1.0） |
| Ghidra 12.2 与 JDK 25 | 供需要引擎的工具使用（REA 7.1.0 的要求；REA 6.x 用 Ghidra 12.1.x 与 JDK 21） |

```bash
npm i -g rea-agents
dsh plugin --profile <profile> add dsh-rea-dispatcher
```

`dsh plugin add` 转发给 pnpm，装的是 npm 包；npm 与 GitHub Release 按同一版本发。也可以在 AI 侧用 `install_bundle` 直接装发布资产：`https://github.com/HarunaTyan/dsh-rea-dispatcher/releases/latest/download/dsh-rea-dispatcher.tgz`。

装好后在市场启用，或由 AI 侧调用 `plugin_manager set_bundle dsh-rea-dispatcher enabled=true`，无需重启。`dsh --profile <profile> --dump-config` 里出现 `- id: rea-dispatcher` 即生效。

查已装的插件版本：`rea_tools` 首行末尾带 `dsh-rea-dispatcher <版本>`；命令行用 `dsh plugin --profile <profile> why dsh-rea-dispatcher`。

> 引擎路径默认读 `GHIDRA_INSTALL_DIR` 与 `JAVA_HOME`。没配也能加载并列目录，只有用到引擎的工具会报 REA 自己的错。缺 `rea-agents` 时返回可直接执行的安装提示。

> 宿主版本区间 `>=0.2.1-rc.1 <0.3.0-0 || >=0.3.0-rc.1 <0.4.0-0`。SemVer 要求预发布版本与区间里某个比较器同元组，所以 `0.2.2-rc.x` 不受前段约束、`0.3.1-rc.x` 也不受后段约束；新宿主预发布（例如 `0.3.1-rc.1`）要发版扩区间，改写语法解决不了。

## 使用

这些工具由会话里的 AI 调用，不需要手敲。

```text
rea_tools filter=image
rea_native filter=procedure
rea_help name=inspect_native_load_image
rea_call name=inspect_native_load_image arguments={"path":"C:/target/app.exe"}
```

`rea_help` 开头就是必填项与高代价陷阱：

```text
# procedure_pseudo_code
必填：procedure
⚠️ `0x…` 若不是函数入口会退化成 file offset；先 procedure_info 拿入口再调用
```

REA 的错误原样返回，只在首行标注来源。REA 的会话状态可能不跨轮留存（6.x 上实测过上一轮 `open_binary` 成功、下一轮报 `No app is open`）。插件默认自动重开并重试一次，输出里会标注；`autoReopen: false` 关掉。

> 返回超过 `maxBytes` 时截断，全文落盘并在尾部给出路径与行数，用文件读取工具分段读（`read`；装了 dsh-ops 时是 `ops_read_files`）。

## 配置

默认值都由环境派生，包内不含机器路径。覆盖写在 profile 的 `cordis.patch.yml`，entry id 是 `rea-dispatcher`。

```yaml
- id: rea-dispatcher
  config:
    cwdAllow: ['D:/re-projects']
    ghidraDir: "D:/tools/ghidra_12.2_PUBLIC"
    javaHome: "D:/tools/jdk-25.0.5.1+2"
    callTimeoutMs: 600000
    maxBytes: 40000
```

> patch 里的 `config` 是整体替换，不是深合并；覆盖时要把用到的键一次写全。

| 键 | 作用 | 默认 |
| --- | --- | --- |
| `reaMjs` | `scripts/rea.mjs` 路径 | 自动探测 |
| `ghidraDir` | 注入 `GHIDRA_INSTALL_DIR` | 同名环境变量 |
| `javaHome` | 注入 `JAVA_HOME`，并把其 `bin` 前置到 PATH | 同名环境变量 |
| `cwdAllow` | 会话目录白名单 | `[]`，不限制 |
| `maxBytes` | 单次返回上限（按 UTF-16 字符计，不是字节） | 20000 |
| `autoReopen` | 掉线自动重开一次 | `true` |
| `spill` | 超限时落盘全文 | `true` |
| `spillDir` | 落盘目录 | 空 = `<DSH_HOME>/rea-spill` |
| `spillKeep` | 落盘文件保留份数 | 50 |
| `domainTools` | 是否注册 6 个域入口 | `true` |
| `domainLimit` | 域清单条数上限 | 40 |
| `helpMaxChars` | `rea_help` 返回上限 | 12000 |
| `callTimeoutMs` | 单次调用超时 | 300000 |
| `listTimeoutMs` | 握手与列目录超时 | 120000 |

## 边界

**`cwdAllow` 只约束会话目录**

- 空数组不限制。非空时按路径段比较，`/re/proj2` 不会被 `/re/proj` 放行，比较前折叠 `.` 与 `..`，Windows 忽略大小写。
- 取不到会话目录时拒绝。
- 它不约束 `rea_call` 参数里的路径。要更硬的隔离，把 REA 子进程放进受限账户或沙箱。

**适合与不适合**

- 适合单点可验证的查询（伪代码、交叉引用、字符串、导入导出表）与逐步缩小范围的探索。
- 不适合长时间维持同一二进制状态的深挖，超时会丢子进程；也不适合全量枚举。

## REA 侧限制

- **Windows 上本机只验证过 native PE**。ELF 能 `open_binary`，深分析在 6.7.0 上被四个 provider 全拒（`target_format_unsupported`）；7.x 新增了部分 RISC-V / MIPS ELF 与裸固件目标，本仓库没验证。打开成功不等于可分析。
- **不带符号**。REA 不导入同目录 PDB，函数仍显示为 `FUN_1400xxxxx`，要符号得本地跑 `analyzeHeadless`。
- **引擎版本有下限**。`rea-agents` 7.1.0 的 doctor 只接受 Ghidra `12.x >= 12.2` 与 JDK `25+`；版本不够时工具能列出来，但引擎类工具会失败。

## 排错

| 现象 | 处理 |
| --- | --- |
| `未找到 rea-agents 的 MCP 入口` | `npm i -g rea-agents`，或配 `reaMjs` / `REA_MJS` |
| `当前目录未授权` | 会话目录不在 `cwdAllow` 里，调整配置或在允许目录开会话 |
| `target_format_unsupported` | 目标格式不支持，见上面 REA 侧限制 |
| `capability_unavailable` | 缺外部工具，例如 `tshark` |
| 插件被宿主跳过或停用 | 宿主版本不在上面的 `engines.dsh` 区间；升到区间内的宿主，或发版扩区间 |

## 开发与反馈

测试脚本在仓库里，npm 包不含 `test/`。

```bash
git clone https://github.com/HarunaTyan/dsh-rea-dispatcher && cd dsh-rea-dispatcher
node test/resolver.mjs
node test/smoke.mjs
node test/ab-surface.mjs
node test/start-failure.mjs
```

推送白名单、发版步骤与文档分层规则见 [MAINTAINING.md](https://github.com/HarunaTyan/dsh-rea-dispatcher/blob/main/MAINTAINING.md)。变更记录见 [CHANGELOG.md](https://github.com/HarunaTyan/dsh-rea-dispatcher/blob/main/CHANGELOG.md)。

问题提到 [Issues](https://github.com/HarunaTyan/dsh-rea-dispatcher/issues)，附 DSH 版本、`rea-agents` 版本与报错原文。个人维护，按优先级尽力修复。

## 许可

MIT。与 REA、Ghidra、DSH 等项目无隶属关系。
