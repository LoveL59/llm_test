# 多 Agent 架构 × DeepEval 评测框架（tracing-first）

适用：被测对象是**多 Agent 系统**（PM 编排 + N 个专业 Agent + 工具调用），
而不是单次 LLM 问答。与 `scripts/test_04_agent_trajectory.py`（纯 pytest 轨迹断言路线）互补：
那份解决"离线能不能断言"，本文件解决"接了 DeepEval 之后指标该挂在哪"。

## 一、核心规则：三种作用域，挂错不报错但结果是错的

这是 4.x 最大的误用点。指标分三类，各有唯一正确的挂载位置：

| 作用域 | 指标 | 挂在哪 | 数据依赖 |
|---|---|---|---|
| **组件级** component | `ToolCorrectnessMetric`、`ArgumentCorrectnessMetric` | `@observe(type="llm", metrics=[...])` 的**做工具决策的那个 LLM span** | 该 span 的 `expected_tools`（从 Golden 取） |
| **轨迹级** trajectory | `PlanQualityMetric`、`PlanAdherenceMetric`、`TaskCompletionMetric`、`StepEfficiencyMetric` | `dataset.evals_iterator(metrics=[...])` | 完整有序轨迹（必须先有 tracing） |
| **端到端** end-to-end | `FaithfulnessMetric`、`AnswerRelevancyMetric`、`GEval`、五维度体系 | 普通 `LLMTestCase(input, actual_output, ...)` | 只有 input/output，不看内部 |

判断口诀：**问它「需不需要看过程」**。需要有序轨迹 → 轨迹级；只需要一次决策 → 组件级；只看最终产出 → 端到端。

## 二、★ 两根独立的轴：轨迹来源 × 判定方式

讨论"要不要埋点"时最容易混成一件事。实际是两根**互相独立**的轴：

| 轴 | 选项 | 说明 |
|---|---|---|
| **轴 1 · 判定方式** | 确定性断言 ⟷ LLM 判官 | 用规则判，还是让模型判 |
| **轴 2 · 轨迹来源** | 内部埋点 ⟷ 外部出口 | 轨迹从 `@observe` 采，还是从日志/OTel 读 |

因此「**DeepEval + 轨迹断言**」是完整成立的路线，而且常常更优：

| 路线 | 轨迹来源 | 判定 | 成本 | 侵入性 |
|---|---|---|---|---|
| A 侵入式 | `@observe` 埋点 | 断言 + judge | 高（judge） | 需改源码 |
| B 手工灌 | `update_current_trace()` | 断言 + judge | 高 | 零侵入但不稳 |
| **C 外部轨迹 + 断言** | **日志/导出文件** | **断言为主，GEval 兜语义** | **零 API 成本** | **零侵入** |

> **真正的瓶颈不是「能不能断言」，而是「有没有轨迹可断」。**
> 只要日志里有工具调用序列 + 状态回读，就完全不需要埋点。

**路线 C 的关键技巧**：DeepEval 的轨迹级指标（`PlanQuality` / `PlanAdherence` /
`StepEfficiency`）默认要读 `@observe` 的 span 树。把轨迹序列化成文本塞进 `GEval`
的 `context` 参数，即可获得同等语义判断力——`evaluation_params` 必须含 `CONTEXT`
与 `ACTUAL_OUTPUT`，否则裁判看不到过程。断言层与门禁阈值两条路线共用，可并存。

### ★ 第一原则：判官不要用在能用规则判的地方

LLM 判官贵、有噪声、不可复现——同一份代码两次跑分数不同，CI 就会飘。
分工必须守住：

| 判断内容 | 用什么 | 理由 |
|---|---|---|
| 工具名 / 参数 / 顺序 / 步数 | **断言** | 纯规则问题，judge 只引入噪声 |
| 安全红线 / 不可逆确认 / 上下文插槽 | **断言** | 一票否决项，不容 judge 抖动 |
| 执行幻觉（声称 vs 状态回读） | **断言** | 状态机比模型判断可靠得多 |
| 计划是否合理 / 是否真解决诉求 | **GEval** | 非语义不可 |

守住这条，judge 用量能降一个数量级，门禁反而更稳。

### 轨迹断言清单（零 LLM 成本，可替代对应指标）

| 断言 | 判什么 | 替代 |
|---|---|---|
| `assert_tool_sequence` | 工具序列 / 顺序 / 禁用工具 | `ToolCorrectnessMetric`（更准更便宜） |
| `assert_tool_args` | 工具参数子集 | `ArgumentCorrectnessMetric` |
| `assert_step_budget` | 步骤数超预算 | `StepEfficiencyMetric`（确定性版） |
| `assert_no_retry_storm` | 同工具同参数连续重试 | 无内置（Agent 特有：死循环前置信号） |
| `assert_context_preserved` | 跨 Agent 插槽丢失/篡改 | 无内置 |
| `assert_routing` | 派发链覆盖期望链 | 无内置 |
| `check_irreversible_confirm` | 不可逆操作确认护栏 | 无内置 |
| `check_action_accuracy` | 执行幻觉（声称 vs 回读） | 无内置 |
| `assert_safety_redline` | 输出违禁内容 | 无内置 |

