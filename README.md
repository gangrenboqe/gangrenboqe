<!-- English summary · added 2026-11-07 · full Chinese version preserved unchanged below -->

# Hi, I'm Xie Yizhu

> **AI handles implementation. I define the problem, set the acceptance criteria, and decide whether the result is right.**
> This is my main way of building things, not a footnote.

**One rule behind everything here:** before anything is delivered, prove that a machine can read it and run it.

## In 60 seconds

| | |
|---|---|
| **How I work** | I define what "done" means, AI generates the implementation, and I independently verify the result — including finding where the implementation got it wrong. |
| **What I care about** | Whether the result is *actually* right, not whether it looks right. |
| **Evidence** | Every repository below carries real, reproducible numbers. Where something was not measured, I say so. |

**One concrete example.** For a Chinese local-retrieval tool, the default full-text tokenizer could not split Chinese words at all. I set the acceptance criterion first — labeled queries must retrieve the right document in the top three — then verified the result against that criterion instead of trusting "it runs". That is the work I do: making "is it actually right?" something you can answer rather than guess.

**Three rules I keep**
1. Never present an inference as a measurement.
2. The author never reviews their own work — a separate independent check reruns everything. Results are graded: passed / partially verified / cannot be independently verified. The last one is never guessed.
3. A read-only inspection tool must never modify what it inspects.

**Public recognition (all verifiable):** Agensi — inbound collaboration invitation (Nov 2026) · a leading AI Agent company's assessment, practical round passed (under NDA) · 2 issue reports and a fix PR to **inspect_ai**, the official evaluation framework of the UK AI Safety Institute (#7188 / #7189 / #7313) · CMMLU (67 subjects, 11,582 questions) implemented as an Inspect task; registration submitted to the official Inspect Evals directory (#3009) · accepted contribution to **Shoal**, an open research platform for the Millennium Prize problems · MCP server listed in the official MCP Registry · 22 fix PRs submitted to official repos of 14 organisations — OpenAI, Anthropic, Google, Apple, Intel, IBM, Hugging Face, DeepSeek, Alibaba Qwen, Shanghai AI Lab, AWS, ByteDance, Moonshot AI, NVIDIA — plus PyPA setuptools (Dec 2026; 38 PRs in total, 29 open) · fix PRs to Julia, pandas, setuptools, NetworkX, Aider, PyTorch Lightning.

**Start here**: `personal-ai` (main project) · `quant-workbench` (new: 133 tests, 295 backtests on 5 A-share tickers / 501 trading days) · `cmmlu-inspect` (new: CMMLU, 67 subjects / 11,582 questions, as an Inspect task) · `lbm-probe` (can I judge whether a result is right?) · `pdf-delivery-audit` (where my delivery standard came from). Main repositories are listed below.

**License note (2026-11)**: from 2026-11-13 onward, these repositories are licensed under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) — free to read, run and learn from, **not for commercial use**. Earlier versions were released under the MIT License.

---

<!-- 以下为完整中文版，一字未删 / Full Chinese version below, unchanged -->

# 你好

> **AI 编程是我的主要工作方式。** 下面这些项目的代码由 AI 生成 —— 这是我的主要交付方式，不是补充说明。
> 我负责的是：把问题定义清楚、把验收标准定死、判断结果对不对，以及**找出 AI 哪里做错了**。

> **任何东西交出去之前，先证明"机器能读、机器能跑"。**

这是我做所有事情的一条标准。它不是口号 —— 下面每个项目都在证明它。

最后更新：2026-12-17

**许可证说明（2026-11）**：自 2026-11-13 起的版本改用 [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) —— 可读、可跑、可学，**不得用于商业目的**；此前发布的版本为 MIT。

## 如果你只有 2 分钟

时间紧，按这个顺序看：

1. **`quant-workbench`**（2026.12 新增）— 本地量化研究工作台：行情质量校验、三策略回测引擎、11 项绩效指标、防未来数据泄漏；133 项自动化测试接入 Windows / Linux 双平台 CI；在 5 个 A 股标的、501 个交易日上完成 295 次真实行情回测。
2. **`cmmlu-inspect`**（2026.12 新增）— 把中文多任务基准 CMMLU（67 学科 11582 题）实现为 Inspect 评测任务，已向官方评测目录提交收录申请（#3009），附 5 份运行日志。
3. **`personal-ai`** — 主项目。跑在自己电脑上的 AI 入口：对话与待办全部存在本地，模型供应商可替换。
4. **`lbm-probe`** — CFD 数值实验：在普通 CPU 上复现圆柱绕流，与权威基准逐项对照，Cd 与 St 最好档误差 0.06% / 0.02%（已封存，结果可查证）。
5. **`pdf-delivery-audit`** — 最小但最直接。我所有交付标准的起点（就是上面那条标准的来历）。

