<!-- 生成自 docs/usage.md「命令参考」节（scripts/gen-skill-refs.mjs）——不要手改；改 usage.md 后运行 npm run skill:refs -->

## 命令参考

下面的 `usage:` 行和命令自己的帮助文本一致。`-v` 看版本，`-h` 看全部子命令，`<cmd> -h` 看单个命令，它们的退出码都是 0。不带参数、命令拼错或者缺必填参数时，会打印用法并以退出码 2 退出。

### init

```
usage: init <git-url|本地路径> [--name <slug>] [--home <dir>]
```

注册项目：把源仓库克隆成 `<home>/projects/<slug>/repo.git`（bare）。源可以是本地路径或 git URL（`https://`、`git@`、`ssh://`、`file://`），本地源必须已经是 git 仓库。`--name` 默认取路径或 URL 的最后一段，去掉 `.git`。

- 输出 `project:`、`repo:`、`base:` 三行，base 是这次交付的起点 commit。
- 源仓库有未提交的改动时会列出警告，这些改动不参与交付。
- 基座仓里的提交身份固定是 `dsh-orchestra <orchestra@local>`，不用你的全局 git 配置。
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
usage: presets install [--home <dir>] [--presets <src-dir>]
```

把随包 `presets/` 里的 12 个模板整个复制到 `<home>/presets/`，旧的先清掉，重复执行没问题。另外做两件事：

- 在 `$DSH_HOME/profiles/orchestra-node` 装 orchestra-node profile（用 pnpm link 到随包的插件，最多等 180 秒）。失败只是警告，退回黑盒模式。
- 把别的 dsh profile（比如 dsh web）里已经配好的模型配置，同步到这个 profile 的 `cordis.patch.yml`。旧版本留在 `<home>/dsh/settings.yaml` 里的全局配置会被一次性迁移过来，原文件改名成 `.migrated` 留着。模型和凭据见[模型与凭据](#模型与凭据)。

`--presets <src-dir>` 换一个安装源目录（默认是随包的 `presets/`）。输出 `installed:`、`presets:`、`model profile patch:`、`node profile:` 四行。

### run

```
usage: run --project <slug> --task <text> [--source <path>] [--graph <name|path>] [--base <ref>] [--budget <tokens>] [--fake] [--inject <node>=<mode>[,...]] [--node-model <node>=<model>[,...]] [--node-effort <node>=<off|high|max>[,...]] [--node-budget <node>=<tokens>[,...]] [--node-time <node>=<seconds>[,...]] [--jobs N] [--no-plugin] [--home <dir>] [--presets <dir>]
```

| 选项 | 说明 |
|---|---|
| `--project` / `--task` | 必填。task 是任务原文，原样发给每个节点。 |
| `--source` | 项目还没注册时，用这个本地路径顺手注册。 |
| `--graph` | 用哪张图，见下。不填就是现场构图（内置的 `compose`）。 |
| `--base` | 起点分支或 commit，默认 main，也可以写 `run/<id>/mainline`。解析结果会打在启动行里（`base: <ref>@<sha10>`）；镜像里没有 main 又没指定时报错。每次 run 启动前会先从源同步镜像，所以本地路径源直接写你当前的分支名，就能拿到最新的提交。基线 commit 记在 `run_started` 事件里，之后分支再动，不影响 resume 和 confirm。 |
| `--budget` | 正整数，单位 token。只是 composer 决定结构时的一个参考，运行时不会拿它卡任何节点。真正卡节点的是 preset 的预算，见[花费与预算](#花费与预算)。 |
| `--node-model` | 给单个节点换模型：`<节点>=<provider>/<型号>[,...]`，比如 `zai-coding-cn/glm-4.7`。型号必须在 `models` 列出来的目录里，不在会报「未知模型」并列出你能选的。没写的节点用它 preset 里的默认型号，preset 也没写就用全局缺省。还有一个限制：preset 声明了 `model_requires: [vision]` 的节点（比如 ux-eval），选的型号没有声明支持图片输入时，发起时就会拒绝。要用它，发起时得用 `--graph` 选定一张图；节点名不在图里会报错。覆盖会记进 `run_started`，resume 和 confirm 时自动沿用。 |
| `--node-effort` | 单个节点的思考深度：`<节点>=<off\|high\|max>[,...]`，默认 high。其余和 `--node-model` 一样。 |
| `--node-budget` | 单个节点的 token 上限：`<节点>=<正整数>[,...]`，替换 preset 里的 `budget.max_tokens`（用到 80% 时提醒收尾，到上限取消这个实例）。重试次数不归它管。其余和 `--node-model` 一样。 |
| `--node-time` | 单个节点的时限，单位秒：`<节点>=<正整数>[,...]`，替换 preset 里的 `budget.wall_clock_s`。任务难的时候可以单独放宽，比如 `dev=3600`。其余和 `--node-model` 一样。 |
| `--jobs` | 并发数，默认 `max(1, min(8, 总内存/2/300MB, CPU数-1))`。 |
| `--no-plugin` | 强制用黑盒模式，不用节点代理插件。 |
| `--presets` | preset 注册表目录，默认 `<home>/presets`。 |

`--graph` 的值如果是存在的文件路径，就按路径加载；否则当图名找，注册到 `<home>/graphs/` 的和内置图都在范围内。`dev-flow` 取最高的版本，`dev-flow@1.x` 取 1.x 里最高的，`dev-flow@1.0.0` 要精确对上。同一个名字在注册图和内置图里都有，会报歧义。想让自建的图能按名字引用，先 `graphs register`。

结束时打印终态、`mainline` 和 run id。`delivered` 退出 0，`failed` 退出 1，停在门禁（`awaiting-confirm`）也退出 0。

### resume

```
usage: resume --project <slug> --run <id> [--graph <name|path>] [--fake] [--jobs N] [--home <dir>] [--presets <dir>]
```

接着跑一个没结束的 run（中断、崩溃、断电之后）。用哪张图按这个顺序找：`--graph` 给的；现场构图那次采纳的图；run 日志里记的图 id，去注册图和内置图里找。所以注册过的自定义图不用重传；当时按临时路径加载、没注册的图，要重传 `--graph`，或者先 `graphs register`。

中断时还在跑的那些实例按崩溃处理：节点有崩溃重试额度就重试，没有就判失败。对已经结束的 run，`resume` 什么都不做，直接返回原来的终态。

### confirm

```
usage: confirm --project <slug> --run <id> [--abort] [--graph <name|path>] [--fake] [--jobs N] [--home <dir>] [--presets <dir>]
```

处理停在人工门禁的 run。不带参数是放行，接着往下跑；`--abort` 是放弃，run 的终态是 `aborted`（不算失败），退出码 0，后面的节点不再执行。对已经结束的 run 什么都不做。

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
<run-id>  <图>  <状态>  <完成>/<总数> inst  [⏸门禁待确认][⚠N 在跑未收敛]  「任务截断24字」
```

