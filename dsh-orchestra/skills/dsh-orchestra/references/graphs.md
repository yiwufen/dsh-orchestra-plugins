<!-- 生成自 docs/usage.md「内置图 + 内置 preset 一览」节（scripts/gen-skill-refs.mjs）——不要手改；改 usage.md 后运行 npm run skill:refs -->

## 内置图

| 名字 | 版本 | 是什么 |
|---|---|---|
| `compose` | 1.0.0 | 不选图时自动走的那张：composer 先决定这次 run 用什么结构 |
| `code-loop` | 1.0.0 | 需求、实现、独立验证三个节点；验证不过，带着测试报告回去重修。日常写代码用它 |
| `code-single` | 1.0.0 | 一个节点（generalist）从头做到尾，产出 `patch`。改动小、范围明确时用 |
| `verify-single` | 1.0.0 | 一个节点（verifier），按任务里写的验收标准验证当前检出的代码，产出 `test-report`。结论只写进报告，要不要重修由你决定 |
| `dev-flow` | 1.3.0 | 需求、架构、并行编码、验证、部署五个节点；部署前有人工确认，并行结果合并冲突时转给 conflict-resolver。要先把接口定下来的大任务用它 |
| `ux-loop` | 1.0.0 | 改页面、模拟用户看效果，两个节点来回；同时把经验写进项目的 `.dsh/skills/` |

### code-loop@1.0.0 细读

```
requirement(req-analyst) → dev(implementer) ⇄ verify(tester)
                              ↑ verdict:red 反馈环(max 3，证据回带 test-report)
```

req-analyst 先把任务写成一份规格（`spec`），tester 拿它当验收依据。实现和验证来回：verify 判红时，把 test-report 带回给 dev 重修，最多 3 轮。中间没有人工确认，你审代码的时候就是取回的时候。

req-analyst 的规格里有「任务原文对账表」和「歧义假设」两节，`report` 里能看。tester 以你的任务原文为准，只有原文的要求没做到、交付和原文矛盾（包括悄悄缩小了范围）、验收不过，或者构建和已有测试跑不过，才判红。拿不准的写进 test-report 的保留项和未验证项，不判红。

重试：dev 崩溃重试 1 次，verify 崩溃重试 2 次。verify 多给一次，是因为验证节点更容易因为限流、断连这类原因崩，而这时 dev 的产出已经登记好了，多重试一次只多花一次 verify 的钱。

### dev-flow@1.3.0 细读

```
requirement(req-analyst) → architecture(arch) → coding(coder, fanout=工作包数) → testing(tester) → deploy(deployer)
                                                    ↑ verdict:red 反馈环(max 2) | conflict → resolve(conflict-resolver)
门禁：testing->deploy on manual-confirm
```

`coding` 按 `architecture` 产出的工作包清单（`work_packages`）拆成并行轨，每轨一个实例、一个分支，最后由流水线合并。`testing` 判红时把 test-report 带回给 `coding` 各轨修，最多 2 轮。并行轨合并冲突时转给 `resolve`（conflict-resolver）解决。部署前停下等 `confirm`。重试：`coding` 2 次（崩溃或契约问题），其余节点崩溃 1 次。

### ux-loop@1.0.0 细读（视觉迭代环）

```
dev(ux-dev) → ux(ux-eval)
   ↑ verdict:red 反馈环(max 3) · with 回带 screenshot + ux-report
```

两个节点来回，没有人工确认，取回的时候审页面和技能文件的改动。ux-eval 用能看图的模型，借助 mcp-playwright 在浏览器里操作、截图，产出 `ux-report.json`（green 或 red）和一组截图（`.dsh-outputs/screenshots/`，至少一张）。页面服务起不来这类情况算 blocked：节点以非零退出码结束并留下原因，不写成 red。

它还会把这次学到的、以后用得上的东西写进项目仓库的 `.dsh/skills/`，合并进已有的技能文件，不另起一篇流水账；没东西可写就不提交。这些文件取回、合进你的仓库以后，下一次 run 的所有节点都能看到。第一条技能建议你自己手写，比如「怎么构建并启动本项目的页面」，之后交给它维护。

### code-single@1.0.0 / verify-single@1.0.0 细读（原子图族）

```
code-single:   code(generalist) → patch
verify-single: verify(verifier) → test-report
```