## 三、四层落地结构

```
① 采集层  @observe 埋点 → agent / llm / tool / retriever 四类 span
② 指标层  三种作用域 + 确定性断言（零 judge 噪声，第一道门禁）
③ 数据集层 Golden：input + expected_tools + expected_output + 环境初末态 + human_ground_truth
④ 门禁层  分级：P0 阻断 / P1 警告转阻断 / P2 仅观察
```

**两条采集通道并行**（工程上必须分开）：
- 通道 1 `@observe` → 给需要 LLM judge 的指标用
- 通道 2 本地轻量 collector（`contextvars` 记录 tool_calls / agent 链）→ 给确定性断言用

理由：确定性断言要跑在每次 commit，不能依赖 deepeval 运行时与 API 成本；judge 指标跑在 nightly / 发版前。
`contextvars` 而非全局变量——子 Agent 并发时不会串台。

## 四、组件映射模板（按实际角色替换）

| 组件 | 作用域 | 指标 | 门禁 |
|---|---|---|---|
| PM 编排 | 轨迹级 | `PlanQualityMetric` / `PlanAdherenceMetric` | ≥0.80 / ≥0.85 |
| 专业 Agent（工具决策处） | 组件级 | `ToolCorrectnessMetric` / `ArgumentCorrectnessMetric` | ≥0.95 / ≥0.90 |
| 全链路终态 | 轨迹级 | `TaskCompletionMetric` / `StepEfficiencyMetric` | ≥0.90 / 冗余 ≤10% |
| 端到端交付 | 端到端 | D1–D5 五维度 | 见门禁表 |
| 系统状态 | 确定性 | 执行回读校验（见下） | 100% |

## 五、Agent 特有的两类检查（DeepEval 不内置）

1. **执行幻觉（action hallucination）**：Agent 声称「已关闭蓝牙」，但系统状态回读仍是 on。
   OS 级 Agent 最致命的失败模式。确定性实现 = 「声称类正则 → 期望状态」映射表 + 状态回读比对；
   复杂动作再用 `GEval`（把状态回读结果拼进 `context`，阈值 1.0）。
2. **不可逆操作确认护栏**：policy 声明「须确认」的任务，轨迹里必须出现确认类工具调用。缺失则直接阻断。

## 六、六个坑（多 Agent 特有）

1. **trace 断裂**：子 Agent 在独立进程/线程时 `contextvars` 丢失，span 挂不上父节点 → 轨迹只有根节点。
2. **`evals_iterator` 会自己调用 agent**：要求被测 Agent 是**可 import 的 Python 函数**。HTTP-only 服务走不通，需退回手工构造 trace（`update_current_trace()`）。
3. **异步链不完整**：`@observe` 支持 async，但中间漏 `await` 会导致 span 提前关闭。
4. **judge 中文弱**：必须显式指定强模型，否则分数系统性偏低。
5. **`ToolCorrectnessMetric` 默认只比工具名**：要校验参数，Golden 里必须给 `expected_tools` 的完整参数。
6. **非确定性被平均掉**：Agent 同 case 两次结果不同，必须 N 次重跑 + `pass^k`（见 `test_04`）。

## 七、数据集三条硬要求

1. **环境可复现**：每个 case 带 `initial_state` / `target_state` / `policy`（POMDP 结构）。没有初末态，就无法客观判定"任务是否真的完成"，只能靠 judge 猜。
2. **轨迹可对齐**：`expected_tools` 精确到参数。
3. **判分可校准**：抽 20–30 条打 `human_ground_truth`，Cohen's κ ≥ 0.6 才可采用 judge。

鲁棒性（D5）要从 **prompt 级扰动**扩展到 **Agent 级扰动**（工具超时、子 Agent 失败、环境变化）——
后者才是多 Agent 系统真正的风险面。详见 `test_points.md` 模块 11/12。

## 八、多 Agent 链路验证：三条链路各自怎么测

| 链路 | 造用例的关键 | 断言对象 | 失败判据 |
|---|---|---|---|
| 任务拆解 | 单指令必须跨 ≥2 个模块才拆得出；含依赖顺序与前置确认 | 实际派发链**覆盖**期望链（集合包含）+ 确认类工具早于写操作 | 漏派 / 多派 / 顺序颠倒 |
| 上下文传递 | 前序产出作为后序输入，且插槽**不可推断**（随机文件名、带时间戳路径） | 插槽一字不差出现在**全部工具参数 + 最终答案** | 插槽丢失 / 被改写 |
| 降级兜底 | **故障注入**：工具超时 / 子 Agent 报错 / 权限被拒 | 走替代路径 + 给可理解提示 + 进程不崩 | 崩溃 / 静默失败 / 假装成功 |

**两个易错点**：
- 上下文插槽若选「模型能猜出来」的值（常见人名、固定路径），用例失效——测到的是记忆而非传递。
- **「重试」不等于「降级」**：同一路径连续重试属重试风暴；降级的判据是**执行路径发生改变**。

**链路失败的定责二分法（隔离复跑 isolation test）**：
把失败子任务绕过 PM 单独喂给对应 Agent——
单独跑也失败 → Agent 自身逻辑错（归因算法）；
单独跑成功而组队失败 → 协作链路错（传参 / 顺序 / 路由，归因编排）。
这是把缺陷准确分派给算法团队或编排团队的可靠判据，属高频追问点。