带 `--run`：每个实例一行（状态、第几次尝试、分支、用量），后面是 token 合计、路由记录、门禁记录和终态。例：

```
run rmtmgg0ou1kyp graph single@1.0.0 — delivered
  compose-1: succeeded (attempt 1) [run/rmtmgg0ou1kyp/compose-1]
  deliver-1: succeeded (attempt 1) [run/rmtmgg0ou1kyp/deliver-1]
terminal: delivered — 图 single@1.0.0 全部 1 个节点成功交付
mainline: refs/heads/run/rmtmgg0ou1kyp/mainline@ba16ec0f8b…
```

### report

```
usage: report --project <slug> --run <id> [--home <dir>]
```

打印一次 run 的报告，只读，不改任何状态。里面有：任务、图、状态、总时长；composer 选结构的记录；规格对账（需求节点把任务原文逐条对了一遍，列出它做的假设，需求节点一跑完就能看，发现理解偏了可以及时停）；解决思路（实现节点写了它怎么想的，还有它标出来的歧义解读和已知限制）；验证结论（每个验证节点的结论和原话，逐条验收的计数、失败明细、保留项和未验证项；带着保留项的 green 不等于全绿）；每个节点每次尝试的结果和制品；token 花费；失败的话还有归因和重跑建议，如果是 composer 选了单节点图之后失败的，会建议用 `--graph code-loop` 重跑。单独发的 `verify-single`，结论也在这里。run 没结束时提示可以 `resume`。

### fetch

```
usage: fetch --project <slug> --into <本地仓库路径> [--run <id>] [--home <dir>]
```

把 run 的 `mainline` 写成你仓库里的同名分支 `run/<id>/mainline`。只加这一条分支，你当前检出的分支和工作区都不动。同名分支已经存在、又指向别的 commit 时，会拒绝覆盖；确实不要旧的，用 `git branch -f run/<id>/mainline <sha>` 重置后再来。`--run` 默认取最近一次 delivered 的 run；没交付的 run 没有 mainline，所以只认 delivered。拿到分支之后怎么合，由你决定。

网页上「同步到本地」按钮就是这个命令。用本地路径注册的项目不用填路径；用 Git URL 注册的要填一次，界面会记住。

### merge

```
usage: merge --project <slug> --into <本地仓库路径> [--run <id>] [--branch main] [--home <dir>]
```

把 mainline 合进你的仓库。按仓库有没有远程分两种：

- 没有 `origin`：合入目标分支（默认 main，`--branch` 可改）。目标不是当前分支时会先 `git checkout` 过去，再用 `--no-ff` 合并，所以这个合并提交可以整体 `git revert -m 1`。目标分支不存在会报错。
- 有 `origin`：方向反过来。它检出 `run/<id>/mainline`，把本地 main 合进这条 run 分支（提交信息 `orchestra: merge main into run <id>`，不走网络），让你在 run 分支上测试。你的本地 main 不会被这个命令改写，之后它只通过远程 PR 合入后的 `git pull --ff-only` 更新。不然同一个合并会发生两次，SHA 不同，本地和远程的 main 必然分叉。测试通过后用 `pr` 推送开 PR。本地 main 落后 `origin/main` 时，会提示先 `git pull --ff-only`。没有 main 分支时跳过合并这一步，不挡路。
- 有 `origin`、但你明确写了 `--branch`：按第一种方式做，不过会警告，因为这样本地 main 和 `origin/main` 会分叉。想对齐回去用 `git fetch origin && git reset --hard origin/main`，先把未提交的改动处理掉。