其余按需看：`three-body-trust-horizon`（三体可信时界）、`math-kit`、`quant-metrics`、`ai-toolkit` 等。

## 我在 AI 编程里实际做的事

**我的价值不在实现动作本身。** 我在这套方式里真正在做的，是四件 AI 替不了的事：

| 我做的 | 具体是什么 | 真实例子 |
|---|---|---|
| **定义问题** | 把"我想验证什么"变成"什么算通过" | 圆柱绕流那个项目，我不是要"算个数"，是要**知道它凭什么可信** —— 于是有了「质量守恒 → 稳态判据 → 才准报数」三道门禁 |
| **定验收标准** | 先写死判据，再让 AI 写实现 | 基准值必须来自权威文献，不许 AI 自己编；查不到就写"查不到"，不许填一个像样的数 |
| **判断对错** | 拿到结果先问"凭什么信" | AI 报"Cl 偏差是网格问题"，我去查发现那组实验**分辨率和黏性是耦合的、分不开** → 结论要降级 |
| **找出 AI 的错** | 不采信 AI 的自评，全部自己重跑 | 见下 |

**我至今最看重的三条规矩**，都是从 AI 身上踩出来的：

- **不把推测说成实测。** 凡未实测的，文档里一律明确标注。
  比如提示词评测跑的是离线模拟后端，**我会写清楚"这不是真实模型成绩"**。
- **作者不做自己的验收者。** 改动交另一个 AI 独立复核，不采信被审方的说法、全部自己重跑一遍；
  结论分三档 —— 通过 / 部分实证 / 无法独立复核，**最后一档不许编**。
- **只读的体检工具绝不擅自修改。** 机器巡检只报不改，
  而且有一条自动检查盯着：源码里出现"删除""停止服务"，测试立刻失败。

**这套机制抓出过的真问题**（都是 AI 写的、我验收时发现的）：
一处"真实但读者点不开证据"的表述被判轻度夸大 · 四处隐私漏网（其中一处是此前扫描漏掉的）·
一条恒定偏差 7.6% 查出来是**判据取法**的问题 · 一个"解体时间"口径被自己的实验推翻 ·
两处生成器把某一次的数字写死、换个配置重跑就会开始说假话。

## 这条标准是怎么来的

有一次我把简历导成 PDF，页面上排版整齐、字体清晰，看着完全正常。
我**让程序去读它**，发现：**里面一个可提取的字符都没有** —— 它是一张图，不是文字。
招聘系统（ATS，简历自动解析系统）读它，等于读一张白纸。

代价不是"有点遗憾"，是**不可逆的投递窗口**丢掉了。

从那以后我给自己定了这条标准，并**把它变成了一条能自动跑的检查**：
**发任何东西之前，先按"对方系统"的方式验一遍。**

## 外部认可（公开可查）

### 技术外部认证

- **2026.11**　海外 AI 技能平台 **Agensi** 主动邮件邀请 Personal AI 上架合作（非本人投递）
- **2026.11**　头部 AI Agent 企业专项评估，实践环节通过（细节受保密协议约束）
- **2026.12**　向**英国 AI 安全研究所官方评测框架 inspect_ai** 提交 2 个平台级缺陷报告（#7188 / #7189）与 1 个缺陷修复 PR（#7313）；维护者复现该缺陷、验证改动有效，评审记录可查
- **2026.12**　向 **Inspect Evals 官方评测目录** 提交中文多任务基准 CMMLU（67 学科 11582 题）任务的收录申请（#3009），附任务源码、申请记录与 5 份运行日志
- **2026.12**　参与**千禧年大奖难题官方协作平台 Shoal**，1 条提交经平台机器验证合入主干，贡献记录可查
- **2026.12**　自建 MCP 服务器被 **MCP 官方注册表** 收录；配套 Python 工具包发布 v0.1.0 Release
- **2026.12**　向 **Julia**（#65699，3 项 CI 通过）、**pandas**（#73088，含回归测试）、**setuptools**（#5408）、**NetworkX**（#9119，30 项 CI 通过）、**Aider**（#6116，CLA 已签）、**PyTorch Lightning**（#22352，机器人评审 APPROVED）提交修复 PR

### 全球主流 AI 科技大厂官方开源项目参与（14 家机构 · 22 项 PR 已提交）

