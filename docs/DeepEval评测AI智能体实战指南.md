# DeepEval 评测 AI 智能体（Agent）实战指南

> 整理自 Jacar（Javier Cañete）文章《DeepEval: evaluating AI agents》（2026-07-17），并融合 DeepEval 官方文档与社区实践。
> 术语采用「中文（English）」对照，便于口述与面试复述。

---

## 一、一句话总结（核心观点）

**DeepEval 是把"评测 AI 系统"变成"写 Pytest 单元测试"的开源框架**：你定义用例（Test Case / 测试用例）、挂上学术验证过的指标（G-Eval、忠实度、工具正确性等），框架就给每个输出打 0~1 分、判定通过/失败，既能在本机跑，也能在持续集成（CI / Continuous Integration，持续集成）里跑。

---

## 二、关键要点速览（Key Takeaways）

| 项 | 内容 |
|---|---|
| 出品方 / 性质 | Confident AI 公司出品的开源框架，专评 **大语言模型（LLM / Large Language Model）** 和 **智能体（Agent）** |
| 热度 | GitHub **16,900+ Star**，累计跑过 **2000 万+ 次评测** |
| 版本 / 环境 | **4.1.1**（2026-07-16 发布），需 **Python 3.9+**，安装命令 `pip install -U deepeval` |
| 指标数量 | **50+ 个**学术验证指标（G-Eval、忠实度、答案相关性、工具正确性、任务完成度等） |
| 评分机制 | 所有指标在**本机运行**，分数 **0~1**，**默认阈值 0.5**（≥ 通过，< 失败） |
| 集成方式 | 像写 **pytest** 测试那样写（`deepeval test run`），天然进 CI 拦截回归 |

---

## 三、DeepEval 是什么？

- 一个 Python 库，把"模型 / 智能体的每一次输出"当成**可以断言（assert / 断言）、打分、在 CI 里卡门禁**的对象。
- 官方定位："**类似 Pytest，但专为测试语言模型输出而生**"。写过单元测试的人一上手就会。
- 最基础的单元是 `LLMTestCase`（测试用例），里面装着：**输入（input）**、**实际输出（actual_output）**，以及可选的**期望输出（expected_output）**和**检索上下文（retrieved_context）**。
- 定位边界：它回答的是"**用什么工具去测**"，至于"到底该按什么标准判定一个 Agent 可靠"，那是概念设计问题，DeepEval 不参与。

```shell
pip install -U deepeval
```

---

## 四、它提供哪些指标？（重点）

指标的本质：**输入一个用例 → 返回 0~1 分 → 是否达到阈值（默认 0.5）决定通过与否**。50+ 指标按"评测对象"分了家族：

- **RAG 检索指标（RAG / Retrieval-Augmented Generation，检索增强生成）**：答案相关性（Answer Relevancy）、**忠实度（Faithfulness，输出不能和检索到的上下文自相矛盾）**、上下文精确率 / 召回率 / 相关性。
- **Agent 智能体指标**：**工具正确性（Tool Correctness，调用对工具了吗？）**、任务完成度（Task Completion）、参数正确性、步骤效率。
- **对话指标**：知识保留、角色遵循、多轮对话完整性。
- **安全指标**：偏见（Bias）、毒性（Toxicity）、隐私泄露（PII Leakage / Personally Identifiable Information，个人可识别信息泄露）、滥用（Misuse）。

### ⭐ 王牌指标 = G-Eval

- 一种 **LLM 即裁判（LLM-as-a-judge）** 指标：你用**自然语言**定义标准（比如"检查答案正确且没漏掉参考文本里的数据"）。
- DeepEval 自己生成评测步骤，再让一个"裁判模型（Judge Model）"打分。
- 需要**确定性判定**时，用 **DAG（Directed Acyclic Graph，有向无环图）**：基于决策树的裁判，做客观、多步、条件式评分。

```python
from deepeval import evaluate
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

correctness = GEval(
    name="Correctness",
    criteria="Check whether the actual output answers the input without making up data.",
    evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.5,
)
case = LLMTestCase(
    input="What is the capital of France?",
    actual_output="The capital of France is Paris.",
)
evaluate(test_cases=[case], metrics=[correctness])
```

**重要细节**：所有指标在**你自己的机器**上跑。裁判模型你自选（OpenAI / Gemini / Azure / 本地 Ollama），所以你的数据**不需要离开你的内网**。

---

## 五、怎么评测一个 Agent 和它的工具？

Agent 不只产文本，还会**推理、决策、调工具**。DeepEval 专为此设计了两类关键指标：

- **工具正确性（Tool Correctness）**：比对"Agent 实际调用的工具" vs "它本该调用的工具"。
- **任务完成度（Task Completion）**：判断一轮跑完，用户目标达没达成。