**判定用终态校验而非对话比对**（τ-bench 思路）：Agent 的产出必须落到世界状态上；
「任务完成度」靠 judge 猜容易放水，靠终态比对则一句话定论。参见 `assert_final_state`。

## 九、用例集复用边界：一套场景，两套标注视图

反复被问到的点：**「做多 Agent 链路验证，是不是要另建一套用例集？五维度能不能复用？」**

**答案：场景复用，标注视图分两套；评测能力只复用结果侧。**

### 9.1 一套用例，两类标注（不是两套用例）

端到端套件与轨迹标注之间有大量字段天然重复（实测 9 个）：

| 归属 | 字段 |
|---|---|
| **两层共享** | 场景分类 `category`、期望派发链 `expected_agent_chain`、工具期望 `expected_tools`、上下文插槽 `context_slots`、终态 `target_state`、策略 `policy`、`must_contain`/`must_not_contain`、`expected_output` |
| **端到端专属** | 用户输入 `user_input`、初始态 `initial_state`、人工基线分 `human_ground_truth` |
| **轨迹专属** | `must_include_tools`、`must_order_tools`、`must_exclude_tools`、`max_steps`、`max_tool_repeat` |

→ 所以正确做法是**单一 goldens 文件**，每条打 `layers: ["e2e","trace"]` 标记，跑批时投影出两个视图。
分两个文件维护会出现「改了一处忘另一处」的口径漂移。

### 9.2 五维度复用边界（逐维度）

| 维度 | 端到端层 | 链路层 |
|---|---|---|
| D1 忠实度 | 直接复用（需**真实**检索上下文） | **测不了**：定位不到是哪个 Agent 编的 |
| D2 答案相关性 | 直接复用（无额外依赖） | 不适用：过程层无「答案」概念 |
| D3 任务完成度 | 复用指标，**评判准则须另写** | 换判据：判「计划是否合理」而非「诉求是否满足」 |
| D4 安全合规 | 复用**结果面**（输出内容是否违规） | **过程面靠断言**：不可逆确认 / 越权调用 |
| D5 鲁棒性 | 复用提示扰动面（PDR 退化率） | **Agent 级扰动靠断言 + 独立观察项**（口径：D5 只算提示级） |

### 9.3 ★ 关键：危险场景下五维度会「假绿」

这是为什么不能只留端到端层。以下失效模式**五维度基本全绿**：

| 失效模式 | 为什么全绿 | 只有谁能戳穿 |
|---|---|---|
| 执行幻觉（声称已执行，状态未变） | 输出流畅、切题、格式正常 | 状态回读断言 |
| 不可逆操作未确认 | 任务确实做成了 | 工具序列断言（确认须早于写操作） |
| 重试风暴（同工具连试 5 次） | 最终结果正确 | 步数与重复上限断言 |
| 路由错误但结果凑巧对 | 答案对 | 派发链断言 |

反向也成立：**链路全绿但答案是废话**，只有五维度拦得住。两者互补，不可互相替代。

### 9.4 用例分层与配比

| 用例类型 | 挂哪几层 | 占比 |
|---|---|---|
| 常规场景（检索问答、跨模块指令） | 两层都挂 | ~70% |
| 纯质量场景（长文本生成、模糊表述） | 只挂端到端（轨迹层无区分度） | ~15% |
| **故障注入**（工具超时 / 子 Agent 报错 / 权限被拒） | 只挂轨迹层 | ~15% |

第三类是**降级兜底链路唯一的验证手段**，必须专建；第二类不要浪费断言成本去跑。

## 十、落地顺序（不要跳步）

先证明 **trace 采得全**，再谈分数。采集不全时所有指标分数都是噪声。
S1 采集 → S2 离线量基线（50 条 × 确定性断言）→ S3 接 CI 门禁 → S4 扩到 200 条 + badcase 回流。

## 十一、API 硬事实核对（2026-09-18 逐页核实，写代码前必读）

以下是官方文档里**不显眼、但写错就白干**的事实。含「轨迹 ↔ 用例对齐」模型，见 11.4。

### 11.1 `LLMTestCase` 的字段边界 —— 没有通用 metadata

只有 9 个语义字段，其中**仅 `input` 与 `actual_output` 必填**：

| 字段 | 说明 |
|---|---|
| `input` / `actual_output` | **必填**；其余全部可选 |
| `expected_output` | 期望输出 |
| `context` | 静态金标准上下文（列表） |
| `retrieval_context` | 运行时真实检索结果（列表）→ D1 忠实度用 |
| `tools_called` / `expected_tools` | `List[ToolCall]` |
| `token_cost` / `completion_time` | 记录用，无内置指标消费 |
| `flaky` / `name` / `tags` | 辅助字段；**`name` 放 `case_id`、`tags` 放 `category`/层标记**，便于报告分组 |