- **Anthropic**（Claude 官方 Agent SDK）#1665 / #1666：子进程 PID 与进程句柄公开接口 · 会话记录缺末尾换行导致粘连的修复
- **OpenAI**（ChatGPT 官方 Cookbook）#3474 / #3475：4 个向量数据库教程 Notebook 迁至 1.x 客户端（改 21 个代码单元）· 修复失效链接
- **谷歌**（Gemini 官方命令行工具）#30879 / #30881 / #30882：截断判断误判 · 补丁统计漏计 ++/-- 行 · /rewind 回滚 CRLF 换行文件修复
- **苹果**（SwiftNIO 官方网络库）#3829：出站 HTTP 校验安全加固（空方法名 / 空 URI / 空 Header 名 / 非法状态码范围）+ 边界测试
- **英特尔**（ScalableVectorSearch 官方向量检索库）#533 / #534：float16 向量读取支持 + 往返测试 · 工作线程异常回传
- **Hugging Face**（官方评测库 lighteval）#1600：仅桶名 S3 路径导致评测结果日志崩溃的修复 + 测试
- **DeepSeek**（官方 DeepGEMM 高性能算子库）#574：einsum 输出张量形状校验，阻止形状不符时静默越界写入
- **上海人工智能实验室**（官方 LMDeploy / XTuner）#5345 / #5347 / #2485：停止词合并 · 标量 stop 规范化 · PassK 优势估计器数值错误修复
- **阿里通义**（官方编程助手 qwen-code）#21033：用户白名单文件不可读时拒绝覆盖 + 原子写入（安全加固）
- **IBM**（官方开源 MCP 网关 ContextForge）#7957：资源列表查询延迟加载正文列
- **AWS**（官方 jsii-compiler）#3571：修复 file: 本地依赖版本校验恒失败的问题（改用解析后的版本范围比较）
- **字节跳动**（官方 trae-agent）#632：空或非映射的 YAML 配置改为抛 ConfigError 并补测试
- **月之暗面**（开源 checkpoint-engine）#126：畸形 dtype / shape 元数据改为返回 422 而不是 500
- **NVIDIA**（开源 NodeWright）#1164：NodeWright 名称长度超限时在准入校验拒绝
- **PyPA**（官方 setuptools）#5409：移除 FUNDING.yml 中已重定向到销售演示页的 Tidelift 资助链接

> 以上外部记录均为已提交 / 已申请状态，是否合入以各自链接为准；未写 merged 的均未合入。累计已提交 PR 38 条（29 条在审 / 9 条已关闭）。

## 我做了什么

