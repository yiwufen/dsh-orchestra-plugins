<!-- 生成自 docs/usage.md「故障排查」节（scripts/gen-skill-refs.mjs）——不要手改；改 usage.md 后运行 npm run skill:refs -->

## 故障排查

### 失败之后怎么办

1. 先看报告：`dsh-orchestra report --project <slug> --run <id>`。「失败归因」一节写的是哪个节点、第几次尝试、哪类失败（crash、timeout、contract、budget-exhausted），还有重跑建议。网页 run 页的「交付报告」是同一份内容。
2. 它自己会不会重试，看图里 `retry` 字段给这个节点声明了几次，没声明的节点不重试。内置图的额度写在[内置图](#内置图)每张图的细读里，比如 code-loop 的 dev 崩溃重试 1 次、verify 2 次。
3. 额度用完，图里给这个节点声明了后续路由（`failure_routes`）就转过去；没声明，run 就失败了。
4. 验证判红（verdict red）不是节点崩溃，是另一条路：带着验证报告回去重修，最多图里声明的轮数（code-loop 是 3 轮）。轮数用完还是红，又没有别的路由，run 同样失败。
5. 重跑：修好任务描述或者图以后，重新发起一个 run。失败的 run 已经结束，`resume` 对它没用；想接着用上次交付的部分，用 `--base` 指到它的 mainline，见[拆成多次 run（原子图接力）](#拆成多次-run原子图接力)。

### 报错对照

运行时出错都是 `error: <原因>` 这一种格式，退出码 1。常见的几类：

| 报错 | 怎么办 |
|---|---|
| `dsh <版本> < 0.2：orchestra 仅支持 dsh ≥0.2…` | dsh 太旧。升级 dsh（`npm install -g @deepseek-ai/dsh@latest`），或者降级 dsh-orchestra |
| `检测到 llm-pi-ai 配置在别处…` / `检测到 dsh 0.1.x 时代的 ~/.dsh/settings.yaml` | dsh 0.2 以后模型配置按 profile 存。跑 `presets install` 或 `doctor --fix`，它会把 dsh web 那边的模型配置抄过来，再跑 `doctor` 确认 |
| `preset '<id>' missing node.patch.yml at …; run 'presets install' first` | 真跑前先 `presets install` |
| `preset '<id>' not installed (looked in <dir>)` | 图引用的 preset 不在注册表里。跑 `presets install`，或者用 `--presets` 指到正确的目录 |
| `graph <名>@<版本> rejected (N errors): …` | 图没过校验，错误会全列出来，带节点和边的位置：类型接不上（`type break — …`）、成环（`cycle in edges …`）、路由缺 `max`、preset 版本对不上等。照着清单改 |
| `environment requires 'dsh' not found on PATH` | 找不到 dsh。回到[环境与安装](#环境与安装)装好再来 |
| `environment daemons '<exe>' not alive ('<exe> info' failed) — 启动守护进程后重试` | 图里要求的守护进程没在跑 |
| `project '<slug>' not initialized at …; pass --source <git-url\|path> or run init first` | 先 `init`，或者 run 时带 `--source` |
| `no event log for run '<id>' at <path>` | 这个 run id 不属于该项目。用 `status --project <slug>` 查所有的 run id |
| `run '<id>' used graph '…' which is neither registered nor builtin; …` | resume 或 confirm 找不到这个 run 用过的自定义图。重传 `--graph`，或者先 `graphs register`，注册后按 id 就能自动找到 |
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
| `未知模型 '<模型>'` / `未知思考深度 '<深度>'` | 模型写成 `<provider>/<型号>`，可选的见 `models`；深度只有 off、high、max。检查拼写 |
| `节点 '<node>' 声明的默认型号 '…' 不在模型清单…重跑 presets install` | 旧 home 里的 preset 没刷新。重跑 `presets install` |
| `节点覆盖引用了图中不存在的节点 '<node>'` | 覆盖的键是图里的节点名，检查拼写。在发起表单里点图选节点不会出这个错 |
| `git <args> failed (exit N): …` | git 命令失败了，后面跟着 stderr 的最后几行，多半是源仓库的状态有问题 |