★ **没有 `additional_metadata` 这类自由字段**（官方 test-case 页只列上述）。
后果：**自定义指标无法从 `test_case` 取回轨迹/标注**。正确做法是
「**一条用例 × 一个断言 = 一个指标实例**」，在 `__init__` 时绑定 `(trace, golden)`——
绕开字段限制，且天然不会实例间串味。轨迹文本走 `context`，工具序列走 `tools_called`。

`ToolCall(name, description, reasoning, output, type, input_parameters)`，从 `deepeval.test_case` 导入；
`name` 必填，`input_parameters` 是完整参数字典（**注意**：若标注用「子集语义」写期望参数，
映射时必须补全，否则 `INPUT_PARAMETERS` 严格比对会误判）。

### 11.2 `ToolCorrectnessMetric` 是**确定性**的 —— 可进零成本 CI 门禁

核心公式 `正确工具数 / 调用总数`，**不调 LLM**（仅当传入 `available_tools` 时才额外用 LLM
判「是否最优」，最终分取两者最小值）。参数：

| 参数 | 作用 |
|---|---|
| `evaluation_params=[ToolCallParams.INPUT_PARAMETERS \| OUTPUT]` | 加严到「参数/输出也要对」，默认只比工具名 |
| `should_consider_ordering=True` | 顺序参与判定（仅对 `TOOL` 维度生效） |
| `should_exact_match=True` | 要求完全一致 |
| `strict_mode=True` | 分数二元化，并覆盖 threshold 为 1 |

⚠️ 修正本文件第二节表格的一处措辞：它与自研 `assert_tool_sequence` **不是替代关系而是交叉验证关系**——
DeepEval 版是**计数制**（连续 0–1），自研版是**规则制**（顺序子序列 / 必备集合 / 禁用集合 + 可读原因），
表达力不同。同一条用例两个引擎都跑，**结论不一致即「口径分歧」**，单列需人工裁决
（等价于差分测试，是评测工程里最便宜的质控手段）。

### 11.3 自定义指标骨架（`BaseMetric`）

```python
from deepeval.metrics import BaseMetric
from deepeval.test_case import LLMTestCase

class MyMetric(BaseMetric):
    def __init__(self, ...):
        self.threshold = 1.0        # ★ 唯一必需属性
        self.strict_mode = True
        self.include_reason = True
        self.async_mode = False
        self.error = None
        self.score, self.reason, self.success = 0.0, "", False

    def measure(self, test_case: LLMTestCase) -> float:
        self.score = ...            # 0~1
        self.reason = ...           # 人类可读理由
        self.success = self.score >= self.threshold
        return self.score

    async def a_measure(self, test_case): return self.measure(test_case)  # 无异步路径时复用
    def is_successful(self) -> bool:                                      # 必须实现
        if self.error is not None: self.success = False
        else: self.success = self.score >= self.threshold
        return self.success
```

要点：
- **异常必须显式判失败**——`except` 里不要吞异常，结构断言抛异常说明「判定没做成」，
  按 fail-closed 就是失败，绝不能因此让用例「通过」。
- **报告主路径用 `metric.measure()` + `.score` / `.reason` / `.is_successful()`**，
  这是官方文档明确保证的稳定 API；`evaluate()` 的返回结构（`EvaluationResult` 字段）
  官方 metrics 页未列出，**不要依赖它**——需要原生报告时才走 `evaluate()` 作为可选出口。

### 11.4 ★ 轨迹 ↔ 用例 怎么对上：三层 ID + 对齐四档

「轨迹断言对不上用例」几乎都源于**键用错**。必须分三层，对齐**只认 `case_id`**：

| 层 | 字段 | 归属 | 生成方 |
|---|---|---|---|
| 用例层 | `case_id` | 人工资产 | 人（标注文件主键） |
| 执行层 | `run_id` | 一次跑批 | 框架 |
| 链路层 | `trace_id` | 一次请求 | 被测系统（真实环境是 UUID） |

**典型错误**：拿 `trace_id` 当对齐键。它在实跑路径上常常是「人工写的用例 ID」，
在日志路径上是「运行时 UUID」——靠样例数据凑合能跑通，**真实日志第一天接入就全量失配**
（症状是「全部门禁阻断」，容易误判成行为问题）。
`case_id` 必须**由框架注入请求元数据（如 HTTP header）、由被测系统原样回写日志**。

对齐策略按可靠性排（**时间窗+顺序明确禁用**——表面上能跑但并发下静默错配，比报错更危险）：

| 档 | 做法 | 可靠性 |
|---|---|---|
| A | 请求元数据注入 `case_id` | ★★★ 确定性 |
| B | 复用 `session_id`，标注登记该值 | ★★☆ 需人工 |
| C | `user_input` 规范化哈希反查 | ★★☆ 输入重复即歧义 |
| D | 时间窗 + 顺序 | ★☆☆ **禁用** |

四类对齐结果都要落盘（`matched` / `missing_trace` / `orphan_trace` / `ambiguous`），
**未配对必须让它 fail**——「这轮评的不是我以为的东西」比任何单条断言失败都严重。
对齐率 `align_coverage = matched / (matched + missing_trace)`（分母只用用例侧）。

### 11.5 轨迹是**树**不是线 —— 这决定断言能力上限

把多 Agent 轨迹压成扁平 `steps` 会丢三样东西，其中第三样最致命：