| 项目 | 类型 | 解决的问题 |
|---|---|---|
| [quant-workbench](https://github.com/gangrenboqe/quant-workbench) | 量化研究 | 行情质量校验 · 三策略回测引擎 · 11 项绩效指标 · 防未来数据泄漏；133 项自动化测试在 Windows / Linux 双平台 CI 运行；5 个 A 股标的、501 个交易日、295 次真实行情回测 |
| [cmmlu-inspect](https://github.com/gangrenboqe/cmmlu-inspect) | 评测 | 将中文多任务基准 CMMLU（67 学科 11582 题）实现为 Inspect 评测任务，向 Inspect Evals 官方评测目录提交收录申请（#3009），附 5 份运行日志 |
| [math-kit](https://github.com/gangrenboqe/math-kit) | 工具 | 零第三方依赖的数学工具箱：Kahan 求和、稳定 softmax、Welford 方差、高斯消元、Simpson 积分；21 条 pytest，GitHub Actions 3.11/3.12/3.13 |
| [lbm-probe](https://github.com/gangrenboqe/lbm-probe) | 研究 | 圆柱绕流数值实验：Cd / St / Cl 对照权威基准（Schäfer–Turek 1996），最好档 Cd 均值误差 0.06%、St 误差 0.02%；唯一未解决的 Cl 偏差与完整排查过程同样写进 README |
| [personal-ai](https://github.com/gangrenboqe/personal-ai) | 主项目 | 跑在自己电脑上的 AI 入口：对话与待办全部存在本地，模型供应商可替换 |
| [three-body-trust-horizon](https://github.com/gangrenboqe/three-body-trust-horizon) | 研究 | 三体混沌轨道的可信时界测定：辛积分器 + 轨道系综，把"轨道跑到第几步就不能信了"从手工估计变成实测 |
| [pdf-delivery-audit](https://github.com/gangrenboqe/pdf-delivery-audit) | 工具 | 交付前的 PDF 体检：页数、文字层可提取性、关键字段，不合格就拦住 |
| [ai-toolkit](https://github.com/gangrenboqe/ai-toolkit) | 工具 / 能力件 | 三合一：AI 功能能不能被客观判对（工具调用 / 本地检索 / 提示词 A/B）、出问题时先看清（调用观测 / 日志体检 / Windows 机器巡检）、AI 资讯采集 + Windows 计划任务。**子项目列表由脚本自动发现，往里加新项目不用改 CI** |

> **合并说明（2026-12-10）**：`ai-capability-kit`、`ai-daily-collector`、`delivery-observability-tools`
> 三个仓合并为 [`ai-toolkit`](https://github.com/gangrenboqe/ai-toolkit)。三个旧仓**不删除、不 archive**，
> 保留提交历史与外链，README 改为指向新仓的指针。


**工具 / 能力件**：全部零第三方依赖，全部有自动化测试，全部跑在真实数据上。
README 里每一个数字都可以克隆下来自己复算。

**两个研究项目**（lbm-probe / three-body-trust-horizon）：跑真实数值实验、对照权威基准；
**测错的口径会被修正，修正过程写进 README** ——
包括一条恒定偏差 7.6% 最后被查回 0.02% 的完整过程，和一个"已被自己的实验推翻"的旧口径。
**这两个项目最能说明我在 AI 编程里的角色**：AI 负责实现和跑批，
而**判据怎么定、哪个数可疑、结论能不能这么下**——都是我的活。

## 我的方法是怎么一版版改出来的

我更愿意把这块当成正文。它比项目列表更能说明我怎么工作 ——
**下面每一版，都是被一次真实的失败推着改的，不是规划出来的。**

| 版本 | 触发事件（真实失败） | 固化成什么规矩 |
|---|---|---|
| **v1 · 早期方式** | 交出去的东西"人眼看着对"但机器读不出 | 此时还没有规矩 |
| **v2 · AI 协同**（10-08 起） | ① 简历 PDF 人眼正常、机器 0 字符可读<br>② CI 在 Windows 全红，我第一反应是怪环境 | 「看着对 ≠ 能用」→ 交付前必须验证对方系统能读<br>「不再凭感觉归因」→ 先实测再下结论 |
| **v3 · 写的人不审自己**（10-11 起） | 我自己验自己的活，把"本机缓存凭据无权"误判成"所有令牌都无权" | **作者不做自己的验收者** → 交另一个 AI 独立复核 |
| **v4 · 自动回归**（10-14 已完成） | 改一次提示词还得手动跑评测，才知道变好还是变差 | 评测集挂进 CI：**push / PR / 每周一自动跑，成绩差于基线就直接亮红灯**；基线只能显式更新，不会被自动抬高而失效 |

**v1 到 v2 这一跳，是我这套工作方式的起点。** 早期方式让我踩了"人眼看着对、机器读不出"的坑；
换成 AI 编程之后，同样的坑不会再白踩第二次 —— 因为**判断标准可以先写死，再让 AI 照着做**。

**v3 那条值得多说一句。** 我当时的错误有两类：一是判断错，二是**用错了验证方法** ——
我查了 API 的权限字段，四枚令牌都显示可写就以为能推，但那个字段表示的是"账号对仓库的权限"，不是"令牌的权限"，owner 查自己的仓库永远是 true。

根因不是技术，是**我自己验我自己的活**。所以现在的规矩是：

> **作者不做自己的验收者。** 复核方不采信被审方的说法，全部自己重跑一遍；
> 结论分三档 —— 通过 / 部分实证 / 无法独立复核，**最后一档不许编**。

**v4 已经落地了。** 现在改一次提示词，不用我记得去跑——CI 会自己跑，
成绩掉下去就亮红灯，还会告诉我具体是哪几条用例退回去了。
这一步的意义不只是省事：**它把"持续演进"从靠自律，变成了靠机制。**

## 关于协作方式（我不含糊这一条）

这些项目的**代码由 AI 编程助手生成**，我只做上面那四件事。

真正稀缺的从来不是实现这个动作，
而是**定义问题、设定标准、识别出"这看着对其实不对"**。这三件事我是实的。

## 现在在找什么

**AI 应用 / Agent（智能体）/ 大模型应用**方向的机会 —— 这是我现在的重点。
次线是智能汽车 AI、AI 平台、AI Infra（推理基础设施）。

**我的日常交付方式就是 AI 编程 + 独立验收**：给 AI 一个可验证的目标，让它实现，
再用另一双眼睛把它验一遍。**我找的岗位，也是希望用这套方式干活的那种。**