这两个只有一个节点的图叫原子图。各一个节点，没有边，没有门禁，崩溃重试 1 次。`code-single` 由 generalist 产 `patch`；`verify-single` 由 verifier 产 `test-report`，验证时写的代码（`verify-code`）也一起收集，方便你复核。显式写 `--graph` 选它们，等于你已经决定不用 composer 先去判断，省掉这一步的时间和 token。`verify-single` 的结论不会触发任何路由，这张图没有 `failure_routes`：green 或 red 都只是报告里的事实，run 照样是 delivered。重修、放行还是再验一次，由你看报告决定。把它们和 `--base` 连起来用，见[拆成多次 run（原子图接力）](#拆成多次-run原子图接力)。

## 内置 preset 一览

| preset | 版本 | 干什么 | 吃进 / 产出 | 预算（时间 / token） |
|---|---|---|---|---|
| `req-analyst` | 1.2.0 | 需求分析师。通读工作区写出需求规格，验收标准是逐条可检查的清单，另附任务原文对账表和歧义假设两节 | 无 / `spec`（file） | 900s / 600k |
| `implementer` | 1.2.0 | 交付工程师。按规格实现，用 git 提交交付，附一份测试报告和思路说明（固定写「歧义解读」「已知限制」两节）；验证判红时按报告修 | `spec` / `patch`（git）+ test-report | 3600s / 60M，2 attempts |
| `arch` | 1.1.0 | 架构师。定下共享接口，拆工作包，并行分工就按它拆的来 | `spec` / `arch`（file） | 900s / 600k |
| `coder` | 2.1.0 | 编码工程师。按规格实现，git 提交交付，附一份自己跑的测试报告 | `spec`、`arch` / `patch`（git）+ test-report | 3600s / 60M，2 attempts |
| `tester` | 1.3.0 | 测试工程师，独立验证。以任务原文为准，按 spec 的验收清单逐条对验；构建或已有测试跑不过就判 red，其余疑点写进保留项和未验证项。项目里 `.dsh/skills/verify-*.md` 记着这个项目怎么验证，照着做，不重复踩坑；新发现的经验通过 test-report 的 notes 带回来，由你决定要不要写进技能文件 | `spec`、`patch` / `test-report` + `verify-code`（file） | 3600s / 60M |
| `conflict-resolver` | 1.0.0 | 冲突解决者。在冲突现场解决合并，提交剩下的分支 | `patch` / `patch`（git） | 1800s / 1M |
| `deployer` | 1.0.0 | 部署工程师。构建、打包、写部署记录；test-report 不是 green 就不部署 | `patch`、`test-report` / `deploy-record`（file） | 1800s / 1M |
| `composer` | 1.0.0 | 读任务，决定这次 run 的结构，产出图和决策记录 | 无 / `graph`、`routing-decision`（file） | 1800s / 1M |
| `generalist` | 1.0.0 | 通用交付工程师。单节点图里从头做到尾 | 无 / `patch`（git） | 1800s / 1.2M |
| `verifier` | 1.0.0 | 独立验证者。按任务里写的验收标准验证当前检出的代码。和 tester 的区别：tester 读 spec（在图里），verifier 读任务书（单独发） | 无 / `test-report` + `verify-code`（file） | 3600s / 60M |
| `ux-dev` | 1.0.0 | 前端开发。按视觉验收报告改页面 | 无 / `page`（git） | 3600s / 60M |
| `ux-eval` | 1.1.0 | 视觉验收，要用能看图的模型。在浏览器里模拟用户操作、截图验收；`.dsh/skills/` 只由它写 | `page` / `page`（git）+ `ux-report`、`screenshot`（目录） | 1800s / 60M |

所有 preset 都要求 dsh 在 PATH 里。

token 怎么计：没命中缓存的输入、输出、缓存写全算，缓存读只算十分之一，因为它便宜得多。`status`、`report` 和网页上显示的用量都是这个算法，分项里缓存读一栏仍是原始读数。

## 花费与预算

一次 run 花多少，取决于任务大小和用哪张图。两个实测的例子，都用 flash 档模型：

- `code-loop`（试点版，需求、实现、验证三个节点）：给 `status` 加一个 `--json` 旗标并补测试，12 分钟，16 万 token。
- `dev-flow`：实现一个计算器模块（`calc.py`，带 141 行测试），6 分钟，78 万 token。

这是 2026 年 9 月和 11 月的数字，之后 preset 改过，只当量级参考。

真正会卡住 run 的上限只有节点这一级。每个 preset 自带预算，比如 implementer 是 3600 秒、6000 万 token（全表见[内置 preset 一览](#内置-preset-一览)）。增强模式下 token 用到 80% 会提醒节点收尾，到上限就取消这个实例；黑盒模式只看时间。想给某个节点单独放宽或收紧，选一张具体的图，用 `--node-budget` 或 `--node-time`，网页上是在发起表单的图配置面板里改。

发起时的 `--budget`（网页「高级」里，默认 0.8M）不是上限，只是交给 composer 的一个参考数字，运行时不拿它卡任何东西。
