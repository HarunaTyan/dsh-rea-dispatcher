# 变更记录

只记使用者能感知的行为变化；更早版本见 [Releases](https://github.com/HarunaTyan/dsh-rea-dispatcher/releases)。

## 1.4.6

- `rea_tools` 首行末尾自报插件版本，便于确认已装的是哪一版。
- `peerDependencies` 的 `@deepseek-ai/dsh-tools` 区间放宽到 `<0.4.0-0`，与 `engines.dsh` 覆盖的宿主范围一致。
- 落盘提示改为 `read` / `grep`，dsh-ops 装上时仍是 `ops_read_files` / `ops_grep`。

## 1.4.5

- README 写明直挂一侧按 `mcp__rea__` 前缀的注册形状计算；会话状态那句收窄为 6.x 的实测结论。

## 1.4.4

- 直挂体积分开给字符与字节：411,749 字符 / 411,766 字节；比值改用字节对字节。

## 1.4.3

- README 安装段给出 npm 包与发布资产两条路径；配置示例与 REA 侧限制对齐 REA 7.1（Ghidra 12.2、JDK 25）。

## 1.4.2

- `rea_tools` 描述点名 Ghidra / Hopper / IDA 三个后端。

## 1.4.1

- README 写明 REA 7.1 的引擎下限：Ghidra 12.2、JDK 25。

## 1.4.0

- 域入口覆盖 REA 7.1 新增工具族：`dwarf` / `il2cpp` / `gpu` 归 native，`devicetree` / `esp` / `nvs` / `uefi` / `kernel` 归 firmware，`v8` / `playwright` 归 web。
- 目录快照与体积按 REA 7.1.0（285 工具）重算。
