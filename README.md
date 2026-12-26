![Lura Plugins · Live Unbound, Roam Anywhere.](readme.jpg)

# 在对话里委托 Lura

在 **Claude Code、Codex、ZCode 或 dsh** 里点名 Lura，把代码任务交给它。你的 Agent 会拟好验收标准、推荐流程、估算用量，等你确认后再启动。任务完成后，在原对话里看验证结果，决定是否合并。

**[安装插件](#安装插件)** · [运行环境](#准备运行环境) · [90 秒演示](https://github.com/user-attachments/assets/76bb2f71-7016-4954-9732-47dc5acf6dd6)

## 第一次委托，可以这样说

> 交给 Lura 做。给订单列表加 CSV 导出，只导出当前筛选结果。用带逗号和换行的订单备注做测试，安排独立验证。先给我看方案，完成后先别合并。

启动前，先和 Agent 确认三件事。

1. **导出多少？** 「当前筛选结果」是当前页，还是所有符合条件的订单？
2. **怎么验收？** 先核对订单与筛选条件，再读回 CSV，检查带逗号或换行的备注是否仍在同一单元格。
3. **怎么执行？** 选 `code-loop`，让另一个 Agent 独立验证。核对起点分支、模型和预计用量。

插件只在你明确委托时介入。普通的「修一下这个错误」仍由当前 Agent 处理。

## 安装插件

按你平时聊天的客户端选一项。**添加市场后，记得再安装 `lura` 插件。**

### Claude Code

在 Claude Code 会话里添加市场，然后输入 `/plugin`，从 `lura` 市场安装同名插件。

```text
/plugin marketplace add yiwufen/lura-plugins
```

### Codex

在终端添加市场，再打开插件列表，选择 **Lura plugins → Lura** 并安装。

```bash
codex plugin marketplace add yiwufen/lura-plugins
codex /plugins
```

### ZCode

打开 **Plugin Marketplace → Add**，粘贴下面的仓库地址，添加后选择 **Lura** 安装。

```text
https://github.com/yiwufen/lura-plugins
```

### dsh

把 `web` 换成你平时启动 dsh 会话用的 profile 名称。插件只在这个 profile 中生效。

```bash
dsh plugin --profile web add github:yiwufen/lura-plugins#path:dsh-delegate
```

## 准备运行环境

**插件负责对话，Lura CLI 负责执行。** 即使从 Codex 或 Claude Code 发起委托，插件的默认流程也使用 dsh 运行节点。请准备 [Lura CLI](https://www.npmjs.com/package/@lihangcz/lura) ≥ 0.8.1。

1. 准备 Node.js 24+、Git 和至少有一次提交的项目。先提交任务依赖的改动。
2. 按插件默认流程，安装 dsh 0.2+（`npm install -g @deepseek-ai/dsh@latest`），运行 `dsh web` 配置模型。密钥只填在模型设置里。
3. 在另一个终端安装并检查 Lura。也可以让 Agent 在首次委托时检查，缺少 CLI 或版本过旧时，它会先征得你的同意。

```bash
npm install -g @lihangcz/lura
lura presets install
lura doctor
```

> [!WARNING]
> 启动任务会消耗模型额度。Windows 原生环境下，所有真实节点都请求 `danger-full-access`，可用当前账户权限修改工作区外的文件。仅向可信仓库委托可信任务。

## 哪些事需要你决定

- **启动前**，核对任务和验收标准。注册新项目、全局安装或升级 CLI 都需你同意。
- **执行中**，`code-loop` 验证失败会在本次任务内自动退回修改。遇到人工确认步骤，Agent 会停下来等你。整次任务失败后，由你决定是否重跑。
- **交付后**，先看改动和验证结论，尤其是保留项、未验证项。合并、推送或开 PR 都需要单独授权。

---

[插件指令](lura/skills/lura/SKILL.md) · [命令参考](lura/skills/lura/references/commands.md) · [流程选择](lura/skills/lura/references/graphs.md) · [故障排查](lura/skills/lura/references/errors.md)

演示视频保留了更名前的界面。本仓库由 Lura 主仓自动发布，直接提交的改动会在下次同步时被覆盖。
