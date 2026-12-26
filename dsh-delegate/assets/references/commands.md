<!-- 生成自 docs/usage.md「命令参考」节（scripts/gen-skill-refs.mjs）——不要手改；改 usage.md 后运行 npm run skill:refs -->

## 命令参考

下面的 `usage:` 行和命令自己的帮助文本一致。`-v` 看版本，`-h` 看全部子命令，`<cmd> -h` 看单个命令，它们的退出码都是 0。`-h` 只打帮助、不执行命令本身，连会落盘的 `presets install -h` 也一样。不带参数、命令拼错或者缺必填参数时，会打印用法并以退出码 2 退出。

### init

```
usage: init <git-url|本地路径> [--name <slug>] [--home <dir>]
```

注册项目：把源仓库克隆成 `<home>/projects/<slug>/repo.git`（bare）。源可以是本地路径或 git URL（`https://`、`git@`、`ssh://`、`file://`），本地源必须已经是 git 仓库。`--name` 默认取路径或 URL 的最后一段，去掉 `.git`。

- 输出 `project:`、`repo:`、`base:` 三行，base 是这次交付的起点 commit。
- 源仓库有未提交的改动时会列出警告，这些改动不参与交付。
- 基座仓里的提交身份固定是 `lura <lura@local>`，不用你的全局 git 配置。
- 以后每次 run 启动前，基座仓都会先从源同步一次，所以本地的新提交、新分支不用手动弄进来。URL 源同步失败时 run 会报错。
- 不 `init` 也能直接 `run --source <本地路径>`，顺手注册；URL 源必须先 `init`。

### projects

```
usage: projects [--home <dir>]
```

只读，列出全部已注册的项目，一行一个，按最近活跃排序（最新 run 在前的靠前，没跑过 run 的排最后）：

```
demo    /home/user/proj            12 runs  latest rmtmgg0ou1kyp delivered
webapp  git@github.com:acme/w.git   3 runs  latest rmtxxxx1234 awaiting-confirm
old     /home/user/legacy           0 runs  —
```

slug 是 `<home>/projects/` 下的目录名。source 是 `init` 时记下的本地路径或 git URL，读不到时显示「未知」。runs 是事件日志的个数；latest 是最新一次 run 的状态，算法和 `status` 一样，没跑过显示 `—`。忘了项目名的时候，按 source 那一栏找到你的仓库目录就行。

### presets install

```
usage: presets install [--home <dir>] [--presets <src-dir>] [--reset-official]
```

官方 preset 不需要安装：它们随 npm 包一起装，Lura 直接从包里读（升级 Lura 即升级）。这条命令默认只做环境装配，不改动 `<home>/presets/` 里的任何用户副本；第一次装好 Lura 后跑一次即可，升级后一般不用再跑，重复执行没问题。它做这些事：