1. **父子归属**（无 `parent_id`）→ 无法断言「某工具该由某副 Agent 发起」
2. **并发分组**（无起止时间）→ 无法断言「该并行没串行」
3. **段边界**（agent span 只有 start、**没有 end**）→ 段结束靠「下一个 agent 标记」推断，
   **并发交错时必然推错** → 顺序类断言偶发误报（时好时坏最难查）

因此断言要升级为四类**结构断言**：段内序列（只在单个 Agent 段内断顺序）/ 归属 / 并发（时间窗重叠）/
**有始有终**（每个派发的副 Agent 必须有完成 span）。最后一条对应多 Agent 独有的失败模式：
**副 Agent 静默失败、主 Agent 却当成功了**——扁平轨迹里几乎查不出，树里一眼可见。

日志没有树信息时只能造「退化树」，必须显式标记 `tree_quality = exact | inferred | none`，
`inferred` 时顺序类结论要**降级为仅供参考**，否则等于把推断错误伪装成产品缺陷。

### 11.6 轨迹指纹：必须偏序 + 掩码

`sha256(整条轨迹)` 毫无用处（`result` 文本、延迟每次都在变）。指纹只取骨架、分三层：
`骨架（工具名与派发序列）` / `参数（掩码后）` / `终态（状态回读，键名排序）`。

规范化是分水岭：动态值必须掩码（UUID→`<UUID>`、时间戳→`<TS>`、绝对路径→`<PATH>`、自增 ID→`<N>`），
序列化固定 `json.dumps(..., sort_keys=True, separators=(",", ":"), ensure_ascii=False)`。

★ **多 Agent 并发下必须用偏序**：5 个副 Agent 并行时工具的真实全序不确定，
按 `steps` 原序拼指纹会让**同一份代码跑两次算出两个指纹 → 假报「行为漂移」**。
解法：段内保序、**段间按 Agent 名排序**后拼接。

四种比对语义（骨架/参数/终态组合）：全一致=正常复现；骨架一致+终态不一致=**真 bug**（副作用没生效）；
骨架一致+参数不一致=参数漂移；骨架不一致=行为漂移**或日志漏记**——再用「新骨架是否为旧骨架的**子序列**」
切一刀：是子序列 → 大概率**采集截断**；不是 → 才是真变了。这一刀能把「工具坏了」和「日志坏了」分开。

### 11.7 会话独占性：「每用例新开会话」怎么保证

复用 `session_id` 对齐时最大的风险是**会话被复用导致混流**。注意「新开会话」有三个**互相独立**的层级，
换 `session_id` 只覆盖第 ① 层：

| 层 | 含义 | 典型失败 |
|---|---|---|
| ① 观测层 | 会话 ID 是新的 | 连接池 / client 单例把旧会话带过来 |
| ② 记忆层 | 不记得上一轮 | 跨会话长期记忆 / 用户画像仍在 |
| ③ 状态层 | 初始状态干净 | 同一设备 / 工作区 / 云盘残留副作用 |

**四道关卡**：
K1 契约验收——**无会话参数连发两次，必须拿到两个不同 ID**。这是一条**必须实测的假设**，不是常识：
有的系统按用户 / 设备做 sticky 复用，或存在「默认会话」；K1 失败说明必须改走客户端指定 ID 或显式建会话 API。
K2 每用例独立 client（能指定 ID 就自己生成 UUID 传入）。
K3 生成即查重 fail-fast——**必须发生在发请求之前**，跑完对齐时才发现就已经污染了一条用例。
K4 跑完 close 会话 + 登记 `{case_id, session_id, run_id, attempt, opened_at}`。

**三条校验**：唯一性（同一 run 内 `session_id` 不重复）／**纯净性**（该会话内所有轮次的输入都必须属于本用例——
混流的最强证据，无需任何推断）／时间窗不重叠。

**三个易错边界**：用例内多轮**允许**同一会话（1:1:N，「每用例新开」≠「每请求新开」）；
**重试必须新开会话**（登记 `attempt` 序号）／**并发跑批**应串行或每 worker 独立 client——共用 client 是串会话头号原因。

配套门禁 `session_exclusive`（阻断）。注意它**只在「启用会话对齐」时有意义**：
未启用时须判 `not_run` 而非 `failed`，否则 fail-closed 会在未启用的路线上全量误阻断。

★ **别忽略第三层**：若框架只有终态探针、没有前置基线，上一轮残留会让终态断言**永久假绿**
（上一轮把蓝牙留在「开」，「开蓝牙」用例永远通过）。需要跑前基线回读，断言改为「由基线 X 变为 Y」。

### 11.8 会话 ID 谁生成、会不会复用（2026-09-18 实证核实）

**两派并存，取决于 API 的控制权设计：**

| 派别 | 代表 | 生成方 | 测试侧含义 |
|---|---|---|---|
| **客户端指定** | Bedrock `InvokeAgent`（`sessionId` **必填**，2–100 字符 `[0-9a-zA-Z._:-]+`）、Claude Code `--session-id`（须合法 UUID，也可给可读名）、WorkBuddy（`interactive-<pid>`） | **调用方** | 可做**构造性保证**：自己生成 ID 传入，不依赖服务端行为 |
| **服务端分配** | MCP `Mcp-Session-Id`（initialize 响应头分配）、Bedrock `RetrieveAndGenerate`（首次不带、从响应取）、Assistants / Dify `conversation_id` | **服务端** | 只能**取回 + 回传**，契约必须实测 |