三种情况相同的地方：工作区有未提交的改动挡住了 checkout，就停下并给提示，退出码 1；要合的内容已经在目标分支的历史里，什么都不做，退出码 0；冲突时 `git merge --abort` 回滚，停下来给出手工处理的提示，不会替你决定怎么解。

网页上的按钮也跟着分：没有 `origin` 时叫「合并进本地」，旁边的 `▾` 可以换目标分支；有 `origin` 时叫「检出测试分支」。

### pr

```
usage: pr --project <slug> [--into <本地仓库路径>] [--run <id>] [--base main] [--gh <path>] [--home <dir>]
```

把 run 分支推到远程并开 PR。按项目是怎么注册的分两种：

- 用 Git URL 注册的项目：镜像仓库的 origin 就是托管仓库，直接从镜像推（`git push origin run/<id>/mainline`），不需要本地副本，也不要传 `--into`，传了会被拒绝。推完用 `gh pr create --repo <owner/name> --base <main> --head run/<id>/mainline` 开 PR。
- 用本地路径注册的项目：先 fetch 到 `--into` 那个副本，再从副本 `git push origin`，在副本里 `gh pr create`。

只有这个命令会推远程。推之前先检查 `gh` 在不在，没有 `gh` 就不推也不开 PR，免得远程留一条没开 PR 的分支。没有 origin、推送失败、开 PR 失败（比如同一个 head 的 PR 已经存在）、镜像的 origin 不是 GitHub（自建 GitLab、`file://` 等），都会报错并给出等价的手工命令，退出码 1。推送前会先刷新对基线的视角；run 的基线落后于 `<base>` 时给警告但不拦，冲突留到 PR 里解决。`--base` 默认 main；`--gh` 指定 gh 的路径，也可以用环境变量 `DSH_ORCHESTRA_GH`。网页上「推送并开 PR」按钮就是这个命令。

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
- `save`：把一次现场构图的 run 采纳的那张图存成命名图，校验和重名规则同 `register`。不是现场构图的 run、或者还没采纳，都会拒绝。网页 run 页的「沉淀入图库」按钮就是这个命令。

### models

```
usage: models [--home <dir>]
```

列出你能用的全部型号，按 provider 分组，每行是 `<provider>/<型号>`，也就是 `--node-model` 要写的样子。会标出哪个是全局缺省、哪些支持图片输入：

```
deepseek-official
  deepseek-official/deepseek-v4-flash   （全局缺省档）
  deepseek-official/deepseek-v4-pro
zai-coding-cn
  zai-coding-cn/glm-4.7
  zai-coding-cn/glm-4.7v                · vision
```

- 目录来自两处：orchestra-node profile 的 patch（`~/.dsh/profiles/orchestra-node/cordis.patch.yml` 里的 `llm-pi-ai`、`llm-deepseek`）和 dsh 包里内置的数据。在 dsh web 里配的第三方模型属于 web profile，这里看不到，`doctor` 会提醒。
- 全局缺省是同一个 patch 里的 `agent-default-model`；没写或者写坏了，就是 `deepseek-official/deepseek-v4-flash`。
- `· vision` 只在明确声明了图片输入时才标，没声明的一律当纯文本。想让某个视觉型号被认出来，在 patch 里给它声明 `inputModalities` 或 `input`（和 dsh web 设置里是同一个字段）。

换模型的做法见[模型与凭据](#模型与凭据)。

### doctor

```
usage: doctor [--verify] [--fix] [--home <dir>]
```

检查 dsh 这边配好没有。装完先跑一次，几秒钟跑完，不花 token。查的是：找不找得到 dsh、版本是不是 0.2 以上；orchestra-node profile 的 patch 和全局缺省模型；模型目录；有没有互相矛盾的配置（0.1.x 时代留下的 settings、配在别的 profile 里的第三方模型）；凭据文件在不在；pi-ai 的数据源。有问题退出码 1。

- `--verify`：再跑一次 `dsh --dump-config`，核对上面那些模型配置真的被注进去了。
- `--fix`：把别的 profile（主要是 dsh web）里的 `llm-pi-ai` 配置抄进 orchestra-node 的 patch。provider 合并，同名的以源为准，orchestra 自己有的保留，源里删掉的不跟着删；全局缺省只补空缺，不覆盖已有值。`presets install` 也会做同样的同步，所以在 dsh web 里改过模型配置以后，跑一次 `doctor --fix` 就行。

### web

```
usage: web [--port <n>] [--home <dir>] [--presets <dir>]
```

启动网页界面，默认端口 8787，只绑定 127.0.0.1。页面上的数据都是从事件日志算出来的，和 `status`、`report` 一致；发起、放行、resume、同步到本地这些操作，底层是去调用同名的命令行命令。Ctrl-C 停掉 web 不影响正在跑的 run，重启以后接着看。界面说明见[Web 界面](#web-界面)。