这类指标大多是**无参考答案（referenceless）**的——不预置标准答案也能评，所以**连生产环境（线上）的真实用户回复也能打分**。

```python
from deepeval.metrics import ToolCorrectnessMetric
from deepeval.test_case import LLMTestCase, ToolCall

case = LLMTestCase(
    input="What's the weather in Madrid?",
    actual_output="Right now it's 28 degrees and clear.",
    tools_called=[ToolCall(name="get_weather")],
    expected_tools=[ToolCall(name="get_weather")],
)
metric = ToolCorrectnessMetric()
metric.measure(case)
print(metric.score)   # 调对了工具就 = 1.0
```

> 小贴士：这类指标很适合配合**反思模式（Reflection Pattern）**——能测出"自我批评那一步是真提升了完成度，还是只多了 token 成本却没实际收益"。

---

## 六、怎么接进 CI（用 pytest）？

这是 DeepEval 的卖点：**评测不是手写一次就丢的笔记本，而是每次提交都跑的测试**。

```python
import pytest
from deepeval import assert_test
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase

def test_relevancy():
    case = LLMTestCase(
        input="Summarise the article in one sentence.",
        actual_output="The article explains how to evaluate agents with DeepEval.",
    )
    assert_test(case, [AnswerRelevancyMetric(threshold=0.7)])
```

运行：

```shell
deepeval test run test_agent.py
```

任意指标低于阈值 → 命令以**非零退出码失败**，和 pytest 行为一致 → GitHub Actions / GitLab CI 把构建标红，**在回归进生产前就拦下来**。这种"评测即代码（evaluation-as-code）"思路和 DSPy 类似（DSPy 用类似指标去"编译"提示词，而不只是观察它）。

---

## 七、DeepEval vs promptfoo（怎么选）

两者解决同一个问题（衡量 AI 系统质量），但哲学相反：

| 维度 | DeepEval | promptfoo |
|---|---|---|
| 写法 | **Python 代码**（像 pytest） | **声明式 YAML 配置** |
| 生态 | Python | Node、语言无关 |
| 强项 | RAG / Agent 的**研究型指标** | 提示词 + 模型**矩阵对比**、红队测试（Red Teaming） |
| 用例 | 代码里的 `LLMTestCase` 对象 | 配置文件里的用例 |
| 适合 | **Python 团队**在 CI 里测 Agent | 想快速**对比几十种提示词 / 模型**而不写代码 |

实践建议：两者不互斥——很多团队用 **promptfoo 做探索**，用 **DeepEval 把已验证有效的东西锁进 CI**。

---

## 八、常见问题（FAQ）

- **要把数据发到云端吗？** 不用。指标在本机跑，裁判模型可本地（Ollama）。Confident AI 另有可选云平台（看板 / 链路 / 数据集），但**库本身完全脱离云也能用**。
- **G-Eval 的裁判模型是谁？** 你配谁就是谁。默认 OpenAI，也支持 Azure、Gemini、本地 Ollama、自定义裁判。⚠️ 裁判模型越强越好：G-Eval 会**继承裁判模型的能力，也继承它的偏见**。
- **只能测测试，不能测生产吗？** 能测生产。其**无参考答案指标**不需要预置标准答案，可给线上真实回复打分；但**最常用场景仍是 CI**——用固定用例做确定性测试防回归。

---

## 九、结论

DeepEval 把"评测 Agent"变得和"写单元测试"一样日常：定义用例 → 从 50+ 学术指标里挑 → 拿 0~1 分 → 在 CI 里卡住任何回归，且数据不出本机。凭借 16,900+ Star、累计 2000 万+ 次评测，它已是 Python 测 AI 系统的**事实标准（de facto standard）**。下一步：`pip install -U deepeval`，写第一个 G-Eval 指标，再和 promptfoo 比一比哪个更合你流程。

---

## 十、与测试 / 面试口径的衔接点

- **pytest 编排 + DeepEval 指标层**：本文第六节的 `assert_test` + `deepeval test run` 就是它进 CI 的标准姿势，与你简历里"以 **pytest 编排评测用例、DeepEval 作为指标计算层**"的说法完全对应。
- **工具正确性 / 任务完成度**：对应你简历里的"Agent 端口 / 真实副作用回读"评测对象——DeepEval 的 `ToolCorrectnessMetric` / `TaskCompletionMetric` 正是从"调用了正确工具吗""最终副作用是否达成目标"两个角度打分。
- **本地运行、数据不出网**：契合企业内网评测诉求，面试时可作为"为什么选 DeepEval 而非纯云端评测平台"的加分点。