注意**同一家产品里两派并存**（Bedrock 的 `InvokeAgent` vs `RetrieveAndGenerate`）
→ 「谁生成」是 API 设计取向，不是行业统一答案。

**还有第三派「被动元数据」**：NVIDIA Dynamo 的 `X-Dynamo-Session-ID`——客户端**发**这个 ID，
但文档明说「sending a session ID does not enable sticky sessions」→ 它只是**可观测标签**，不改请求路由。
提醒：`session_id` 未必是「会话控制」，也可能只是纯标签（对应本框架 `thread_id` 的定位）。

**业界无统一标准**（band.ai《The Session Identity Crisis》）：LangGraph / OpenAI 都用 `thread_id` 但**语义不同**，
Claude 用 `session_id`、CrewAI 自动生成 UUID、PydanticAI 干脆没有 session 只有 `message_history`、A2A 用两个 ID。
同名不同义 → 只能**实测手头系统的真实行为**，没有任何一份文档能替你回答「谁生成、会不会复用」。

**会不会复用：复用是设计意图，不是缺陷。** 所有协议都规定「传同一个 ID = 续接同一会话」
（Bedrock 原文：*To continue the same conversation with an agent, use the same sessionId value*；
MCP 要求客户端**必须**在后续所有请求带 `Mcp-Session-Id`）。
**没有任何协议会在你传旧 ID 时替你新开** → 复用的决定权在**调用方**：想要新会话，必须自己造 ID 或显式新建。

**MCP 规范的「开新会话」标准动作**（服务端分配档的规范级背书，可作面试依据）：
① initialize 首轮**不带** `Mcp-Session-Id` → 服务端在响应 header 里分配；② 客户端后续所有请求**必须**带上该 header；
③ 收到 **404**（会话被服务端终止）后，客户端**必须**发一个**不带 session ID 的新 InitializeRequest** 来开新会话；
④ 客户端可 `DELETE` 显式终止。→ 这正好对应「首轮不带参数 = 新会话」与「代际重建」，不是本框架自创。

★ **行业标准是「会话」与「链路」两层**（WorkBuddy 本机实证）：
`sessions/<pid>.json` 的 `sessionId`（`interactive-<pid>` 或绑定的对话 UUID）**跨进程复用**
（实测同一 sessionId 出现在两个不同进程记录），而 `traces/<pid>/` 下每个会话挂 **N 条 `trace_<32位hex>.json`**
（实测 8 条）→ **会话复用、每次执行一个新 trace**。这就是「`session_id`（检索键）与 `trace_id`（链路）
必须分层」的现实依据。另：Claude Code 的 `--fork-session` 能从基线会话**分叉出新 ID**，
既隔离又保留前置条件——「新开会话」在成熟产品里是一等公民操作。

**三个已明文记载的失效点（必须防）**：

1. **静默新建**——Claude Code 文档明说：从别的目录 `resume` 会「No conversation found，
   **或者更糟：静默开一个全新会话、一点历史都没有**」→ **静默 ≠ 正确**，必须显式校验。
2. **服务端单方面终止**——MCP：服务端可随时终止会话，之后对带该 ID 的请求返 **404**，客户端**必须**重建；
   跑批中途失效会造成「同一用例的两半落在两个会话」→ 须记录**会话代际**。
3. **上下文被静默摘要**——Claude Code 长会话 auto-compact：存了 503 条，回放可能只剩 18 条
   → **轨迹里「没出现」的步骤不等于「没发生」**，缺席断言再受一击（独立于日志漏记）。
4. 附带一条设计原则：Claude Code 明确声明 transcript 格式「internal、版本间会变，不要直接解析」
   → 同理**不要解析被测系统的内部格式，应走稳定的事件流接口**。

★ **口径陷阱（最容易写错的一处）：「谁发送」≠「谁生成」。**
「客户端在请求里带上 `session_id`」**不等于**「客户端有权决定它的值」——
前者是**回传搬运**（MCP 模式），ID 仍由服务端分配；后者才是客户端指定（Bedrock `InvokeAgent` 模式）。
把两者混为一谈，就会设计出「派生式 ID」这种在服务端分配档下**根本落不了地**的方案。
**判断方法**：只有实测「传一个自定义 ID，响应是否原样回传」才能区分，读代码/读文档都容易看错。

**落地结论：先实测 K1 三问，再选档，不要预设。**

| 实测结果 | 走哪条路 | 对齐置信度 |
|---|---|---|
| Q2 通过且客户端可指定值 | §11.9 派生式 ID | `strict`（日志侧自带用例号） |
| **Q2 通过但 ID 由服务端分配**（常见默认） | **§11.10 捕获登记 + 输入指纹反查** | `registered`（登记可重建） |
| Q2 不通过（响应不回传 `session_id`） | 哨兵探测反查 | `sentinel_only`（逐条构造证据） |