- 在 `$DSH_HOME/profiles/orchestra-node` 装 orchestra-node profile（用 pnpm link 到随包的插件，最多等 180 秒）。失败只是警告（警告里带 pnpm 的错误码；Windows 上常见原因是没有符号链接权限——开「开发者模式」后重跑），退回黑盒模式。本机没装 dsh（只用 Codex 或 Antigravity）时这一步整个跳过：不往 `$DSH_HOME` 写东西，也不跑 pnpm。
- 把别的 dsh profile（比如 dsh web）里已经配好的模型配置，同步到这个 profile 的 `cordis.patch.yml`。旧版本留在 `<home>/dsh/settings.yaml` 里的全局配置会被一次性迁移过来，原文件改名成 `.migrated` 留着。模型和凭据见[模型与凭据](#模型与凭据)。

`--reset-official` 是显式对齐开关：检查 `<home>/presets/` 里和官方同名的副本，只有整棵目录树与随包完全一致的托管副本才直接删除；改过的、带新增文件或空目录的、缺文件或读不了的、旧版内容的、以及用 `--presets` 显式装入的副本，都会先放进 `<home>/presets/.retired/` 保留，再由随包版本接管。备份目录使用 `<id>`、`<id>-1`、`<id>-2`… 中第一个空位，绝不覆盖旧备份；命令会打印每个副本的实际备份路径，需要继续使用时把它拷回 `<home>/presets/<id>` 即可。

`--presets <src-dir>` 是另一种用法：把 `<src-dir>` 里的每个 preset 装进 `<home>/presets/`；同 id 的已有目录会先备份到唯一的 `.retired/` 路径，不覆盖历史备份，其他 preset 不动。自定义 preset 放进用户目录就是耐久的，不会被执行默认安装清掉。从 src 装进去的副本清单标 `custom`，即使和官方同 id 也算你的定制、优先生效。`--reset-official` 与 `--presets` 不能同时使用。

输出 `presets:`（随包数 + 用户数）、`bundled:`（随包 id）、`retired:`（保留的备份及实际目录，一条一个 id）、`cleaned:`（仅 `--reset-official` 删除的整树完全一致副本）、`installed:`（`--presets` 装入的 id）、`model profile patch:`、`node profile:`、`codex runtime:`、`agy runtime:` 几行；没有对应动作的行不打印。

### run

```
usage: run --project <slug> (--task <text> | --task-file <path> | --run <id> --input <sha>) [--attach <path>]... [--source <path>] [--graph <name|path>] [--base <ref>] [--runtime <dsh|codex|agy>] [--budget <tokens>] [--fake] [--inject <node>=<mode>[,...]] [--node-model <node>=<model>[,...]] [--node-effort <node>=<effort>[,...]] [--node-budget <node>=<tokens>[,...]] [--node-time <node>=<seconds>[,...]] [--jobs N] [--no-plugin] [--home <dir>] [--presets <dir>]
```

| 选项 | 说明 |
|---|---|
| `--project` / `--task` | `--project` 必填；任务原文由 `--task`、`--task-file` 之一提供（二选一），网页服务则用 `--run` 加 `--input` 带入已建好的快照。task 原样发给每个节点；只带附件、不写文字也能发起。 |
| `--source` | 项目还没注册时，用这个本地路径顺手注册。 |
| `--attach <path>` | 可重复。把本地文件按给出顺序登记为附件，每次 run 最多 20 个、单个 50 MiB、合计 100 MiB。附件连同任务原文一起存成这次 run 的输入快照（`refs/run/<id>/input`），每个节点工作区里的 `.lura-input/` 都有同一份：PNG / JPEG / WebP / GIF 作为图片输入送给模型，其他文件由节点按路径读取。dsh 与 agy 黑盒模式下带图片会被拒绝；agy 增强路径（ACP）另受单图 20 MiB / 合计 30 MiB 限制。 |
| `--task-file <path>` | 任务原文来自一个 UTF-8 文本文件，与 `--task` 二选一；用它或 `--attach` 都会建输入快照。 |
| `--run <id>` / `--input <sha>` | 网页服务内部使用：`lura web` 先建好快照，再用这两个参数让 CLI 以指定的 run id 发起；`--input` 必须等于该 run 的 `refs/run/<id>/input`，不能与 `--task`、`--task-file`、`--attach` 同用。手工发起不需要它们。 |
| `--graph` | 用哪张图，见下。不填就是现场构图（内置的 `compose`）：先确认任务成立，再看结构够不够，最后比成本；需求不成立时不产图，run 直接失败并说明原因，不重试（见[失败之后怎么办](#失败之后怎么办)）。 |
| `--base` | 起点分支或 commit，默认 main，也可以写 `run/<id>/mainline`。解析结果会打在启动行里（`base: <ref>@<sha10>`）；镜像里没有 main 又没指定时报错。每次 run 启动前会先从源同步镜像，所以本地路径源直接写你当前的分支名，就能拿到最新的提交。基线 commit 记在 `run_started` 事件里，之后分支再动，不影响 resume 和 confirm。 |
| `--runtime` | 节点运行时：`dsh`（缺省）、`codex` 或 `agy`。整个 run 的所有节点都在它上面跑，记进 `run_started`，resume 和 confirm 自动沿用，不切换。图工坊（聊天构图，`#/studio`）恒为 dsh。Codex 或 Antigravity 要先装好并登录，见[装 Codex](#装-codex可选第二运行时)与[装 Antigravity](#装-antigravity可选第三运行时)；不认识的值直接报错，不会静默回落到 dsh。 |
| `--budget` | 正整数，单位 token。只是 composer 决定结构时的一个参考，运行时不会拿它卡任何节点。节点默认只有异常兜底，想真正卡住某个节点用 `--node-budget` 或 `--node-time`，见[花费与预算](#花费与预算)。 |
| `--node-model` | 给单个节点换模型：`<节点>=<provider>/<型号>[,...]`，比如 `zai-coding-cn/glm-4.7`。型号必须在所选运行时的 `models` 目录里（`models --runtime <运行时>`；Codex 形如 `codex/<型号>`，Antigravity 形如 `agy/<型号>`），不在会报「未知模型」并列出你能选的。没写的节点用它 preset 里的默认型号，preset 也没写就用全局缺省。还有一个限制：preset 声明了 `model_requires: [vision]` 的节点（比如 ux-eval），选的型号没有声明支持图片输入时，发起时就会拒绝。要用它，发起时得用 `--graph` 选定一张图；节点名不在图里会报错。覆盖会记进 `run_started`，resume 和 confirm 时自动沿用。 |
| `--node-effort` | 单个节点的思考深度：`<节点>=<深度>[,...]`。值域随运行时：dsh 是 `off\|high\|max`，默认 high；Codex 是 `none\|minimal\|low\|medium\|high\|xhigh`；Antigravity 是 `low\|medium\|high\|xhigh\|max`（型号目录里声明了别的档位也认），不写就用运行时缺省。其余和 `--node-model` 一样。 |
| `--node-budget` | 单个节点的 token 上限：`<节点>=<正整数>[,...]`，这是唯一的节点 token 约束（preset 里的 `budget.max_tokens` 已不生效）。用到 80% 时提醒收尾，到上限取消这个实例；不填就只有 1 亿的异常兜底。重试次数不归它管。其余和 `--node-model` 一样。 |
| `--node-time` | 单个节点的时限，单位秒：`<节点>=<正整数>[,...]`，这是唯一的节点时限（preset 里的 `budget.wall_clock_s` 已不生效）。用到最后四分之一（至少留 15 分钟）时提醒收尾，到点才终止；不填就只有 24 小时的异常兜底，不定时收尾。其余和 `--node-model` 一样。 |
| `--jobs` | 并发数，默认 `max(1, min(8, 总内存/2/300MB, CPU数-1))`。 |
| `--no-plugin` | 强制用黑盒模式，不用节点代理插件。 |
| `--presets` | preset 注册表目录，默认 `<home>/presets`。 |

`--graph` 的值如果是存在的文件路径，就按路径加载；否则当图名找，注册到 `<home>/graphs/` 的和内置图都在范围内。`dev-flow` 取最高的版本，`dev-flow@1.x` 取 1.x 里最高的，`dev-flow@1.0.0` 要精确对上。同一个名字在注册图和内置图里都有，会报歧义。想让自建的图能按名字引用，先 `graphs register`。

结束时打印终态、`mainline` 和 run id。`delivered` 退出 0，`failed` 退出 1，停在门禁（`awaiting-confirm`）也退出 0。

### resume

```
usage: resume --project <slug> --run <id> [--graph <name|path>] [--retry] [--node-model <node>=<model>[,...]] [--node-effort <node>=<effort>[,...]] [--node-budget <node>=<tokens>[,...]] [--node-time <node>=<seconds>[,...]] [--fake] [--jobs N] [--home <dir>] [--presets <dir>]
```

接着跑一个没结束的 run（中断、崩溃、断电之后）。不传 `--graph` 时，当前执行图按这个顺序找：当前修订存档；现场构图那次采纳的图；run 日志里记的图 id，去注册图和内置图里找。新 run 会在发起或采纳时把起始执行图存进 git，所以通常不用重传。旧日志里按临时路径加载、没注册且没有存档的图，需要重传 `--graph` 并将其作为新修订接受，或者先 `graphs register`。

中断时还在跑的那些实例按崩溃处理：节点有崩溃重试额度就重试，没有就判失败。对已经 `delivered` 或 `aborted` 的 run，`resume` 不做任何修改，直接返回原来的终态。run 所在进程仍持有写锁时，不能从另一边改图。

`--graph <name|path>` 是提交图修订的唯一入口，见[调整流程后继续](#调整流程后继续)。`--retry` 对已失败的 run 追加一次尝试，已完成且仍适配当前图的节点不重跑。`--node-model` 等四个 `--node-*` 旗标在续跑的同时修订节点参数（见[运行中调整节点参数](#运行中调整节点参数)），可以和 `--graph` 一起提交；run 已 `delivered` 或 `aborted` 时和 `--graph` 一样被拒绝。

### confirm

```
usage: confirm --project <slug> --run <id> [--abort] [--fake] [--jobs N] [--home <dir>] [--presets <dir>]
```

处理停在人工门禁的 run。不带参数是放行，接着往下跑；`--abort` 是放弃，run 的终态是 `aborted`（不算失败），退出码 0，后面的节点不再执行。对已经结束的 run 什么都不做。`confirm` 不接受 `--graph`，要调整当前图请用 `resume --graph`。

### 调整流程后继续

run 停住或中断后，可以保留同一个 run，显式提交一份新图：

```bash
lura resume --project demo --run <run-id> --graph my-flow@1.1.0
# 已 failed 的 run 必须同时明确重试：
lura resume --project demo --run <run-id> --graph ./my-flow.yml --retry
```

`resume --graph <name|path>` 是修订当前图的唯一入口。新图先走与发起时相同的解析和静态校验，非法候选不会写事件或改变图版本。supervisor 仍在运行时不能改图；孤儿和未收集的尝试会先按旧图收敛，只有全部在途实例收尾后才切换。`interrupted` 可以直接修订，进入时已经 `failed` 必须带 `--retry`，`delivered` 与 `aborted` 不接受修订，`confirm` 也不接受 `--graph`。收敛过程中如果某个在途实例按崩溃判死、又没有重试或路由可走，run 会转为 `failed`，这次修订不会被接受，带上 `--retry` 重新提交即可。run 还在规划段（现场构图尚未采纳执行图）时不能修订，修订候选也不能再包含构图节点：规划只在发起时做一次。

切换后，节点定义、preset 与直接上游语义都未变的有效成功结果会直接复用，原有分支和制品不重跑。新增节点、定义变化的节点，以及上游语义变化的下游节点会重新执行。候选图与当前图只有名称、版本或排列顺序等展示差异时，不追加修订事件。移除节点不会阻塞新图收敛，它的历史实例、分支、制品和事件仍保留。定义没变的节点按原来的节奏继续：已就绪但还没派发的工作包会重新排队；验证红之后还没来得及跑的修复会接着跑并重新验证；已确认过的人工门禁不再询问，门禁两端的节点定义变了才需要重新确认。

修订历史保存在 run 的 git 存档中，已接受版本不可覆盖。`report` 和网页 run 页显示当前图及 `r<修订号>`，节点时间线标出实例所属修订；网页图接口可用 `rev=N` 回读历史版本。`graphs save` 默认沉淀当前修订。自动重试与路由预算按 run 跨修订累计，改图不会清零已经消耗的额度。

### 运行中调整节点参数

run 跑着的时候想换模型、改思考深度、放宽或收紧 token 上限和时限，不用停下来重发。参数不是流程结构：改它不换图版本，已经完成的节点不重跑，正在跑的那次尝试也按原来的参数跑完；**新参数从下一次派发开始用**——还没轮到的节点、失败后的自动重试、点「继续执行」补的那次尝试。

网页上，run 页点执行图里的节点，右侧抽屉顶部的「参数」卡就是这个节点的模型、思考深度、token 上限和时限，改哪项就提交哪项；token 上限是档位下拉——默认、低（1M）、中（5M）、高（20M）或自定义（按 token 填，旁边即时显示缩写），不必先弄清 token 的计量单位；时限填数字再选小时、分钟或秒。选回「默认」或清空数字框，就是撤销那项覆盖，回到节点默认值。有改动时「应用」才亮起，点下去后卡片里会显示等待生效、已生效，或者被拒绝的原因。命令行：

```bash
# supervisor 还在跑：写进这个 run 的请求箱，它在下一轮派发前应用
lura revise --project demo --run <run-id> --node-model coder=zai-coding-cn/glm-4.7 --node-effort coder=high
lura revise --project demo --run <run-id> --node-time testing=1800 --node-budget coder=2000000
# 撤销某项覆盖：值留空，回到节点默认
lura revise --project demo --run <run-id> --node-budget coder=
```

```
usage: revise --project <slug> --run <id> --node-model <node>=<model>[,...] [--node-effort <node>=<effort>[,...]] [--node-budget <node>=<tokens>[,...]] [--node-time <node>=<seconds>[,...]] [--wait <ms>] [--home <dir>] [--presets <dir>]
```

`revise` 只改参数，不启动也不续跑 run。supervisor 不在时（已停止、等门禁、崩溃之后），它直接写入，之后 `resume` 或「继续执行」按新参数派发；supervisor 在时，它把请求交给 run，缺省最多等 10 秒看结果（`--wait 0` 不等）。退出码 0 表示已生效或仍在等待生效，1 表示被拒绝，原因照原样打印。四个 `--node-*` 的值留空（如 `--node-budget coder=`）就是清除那项覆盖。

停着的 run 也可以在续跑时一步改好：

```bash
lura resume --project demo --run <run-id> --retry --node-model coder=zai-coding-cn/glm-4.7
```

这些情况会被拒绝：run 已经 `delivered` 或 `aborted`；还在自动规划、执行图没定下来；节点不在当前图里；型号或思考深度不在当前运行时的目录里；要看图的节点选了不支持图片的型号。被拒绝的修订不写事件，页面和命令行都会说明原因。失败的 run 可以改参数（终态不变），改完点「继续执行」或 `resume --retry`，重试就按新参数跑。

想马上换掉正在跑的那个节点：参数修订不打断在途尝试，要等它跑完或失败。先 `stop`（被终止的尝试按崩溃收敛），再 `resume`，重试就用新参数了。

每次修订都记在 run 的事件里：「流程」行的修订历史列出改了什么，节点卡上能看到每次尝试实际用的参数。

### stop

```
usage: stop --project <slug> --run <id> [--home <dir>]
```

停掉一个正在跑的 run，相当于在终端里按 Ctrl+C。从网页发起的 run 没有终端可以按，就用这个命令。停了以后 run 不算结束，之后可以 `resume` 接着跑，或者 `confirm --abort` 放弃。

supervisor 还活着时，它发 SIGINT 让进程组退出，退了以后报告一声。supervisor 已经不在了（比如崩溃留下的残留锁），会告诉你现在的状态和下一步。30 秒还没退出，就提示你稍后再试，或者自己 `kill <pid>`，退出码 1。

### status

```
usage: status --project <slug> [--run <id>] [--home <dir>]
```

不带 `--run`：列出项目全部 run，新的在前，每行是：

```
<run-id>  <图>  <运行时>  <状态>  <完成>/<总数> inst  [⏸门禁待确认][⚠N 孤儿待收敛]  「任务截断24字」
```

`<运行时>` 是这个 run 发起时选的节点执行基座（`dsh`、`codex` 或 `agy`）；旧日志里没记运行时的 run 按 `dsh` 显示。

带 `--run`：每个实例一行（状态、第几次尝试、分支、用量），后面是 token 合计、路由记录、门禁记录和终态。例：

```
run rmtmgg0ou1kyp graph single@1.0.0 runtime dsh — delivered
  compose-1: succeeded (attempt 1) [run/rmtmgg0ou1kyp/compose-1]
  deliver-1: succeeded (attempt 1) [run/rmtmgg0ou1kyp/deliver-1]
terminal: delivered — 图 single@1.0.0 全部 1 个节点成功交付
mainline: refs/heads/run/rmtmgg0ou1kyp/mainline@ba16ec0f8b…
```

### report

```
usage: report --project <slug> --run <id> [--home <dir>]
```

打印一次 run 的报告，只读，不改任何状态。里面有：任务、图、运行时、状态、总时长；composer 选结构的记录；规格对账（需求节点把任务原文逐条对了一遍，列出它做的假设，需求节点一跑完就能看，发现理解偏了可以及时停）；解决思路（实现节点写了它怎么想的，还有它标出来的歧义解读和已知限制）；验证结论（每个验证节点的结论和原话，逐条验收的计数、失败明细、保留项和未验证项；带着保留项的 green 不等于全绿）；每个节点每次尝试的结果和制品；token 花费；失败的话还有归因和重跑建议，如果是 composer 选了单节点图之后失败的，会建议用 `--graph code-loop` 重跑。单独发的 `verify-single`，结论也在这里。run 没结束时提示可以 `resume`。

### fetch

```
usage: fetch --project <slug> --into <本地仓库路径> [--run <id>] [--home <dir>]
```

把 run 的 `mainline` 写成你仓库里的同名分支 `run/<id>/mainline`。只加这一条分支，你当前检出的分支和工作区都不动。同名分支已经存在、又指向别的 commit 时，会拒绝覆盖；确实不要旧的，用 `git branch -f run/<id>/mainline <sha>` 重置后再来。`--run` 默认取最近一次 delivered 的 run；没交付的 run 没有 mainline，所以只认 delivered。拿到分支之后怎么合，由你决定。

网页上点「更多」里的「只取分支到本地」即可执行这个命令。用本地路径注册的项目不用填路径；用 Git URL 注册的要填一次，界面会记住。

### merge

```
usage: merge --project <slug> --into <本地仓库路径> [--run <id>] [--branch main] [--home <dir>]
```

把 mainline 合进你的仓库。按仓库有没有远程分两种：

- 没有 `origin`：合入目标分支（默认 main，`--branch` 可改）。目标不是当前分支时会先 `git checkout` 过去，再用 `--no-ff` 合并，所以这个合并提交可以整体 `git revert -m 1`。目标分支不存在会报错。
- 有 `origin`：方向反过来。它检出 `run/<id>/mainline`，把本地 main 合进这条 run 分支（提交信息 `lura: merge main into run <id>`，不走网络），让你在 run 分支上测试。你的本地 main 不会被这个命令改写，之后它只通过远程 PR 合入后的 `git pull --ff-only` 更新。不然同一个合并会发生两次，SHA 不同，本地和远程的 main 必然分叉。测试通过后用 `pr` 推送开 PR。本地 main 落后 `origin/main` 时，会提示先 `git pull --ff-only`。没有 main 分支时跳过合并这一步，不挡路。
- 有 `origin`、但你明确写了 `--branch`：按第一种方式做，不过会警告，因为这样本地 main 和 `origin/main` 会分叉。想对齐回去用 `git fetch origin && git reset --hard origin/main`，先把未提交的改动处理掉。

三种情况相同的地方：工作区有未提交的改动挡住了 checkout，就停下并给提示，退出码 1；要合的内容已经在目标分支的历史里，什么都不做，退出码 0；冲突时 `git merge --abort` 回滚，停下来给出手工处理的提示，不会替你决定怎么解。

网页上的按钮也跟着分：没有 `origin` 时点「合并进 main」，可在「更多」中换目标分支；有 `origin` 时在「更多」中点「检出测试分支」。URL 项目如需本地测试，先在「更多」中选择本地副本，再按该副本的情况操作。

### pr

```
usage: pr --project <slug> [--into <本地仓库路径>] [--run <id>] [--base main] [--gh <path>] [--home <dir>]
```

把 run 分支推到远程并开 PR。按项目是怎么注册的分两种：

- 用 Git URL 注册的项目：镜像仓库的 origin 就是托管仓库，直接从镜像推（`git push origin run/<id>/mainline`），不需要本地副本，也不要传 `--into`，传了会被拒绝。推完用 `gh pr create --repo <owner/name> --base <main> --head run/<id>/mainline` 开 PR。
- 用本地路径注册的项目：先 fetch 到 `--into` 那个副本，再从副本 `git push origin`，在副本里 `gh pr create`。

只有这个命令会推远程。推之前先检查 `gh` 在不在，没有 `gh` 就不推也不开 PR，免得远程留一条没开 PR 的分支。没有 origin、推送失败、开 PR 失败（比如同一个 head 的 PR 已经存在）、镜像的 origin 不是 GitHub（自建 GitLab、`file://` 等），都会报错并给出等价的手工命令，退出码 1。推送前会先刷新对基线的视角；run 的基线落后于 `<base>` 时给警告但不拦，冲突留到 PR 里解决。`--base` 默认 main；`--gh` 指定 gh 的路径，也可以用环境变量 `DSH_ORCHESTRA_GH`。有远程时，网页上的主按钮「推送并开 PR」执行这个命令，无需先取分支。

有 `origin` 的仓库，推荐的顺序是 `merge`（在 run 分支上测）、`pr`（推送开 PR）、在 GitHub 上合并、`git pull --ff-only` 更新本地 main，这样全程不会分叉。

### gc

```
usage: gc --project <slug> [--dry-run] [--cache-limit <MiB>] [--home <dir>]
```

清理运行产物、释放磁盘空间用 `gc`。它分四层回收，每一项都打印「将回收」还是「保留（原因）」：

1. 已经结束的 run 的执行 worktree。
2. 分支。成功的 run 长期保留 `mainline` 和 `artifacts`，只回收各节点的实例分支；失败或放弃的 run，分支全量保留最近 5 个的。
3. `<home>/caches/` 里的缓存，按最近使用情况清，默认最多 10 GiB（`--cache-limit` 改，单位 MiB）。
4. docker 镜像，只回收带 `org.dsh-orchestra.run` 标签的（deploy 节点构建出来的镜像都带）。

`--dry-run` 只看不删。真删之后会跑一次 `git gc --prune=now` 压实对象库。哪些东西放在哪，见[产物与目录布局](#产物与目录布局)。

### graphs

```
usage: graphs list [--home <dir>]
usage: graphs register <file.yml> [--home <dir>] [--presets <dir>]
usage: graphs save --project <slug> --run <id> [--home <dir>] [--presets <dir>]
```

管 `<home>/graphs/` 下的图。删图就是删文件。

- `list`：列注册图和内置图。同一个名字在两处都有会各列一行，用来源标签区分。每行是 `name@version  来源  N 节点  [⏸门禁]  description`。节点数、门禁和 description 读的是图文件本身；`list` 不做完整校验，YAML 坏了的行会标出来。
- `register`：把一个图文件注册成能按名字引用的图。先过和运行时一样的静态校验；内置图的名字（`compose`、`dev-flow` 等）不能占用；同一个 id 同内容重复注册会跳过，内容不同会拒绝，提示你改版本号或者先删旧文件。通过后原样写到 `<home>/graphs/<名>@<版本>.yml`。注册以后 `--graph <名>` 就能用，resume 和 confirm 能自动找到，图库里能预览。
- `save`：把 run 当前的图修订存成命名图，校验和重名规则同 `register`。优先取当前修订的存档原文，没有存档时回退到现场构图采纳的制品或按当前图身份回查。拿不到原始图文本时诚实拒绝。网页 run 页的「沉淀入图库」按钮就是这个命令。

### models

```
usage: models [--runtime <dsh|codex|agy>] [--home <dir>]
```

列出你能用的全部型号，按 provider 分组，每行是 `<provider>/<型号>`，也就是 `--node-model` 要写的样子。会标出哪个是全局缺省、哪些支持图片输入。缺省列 dsh 运行时的目录；`--runtime codex` 列 Codex 的（`codex/<型号>`）；`--runtime agy` 列 Antigravity 的（`agy/<型号>`）：

```
deepseek-official
  deepseek-official/deepseek-flash      （全局缺省档）
  deepseek-official/deepseek-v4-pro
zai-coding-cn
  zai-coding-cn/glm-4.7
  zai-coding-cn/glm-4.7v                · vision
```

- 目录来自两处：orchestra-node profile 的 patch（`~/.dsh/profiles/orchestra-node/cordis.patch.yml` 里的 `llm-pi-ai`、`llm-deepseek`）和 dsh 包里内置的数据。在 dsh web 里配的第三方模型属于 web profile，这里看不到，`doctor` 会提醒。
- 全局缺省是同一个 patch 里的 `agent-default-model`；没写或者写坏了，就是 `deepseek-official/deepseek-flash`。
- `· vision` 只在明确声明了图片输入时才标，没声明的一律当纯文本。想让某个视觉型号被认出来，在 patch 里给它声明 `inputModalities` 或 `input`（和 dsh web 设置里是同一个字段）。
- `--runtime codex`：目录来自 `codex app-server` 的 `model/list`，由随包桥接去问（零模型调用，和节点真正启动时走同一条路）。没装 Codex 或 app-server 起不来时如实列空并说明原因，不会拿 dsh 的目录顶上；没登录照列，末尾加一行 `提示: codex 未登录（codex login）`；空目录意味着这时不能做型号覆盖，缺省档也钉不住（发起时有一句警告），节点会用 Codex 自己的缺省型号。
- `--runtime agy`：目录优先经随包 helper 与 `agy acp` 握手读取（零模型调用），不可达时回落解析 `agy models`。没装 `agy` 或均不可达时如实列空并说明原因；未登录时在末尾提示 `agy login`。

换模型的做法见[模型与凭据](#模型与凭据)。

### doctor

体检不执行 Git 提交，提交能力标为尚未验证。Windows 上还会显示真实图节点请求的全权限及写入工作区外文件的风险。

```
usage: doctor [--verify] [--fix] [--home <dir>]
```

检查节点运行时配好没有：dsh 这边逐项查，再依次报告 Codex 与 Antigravity 运行时的状态。装完先跑一次，几秒钟跑完，不花 token。dsh 这边查的是：找不找得到 dsh、版本是不是 0.2 以上（没装 dsh 但 Codex 或 Antigravity 可用是黄项——缺省运行时不可用，发起时加 `--runtime codex` 或 `--runtime agy`；三者都没有才是红项）；注册表先报一行随包几个 + 用户几个，再把 `<home>/presets/` 里和官方同名的副本逐个判身份——安装后没改过的报一行中性提示（已由随包接管，`presets install --reset-official` 可清理），改过的报 `! preset '<id>' 本地副本优先于随包版本（…）——要回到随包版本重跑 lura presets install --reset-official`；orchestra-node profile 的 patch 和全局缺省模型；模型目录；有没有互相矛盾的配置（0.1.x 时代留下的 settings、配在别的 profile 里的第三方模型）；凭据文件在不在；pi-ai 的数据源。有问题退出码 1。本机没装 dsh 时，dsh 侧那几项整段跳过，不算问题（`--fix` / `--verify` 同样跳过）——这时退出码只看其余运行时段和注册表对账。

- `--verify`：再跑一次 `dsh --dump-config`，核对上面那些模型配置真的被注进去了。
- `--fix`：把别的 profile（主要是 dsh web）里的 `llm-pi-ai` 配置抄进 orchestra-node 的 patch。provider 合并，同名的以源为准，Lura 自己有的保留，源里删掉的不跟着删；全局缺省只补空缺，不覆盖已有值。`presets install` 也会做同样的同步，所以在 dsh web 里改过模型配置以后，跑一次 `doctor --fix` 就行。
- Codex 段：Codex CLI 在不在 PATH、版本、随包桥接在不在、`codex login status` 过没过。没装 Codex 不算红项；登录态单独一行：`✓ codex 已登录`，或者 `! codex 未登录`（黄项，不是红项）——真要用 `--runtime codex` 发起前先 `codex login`。
- Antigravity 段：`agy` 在不在 PATH、版本、随包桥接在不在、`agy login --status` 过没过。没装 `agy` 不算红项；登录态单独一行：`✓ agy 已登录`，或者 `! agy 未登录`（黄项，不是红项）——真要用 `--runtime agy` 发起前先 `agy login`。

### web

```
usage: web [--port <n>] [--home <dir>] [--presets <dir>]
```

启动网页界面，默认端口 8787，只绑定 127.0.0.1。端口被占时不启动，直接报 `端口 8787 已被占用——换一个：--port <n>`。页面上的数据都是从事件日志算出来的，和 `status`、`report` 一致；发起、放行、恢复和取回交付等操作都调用相应的命令行命令。Ctrl-C 停掉 web 不影响正在跑的 run，重启以后接着看。界面说明见[Web 界面](#web-界面)。
