<!-- 生成自 docs/usage.md「故障排查」节（scripts/gen-skill-refs.mjs）——不要手改；改 usage.md 后运行 npm run skill:refs -->

## 故障排查

### 失败之后怎么办

1. 网页上先看执行图。点开节点看验证结论和会话，展开页尾「执行记录」查具体原因。命令行用 `lura report --project <slug> --run <id>` 查看失败归因和重跑建议。
2. 它自己会不会重试，看图里 `retry` 字段给这个节点声明了几次，没声明的节点不重试。内置图的额度写在[内置图](#内置图)每张图的细读里，比如 code-loop 的 dev 崩溃重试 1 次、verify 2 次。重试时节点会收到一行「上一次尝试（第 N 次）未通过：<种类>：<详情>」，照着上次的失败原因改；工作区仍是全新的。
3. 额度用完，图里给这个节点声明了后续路由（`failure_routes`）就转过去；没声明，run 就失败了。
4. 验证判红（verdict red）不是节点崩溃，是另一条路：带着验证报告回去重修，最多图里声明的轮数（code-loop 是 3 轮）。轮数用完还是红，又没有别的路由，run 同样失败。
5. 接着跑：失败的 run 还没作废。`lura resume --project <slug> --run <id> --retry` 给失败的节点追加一次尝试，已完成的节点不重跑，制品、历史和用量都保留（网页上点「继续执行」）。每次调用只追加一次；验证红回环额度用完时，续命会带着报告再给一轮修复。规划拒绝执行这类没有可续目标的普通续命会被拒绝；需要保留当前 run 时，用 `resume --graph <name|path> --retry` 提交新图并继续。想彻底重做就重新发起一个新 run；需要接着上次某个成功节点的产出，用 `--base` 指到该实例分支（`run/<id>/<inst>`），见[拆成多次 run（原子图接力）](#拆成多次-run原子图接力)。
6. 规划拒绝执行：不选图时，composer 发现需求不成立（当前仓库不可行、验收自相矛盾或说不出做完长什么样、决定性歧义、与仓库既有验收冲突而任务未取舍）就不产图，run 以 failed 结束，原因以「规划拒绝执行：」开头，不重试、不进入执行。按原因补全或澄清任务后重新发起，或者显式 `--graph` 选一张图跳过规划；不要原样重发。

### 报错对照

运行时出错都是 `error: <原因>` 这一种格式，退出码 1。常见的几类：

| 报错 | 怎么办 |
|---|---|
| `dsh <版本> < 0.2：Lura 仅支持 dsh ≥0.2…` | dsh 太旧。升级 dsh（`npm install -g @deepseek-ai/dsh@latest`），或者降级 Lura |
| `检测到 llm-pi-ai 配置在别处…` / `检测到 dsh 0.1.x 时代的 ~/.dsh/settings.yaml` | dsh 0.2 以后模型配置按 profile 存。跑 `presets install` 或 `doctor --fix`，它会把 dsh web 那边的模型配置抄过来，再跑 `doctor` 确认 |
| `preset '<id>' missing node.patch.yml at …` | 这个副本不完整，多半是 `<home>/presets/<id>` 里的定制副本：补齐 `node.patch.yml`，或删掉该副本目录改用随包版本 |
| `preset '<id>' not installed (looked in <用户目录> + 随包)` | 图引用的 preset 既不在随包也不在用户目录：自定义 preset 放进 `<home>/presets/`，或用 `--presets` 指到正确目录 |
| `graph <名>@<版本> rejected (N errors): …` | 图没过校验，错误会全列出来，带节点和边的位置：类型接不上（`type break — …`）、成环（`cycle in edges …`）、路由缺 `max`、preset 版本对不上等。照着清单改 |
| `environment requires 'dsh' not found on PATH（随包 preset 已不要求 dsh 在 PATH；报错来自用户目录里的定制副本时，改该副本或删掉它）` | 要求 dsh 的是 `<home>/presets/<id>` 里你自己改过的定制副本（随包 preset 不要求 dsh）。改该副本的 `environment`，或删掉它改用随包版本；确实要用 dsh 运行时而没装 dsh，再去[环境与安装](#环境与安装)装，或者发起时带 `--runtime codex` / `--runtime agy` |
| `! preset '<id>' 本地副本优先于随包版本（…）——要回到随包版本重跑 lura presets install --reset-official`（doctor） | `<home>/presets/<id>` 是你改过的副本，它优先于随包版本。属预期就忽略；要回到随包版本跑 `presets install --reset-official`，副本先备份到唯一的 `.retired/` 目录并打印实际路径，可原样找回 |
| `node '<节点>' 需要 vision（model_requires），有效型号 '…' 无 image 输入声明…--node-model <节点>=<provider>/<型号>` | 这个节点要能看图，它的型号却只声明了文本输入。用 `--node-model` 换成 `models` 里标 `· vision` 的型号，或者改用不带 `model_requires: [vision]` 的 preset |
| `codex 环境检查未过：未定位到 codex 命令…` / `agy 环境检查未过：未定位到 agy 命令…` | 带了 `--runtime codex` 或 `--runtime agy` 但对应 CLI 不在 PATH。按[装 Codex](#装-codex可选第二运行时)或[装 Antigravity](#装-antigravity可选第三运行时)装好；本机装有其他运行时也可以换用 |
| `dsh 环境检查未过：未定位到 dsh 命令，缺省运行时（dsh）不可用——已检测到…` | 本机未装 dsh、发起时没带 `--runtime`。按提示加上 `--runtime codex` 或 `--runtime agy`（网页上切换运行时），或者按[装 dsh 与配模型凭据](#装-dsh-与配模型凭据)装 dsh；提示全都不在 PATH 则是至少装一个 |
| `unknown runtime '<值>'（已知：dsh, codex, agy）` | `--runtime` 只认 `dsh`、`codex` 和 `agy`，检查拼写。不会静默回落到 dsh |
| `codex 运行时不提供 provider '<provider>'（型号 '…'）…` / `agy 运行时不提供 provider '<provider>'（型号 '…'）…` | 这个节点的型号属于别的运行时（preset 写死的 dsh 型号，或 `--node-model` 没带前缀）。用 `--node-model <节点>=<codex|agy>/<型号>` 换成当前运行时的型号 |
| `environment daemons '<exe>' not alive ('<exe> info' failed) — 启动守护进程后重试` | 图里要求的守护进程没在跑 |
| `project '<slug>' not initialized at …; pass --source <git-url\|path> or run init first` | 先 `init`，或者 run 时带 `--source` |
| `no event log for run '<id>' at <path>` | 这个 run id 不属于该项目。用 `status --project <slug>` 查所有的 run id |
| `run '<id>' used graph '…' which is neither archived, adopted, registered nor builtin; …` | 找不到这个 run 的当前图。用 `resume --graph` 重传并作为新修订接受，或者先 `graphs register`，注册后按 id 就能自动找到 |
| `project '<slug>' 没有 delivered run——无可拉取的 mainline` | fetch、merge、pr 只认 delivered 的 run |
| `本地分支 run/<id>/mainline 已存在且 tip 不一致…不覆盖` | 你动过这条分支。确定不要旧的，`git branch -f run/<id>/mainline <sha>` 重置后重试 |
| `镜像中解析不到 main…传 --base <ref> 显式指定起点` | 源仓库没有 main 分支（或者是空仓库），又没写 `--base`。默认起点就是 main，不会自动换成别的分支 |
| `目标分支 <branch> 在 … 不存在` | merge 的 `--branch` 写了一个不存在的分支。指定已有的分支，或者先 `git branch <branch> <起点>` |
| `无法切换到 <branch>（本地未提交变更挡路）` | merge 要切到目标分支，但工作区不干净。先提交或者 stash，再重试；也可以手工 `git checkout <branch> && git merge run/<id>/mainline` |
| `合并没有完成（<target> 与 run/<id>/mainline 冲突）——运行时不代决` | 在 `--into` 里手工 `git merge run/<id>/mainline`，就地解冲突、提交 |
| `gh 不可用（不在 PATH…）——不推送、不开 PR` | 装 gh，或者按输出里的手工命令来（`git push` 加 `gh pr create`）；也可以用 `--gh <path>` 指定可执行文件 |
| `节点 '<node>' 第 N 次尝试失败（<kind>）… 按诚实地板判 run 终态失败` | 重试次数用完，图里也没声明接下来的路由。看 `report` 的失败归因，修任务或者图以后重跑 |
| `--budget 须为正整数 token 数…` | 参数写错了，见 usage 行 |
| `--node-model/--node-effort/--node-budget/--node-time 需要显式 --graph…` | 逐节点覆盖只在显式选图时可用。不选图时由 composer 现场构图，发起时节点还没定 |
| `节点参数修订引用了当前图 '…' 中不存在的节点 '…` | `revise` / `resume --node-*` 的节点名写错了。用图里的节点名（不是 preset id），页面图上或 `report` 能看到 |
| `revise：run '<id>' 已 delivered，节点参数修订被拒绝…` / `…已 aborted…` | 已交付或已放弃的 run 不再改参数。要重做就重新发起 |
| `revise：run '<id>' 仍在规划段…` | 自动规划还没产出执行图，等规划采纳后再改 |
| `未知模型 '<模型>'` / `未知思考深度 '<深度>'` | 模型写成 `<provider>/<型号>`，可选的见 `models`（值域随 `--runtime`：Codex 写 `codex/<型号>`，Antigravity 写 `agy/<型号>`）；深度 dsh 是 off、high、max，Codex 与 Antigravity 以报错里列出的值为准。检查拼写 |
| 网页：「找不到 Codex / Antigravity 命令行工具」/「未确认登录状态」 | 发起表单选了对应运行时。按[装 Codex](#装-codex可选第二运行时)或[装 Antigravity](#装-antigravity可选第三运行时)装好并登录（`codex login` / `agy login`）后点「重新检查」（不用重启网页服务），或切换其他运行时 |
| `节点 '<node>' 声明的默认型号 '…' 不在模型清单…` | 这个 preset 写的型号本机模型目录里没有。用 `--node-model` 换一个 `models` 里列出的型号；若是 `<home>/presets/` 里的定制副本，改它的 `model:` |
| `节点覆盖引用了图中不存在的节点 '<node>'` | 覆盖的键是图里的节点名，检查拼写。在发起表单里点图选节点不会出这个错 |
| `git <args> failed (exit N): …` | git 命令失败了，后面跟着 stderr 的最后几行，多半是源仓库的状态有问题 |