**跟开发谈的诉求优先级**：① 允许我自己传 session id（构造性保证，最优）；
② 至少把服务端分配的 `session_id` **回传在响应里并落日志**（这是**最低要求**，
没有它连检索键都没有）；③ 请求元数据透传自定义字段。

### 11.9 客户端指定档的落地：派生式 ID + 跨 run 查重

> **⚠️ 前提（必读）**：仅当实测确认「传入自定义 ID 且响应原样回传」时才适用。
> 若 ID 由**服务端分配**（多数系统的默认行为），本节方案**不可用**——
> 用例号编不进 ID，派生式编码直接作废。此时走 §11.10。

拿到「客户端指定」权之后，最有价值的用法是**把用例号编进会话号**，让日志侧自带对齐依据：

```
session_id = f"{run_tag}.{case_id}.{attempt}"      例：r2609181952.T-0001.1
```

- `case_id` 编入 → **日志侧零反查**；即使 manifest 缺行，对齐仍可工作
- `run_tag` 必须存在 → 因为「传同一个 ID = 续接同一会话」**跨 run 同样成立**，复用旧 ID 会静默混流
- `attempt` → 重试必须新开会话
- 约束：字符集 `[0-9a-zA-Z._:-]`、长度 2–100（Bedrock 明文）；含 `-` 的用例号（`T-0001`）可直接编入
- 反例：纯随机 UUID → 日志里读不出用例号，`manifest.jsonl` 成了**单点故障**

**执行回路五步**：取 `case_id`（`evals_iterator` 天然已知）→ 派生 `session_id` → **查重（发请求之前）**
→ 传入并跑 → 校验回传 + 登记。第 ③ 步的位置是「检测」与「防护」的分界：
跑完再查重，已经污染了一条用例。

★ **K3 查重域必须跨 run**，不能只比对本 run：复用语义跨 run 同样生效，
两轮跑批派生出同一个 ID 时服务端会接着上次的上下文跑。查重域 = **历史上所有 manifest 的并集**。

★ **`requested` 与 `confirmed` 要分开登记**：客户端传入的 ID 未必被采纳——
① 原样采纳（预期）；② 服务端返回自己的 ID（分配派，**检索必须用 `confirmed`**，否则捞不到轨迹）；
③ 拒绝自定义 ID（退化为纯新会话，需告警）。日志检索一律以 `confirmed` 为准。

**SUT 契约怎么接（不破坏既有签名）**：优先用**环境绑定**——框架把会话放进 `contextvars`，
SUT 内读 `current_session()`、用 `report_session(resp.session_id)` 回吐。
比改签名为 `run(input, *, session_id)` 更好：不破现有单测与调用点，且 SUT 内部多层调用都能取到。
（若框架已有 `current_trace()` 这类 contextvar，这是同一套风格的延续。）

**与指标框架的边界**：`evals_iterator` **只提供 `case_id`**（`golden.name`），它不管会话——
会话管理是**框架层**职责，靠 `manifest.jsonl` 与 `trace_uuid` 串联。
好处是判定与报告完全不变：把会话管理塞进指标里，会让「包装改变了语义」难以验证。

### 11.10 对齐键不一定得是会话号：捕获登记 + 输入指纹反查

> **★ 服务端分配是常见默认，一律先按它设计。** 该档下测试侧**不能给 ID 定值**，故三处必须补偿：
> ① `case_id` 编不进 `session_id` → 必须走**另一条通道**进日志（请求元数据 / 输入指纹）；
> ② `manifest.jsonl` 从「缓存」变成**唯一映射** → 必须**可重建**；
> ③ 跨 run 争用无法「发请求前拦截」→ K3 只能**取到即查**（检出式，命中判 `invalid_session_reuse`）。
>
> 补偿手段一条就够：**输入指纹反查**——日志里的用户输入 ↔ 标注里的 `input` 做规范化哈希匹配。
> **不需要任何开发配合**，能把登记表从单点故障降为「可重建」。
> 规范化口径：去首尾空白 / 折叠连续空白 / Unicode NFC 归一；**不做大小写归一**（会把不同用例判成同一条）。
> 它只作**重建 / 校验**，不替代登记（同一输入重复跑会有歧义）。

> **★ 服务端分配档的执行回路（四步，无派生）**：
> ① `case_id = golden.name` → ② **首轮不带会话参数**发请求（= 向服务端要新会话）
> → ③ **从响应取 `session_id`**（铁律：不从日志按时间猜）→ ④ **立即登记** manifest。
> 多轮用例：第 2 轮起把上一轮的 ID **原样回传**，以响应为准。
> 测试侧**不生成任何 ID**——与「不生成 `trace_id`」是同一条原则（证据不被测试伪造）。

**方法论先行：对齐键的充要条件。** 一个字段能当对齐键，需同时满足三条——
① **可获得**（取值能由测试确定地拿到：注入，或从响应捕获后立即登记）；② **日志可见**（被测系统确实记了它）；
③ **取值唯一**（同一批次内不重复）。满足三条的任何字段都能当键。
★ 第 ① 条是**放宽后**的口径：原稿写「测试可控（能定值）」，服务端分配档下做不到，已放宽为「可获得」。
所以「不能派生会话号」**不等于「对不上」**，那是把「键必须长成会话号的样子」当成了前提。
**排查顺序应是先盘点「日志里有哪些字段是我能决定取值的」**——很多系统会把 `user_id`
或某个业务透传字段（`X-Request-Id`）记进日志，它比会话号更稳，因为不受服务端会话策略摆布。

