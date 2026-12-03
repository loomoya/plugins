# Loomoya IDE

[English](./README.md) | **中文**

> 编辑器扩展与 LSP 接入。

Loomoya 编辑器侧的公开入口。规则引擎只有一份，在 CLI 与它的 LSP server 里。编辑器侧是薄客户端：
不复制规则引擎，只连 `loomoya lsp` 拿诊断、把命令转给 CLI。

## 组成

| 端 | 形态 | 说明 |
| --- | --- | --- |
| VS Code 扩展 | 薄客户端 | 打开 / 修改 / 保存时对当前文件跑 active 护栏并发布诊断 |
| JetBrains 扩展 | 薄客户端 | 同上，走 IntelliJ 平台的 LSP API（需商业版 IDE） |
| LSP | stdio JSON-RPC | 任何支持 LSP 的编辑器都可接入 |

## 前置条件

```bash
npm i -g loomoya-cli    # 编辑器侧依赖 loomoya 在 PATH
loomoya --version
```

若 `loomoya` 不在 PATH，可在编辑器设置里指定 `loomoya.binary` 与 `loomoya.binaryArgs`。

## 已知边界

- JetBrains 插件使用 IntelliJ 平台 LSP API，该 API 只随商业版发布，Community 版无法安装。
- 扩展市场默认走 Open VSX；依赖 Microsoft 私有服务与账号体系的扩展（如 Copilot）不支持。
- `didChange` 不重新摄取全仓库（避免拖慢输入），需要刷新诊断时显式触发。

## 相关

| | |
| --- | --- |
| CLI | https://github.com/loomoya/cli |
| 桌面端 | https://github.com/loomoya/desk |
| 云端 | https://cloud.loomoya.com |

## 反馈

- 问题与建议：在本仓库开 Issue
- 安全问题：**不要开公开 Issue**，见 [SECURITY.md](./SECURITY.md)