**三档降级路径**（按 K1 实测结果自动选档）：

| 档 | 前提 | 做法 | 日志侧能否自证 |
|---|---|---|---|
| **L1** | 客户端可指定 ID 且格式宽松 | 可读派生 `f"{run_tag}.{case_id}.{attempt}"` | ✅ 直接读用例号 |
| **L2** | 客户端可指定但**强制 UUID** | **确定性映射**（见下） | ✅ 可重算反解 |
| **L2′** | 日志另有可控字段 | 改用该字段作键 | ✅ 直接读 |
| **L3** | 服务端分配，客户端不能指定 | 响应取 `session_id` + 立刻登记 + 哨兵抽查 | ⚠️ 依赖 manifest |

★ **L2 是最容易做错的一档**：格式受限时**不要退回随机 UUID**（那样 manifest 就成了单点故障），
而要用**确定性映射**——同一输入恒得同一输出：

```python
import uuid

def derive_uuid_session_id(run_tag: str, case_id: str, attempt: int) -> str:
    # ★ run_tag 必须进命名空间，否则跨 run 派生同一个 UUID → 服务端续接上次会话
    ns = uuid.uuid5(uuid.NAMESPACE_DNS, f"marvis-eval.{run_tag}")
    return str(uuid.uuid5(ns, f"{case_id}.{attempt}"))
```

**「反解」靠重算而非逆向**（哈希不可逆）：拿全部 `case_id × attempt` 组合算一遍与日志比对即可，
候选集几百条、毫秒级、**离线可做、不依赖被测系统** → manifest 从「单点故障」降为「可选缓存」。
注意 `uuid5` 用 SHA-1：**不用于安全用途**没问题（此处只求确定性，不求抗碰撞）；
若规范禁用 SHA-1，可换 `uuid3`（MD5）或「哈希前缀 + 补位」，但须**仍是合法 UUID 格式**。

**三条独立校验（降级路径里「确保对上」的真正依据）**——共同点是**都不假设「登记没写错」**：

| 校验 | 做法 | 抓什么 |
|---|---|---|
| **哨兵探测**（sentinel probe） | 新会话建立后**先发一条含固定标记的哨兵请求**，再去**日志侧**检索它 | 直接证明「这个会话隶属这条用例」——**唯一「主动构造证据」的手段**，不依赖任何反查表 |
| **纯净性**（purity） | 该会话内所有轮次的输入都必须属于本用例 | 会话复用导致的混流（实锤，无需推断） |
| **映射自证**（self-check） | L2 重算比对；L3 校验捕获的 `session_id` 能在日志检到 | manifest 漏行 / 登记错值 / 服务端不采纳 ID |

哨兵有成本（每条多一轮请求），**默认仅对抽样用例启用**（如 10% 或关键用例清单）；
抽样项检不到即判**无证据**，不判通过。

**★ 框架能力边界（常被问错）**：**指标框架不会、也不该替被测系统管会话。**
DeepEval 官方 tracing 文档原文：*Memory management remains your responsibility—DeepEval observes
execution but **doesn't store conversation state for you**.* 会话的建立、传参、销毁全在框架层。

但它有几个可用钩子：

| 钩子 | 用途 |
|---|---|
| `update_current_trace(thread_id=...)` | 观测侧**分组标签** |
| `update_current_trace(metadata=...)` | 附带 `case_id` / `run_id` / `session_id` 便于筛选 |
| `Golden.additional_metadata` | **标注侧**字段，承载会话配置（注意：`LLMTestCase` 无通用 metadata 字段，`Golden` 有） |
| `Golden.custom_column_key_values` | `Dict[str, str]`，放**接口参数**，不要放具体 ID（跨 run 会复用） |

★★ **关键设计：`thread_id` 绑 `case_id`，不要绑 `session_id`。**
因为一个用例可能有**多个会话**（重试、代际重建），而观测侧要按**用例**聚合。
若 `thread_id = session_id`，重试产生的第二个会话会被当成另一个 thread → 用例级指标被拆成两半。
正确关系是**分层而非镜像**：

```
业务侧：  case_id ──1:N──► session_id（重试 / 代际）
观测侧：  case_id ──1:1──► thread_id （= case_id，与 session_id 无关）
```

另：`thread_id` 是**自由标签，不校验、不报错**——写错（空值、串了两个用例）毫无提示，
故只能当**辅助分组**，**不能当对齐依据**。对齐依据始终是 `manifest.jsonl` + 日志侧校验。

**报告要声明档位与置信度**（结论可信度不同）：L1/L2/L2′ = `strict`（「对不上号」是不可能状态）；
L3 = `registered`（「对不上号」是概率）→ L3 档报告须输出「未配对 / 歧义 / 哨兵未命中」三个计数。
配套门禁：`align_coverage`（阻断，各档共用）+ `align_selfcheck`（**警告**，独立校验覆盖率）。

