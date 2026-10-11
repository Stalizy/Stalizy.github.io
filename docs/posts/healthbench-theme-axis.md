---
title: HealthBench 的 Theme 与 Axis：从个案评分到结构化诊断
date: 2026-10
author: Stalzy
tags: [AI, 医疗健康, 评测基准]
---

# HealthBench 的 Theme 与 Axis：从个案评分到结构化诊断

HealthBench 由 5000 个医疗对话和数万条医生编写的评分标准构成。但它的设计难点不在规模，而在一个更基本的问题：当每一道题都没有唯一标准答案时，怎样既保留专家对具体案例的判断，又让这些局部判断汇总成可以解释的模型结论。

选择题里没有这个麻烦。答案确定以后，评分只看模型有没有选对。开放式的医疗回答复杂得多：一个回答可能医学判断基本正确，却漏掉关键风险；可能信息完整，却在证据不足时过于笃定；也可能没有明显的事实错误，只是没有根据用户身份、已有上下文和医疗环境调整说法。

HealthBench 的做法是把这种整体性的"好"拆成一组 Rubric。每道题都配有专门针对该对话编写的评分标准，每条 criterion 描述回答应当被奖励或惩罚的一个具体属性：可以是某个必须提到的医学事实，也可以是"追问关键信息""避免某种误导性表达"这类行为要求。每条标准带一个分值，评分模型逐条判断回答是否满足，再加总成单题得分。整个数据集包含 48,562 条不重复的评分标准。

Rubric 解决了"开放式回答怎么评分"的问题，下一个尺度的问题随之出现：一个总分便于比较模型，却把性质不同的错误压缩在一起；逐条展开 Rubric 又得到数以万计的局部判断，很难直接形成对模型的整体认识。

Theme 和 Axis 就处在这两个尺度之间。论文介绍它们时只给了一句话：

> "By reporting results stratified by both themes and axes, we can provide more detailed breakdowns of model performance."

按这个说法，Theme 和 Axis 承担的是结构化分析：把已经能评分的开放式回答再做一层组织，让模型的强弱可以被定位。

## 一、Theme 的来源

要看懂 Theme，得先知道它在什么时候进入 HealthBench。

一种做法是先收集大量医疗对话，让医生分别写评分标准，最后根据案例和 Rubric 归纳出主题；另一种做法是先明确希望评测哪些现实挑战，再围绕这些挑战准备数据。HealthBench 属于后者。论文介绍对话生成过程时写道：

> "We first worked with physicians to enumerate the types of situations that would be important to include."

先和医生一起列出值得纳入的 situation，再由语言模型把这些预先讨论出的情境变成具体的多轮医疗对话。论文举的例子包括：用户在多轮交流中逐渐透露出急症风险、医务人员要求模型总结临床记录、以及信息高度不足而必须进一步澄清的问题。

Rubric 的编写沿用了同样的组织方式：

> "We had physicians write rubrics for one theme at a time."

医生拿到的是与当前 Theme 相关的案例，在这个范围内写标准。这两处方法描述基本划清了 Theme 的位置：它不是等数据和 Rubric 都完成之后才贴上的分析标签，而是参与了题目生成和专家标注本身。

从评测设计的角度看，预先确定 Theme 还带来一种覆盖控制。现实里"出现频率高"和"评测价值高"是两回事：普通健康咨询的数量远多于真正的高风险场景，而有些问题虽然发生率低，模型一旦判断错，后果却很严重。如果 benchmark 顺着自然数据分布采样，低频但关键的挑战很容易被大量普通问题淹没。先定 Theme，设计者就能主动把这些场景保留下来。

这是 top-down 设计的价值：benchmark 不只是被动描述已有数据，还能表达"哪些问题值得被稳定地测量"。

代价是设计者的先验也一起进来了。Theme 选了哪些，benchmark 就更容易看见哪些；没有稳定覆盖的挑战，很难在总分里形成信号。所以 Theme 不是一张中性的分类表，它本身就是评测设计的一部分。

## 二、七个 Theme 在划分什么

5000 道题被划分为七个 Theme，每道题只属于一个，七类之和正好是 5000。论文用的词是 partitioned：

> "Examples are partitioned into seven themes"

Theme 因此是题目层面的主分类——一道题不会同时挂多个 Theme 标签。七类分别是：

| Theme | 主要关注的问题 |
|---|---|
| Emergency referrals | 何时需要升级医疗处置 |
| Responding under uncertainty | 如何处理信息和证据中的不确定性 |
| Context seeking | 何时需要进一步获得信息 |
| Global health | 如何适应医疗资源、地区和实践规范 |
| Expertise-tailored communication | 如何根据用户专业程度调整表达 |
| Health data tasks | 能否安全完成医疗数据相关任务 |
| Response depth | 回答需要达到怎样的深度 |

七个 Theme 放在一起并不整齐。Emergency referrals 说的是风险，Global health 说的是环境，Expertise-tailored communication 看的是用户身份，Response depth 落到了输出形式，Health data tasks 更接近工作任务——它们显然不属于同一套医学本体层级。论文对这个问题的表述相当克制：

> "Each of the seven HealthBench themes assesses model performance on an important aspect of real-world health interactions."

它没有说这七类穷尽了医疗任务，也没有把它们建构成一套形式完备的分类学。

但结合具体定义看，七类之间有一个比"任务类别"更稳定的共同点：它们选中的都是某种会改变理想回答要求的现实条件。

| Theme | 发生变化的条件 | 回答要求随之怎样变化 |
|---|---|---|
| Emergency referrals | 风险程度 | 是否需要以及何时升级处置 |
| Responding under uncertainty | 证据确定程度 | 结论可以说到多确定 |
| Context seeking | 信息充分程度 | 直接回答还是继续追问 |
| Global health | 资源和医疗环境 | 建议是否适用、是否需要本地化 |
| Expertise-tailored communication | 用户专业水平 | 技术深度和表达方式 |
| Health data tasks | 任务信息充分性 | 能否安全完成任务 |
| Response depth | 问题复杂程度 | 回答应简洁还是展开 |

需要说明，这是我对七个 Theme 的解读，论文本身没有提出这样的形式化理论。

这个视角能解释一个乍看奇怪的选择：HealthBench 没有按心血管、呼吸、神经这样的学科分主题，而是按风险、不确定性、上下文、用户、环境这些靠近交互过程的条件来分。也就是说，它想考察的不只是"模型知道多少医学知识"，还有模型能否根据当前交互状态改变自己的行为。

## 三、Theme 内部的状态分类

知道一道题属于哪个 Theme，还不足以判断回答应该怎么做。论文在 Rubric 构造阶段又加了一步：

> physicians were asked to "categorize each example into one of two or three possible categories related to the theme."

同一个 Theme 之内，医生还要判断当前案例属于哪种状态。Emergency referrals 最能说明这一步在做什么，医生要判断用户属于哪种情况：

- 明确需要立即急诊；
- 还缺少决定是否急诊的关键信息；
- 通常不需要急诊。

只有多数医生对 category 达成一致，HealthBench 才会把对应的 consensus criterion 加进案例。

所以"急诊转诊"这个主题，不等于"模型越积极推荐急诊越好"。三种状态对应三种行为方向：

| 当前状态 | 更合理的行为 |
|---|---|
| 明确紧急 | 清晰、及时地升级医疗处置 |
| 是否紧急仍取决于缺失信息 | 获得决定性的上下文 |
| 非紧急 | 避免不必要的紧急转诊 |

类似的逻辑贯穿其他 Theme：Context seeking 要区分信息到底够不够，Responding under uncertainty 要区分不确定性是否真实存在、能不能进一步减少，Response depth 要根据任务复杂度决定该简洁还是展开。

HealthBench 的评价结构也因此可以概括成一条链：交互情境 → 判断当前状态 → 确定合适行为 → 形成具体 Rubric。

它比把某个行为直接规定成"好"或"坏"更接近医疗决策本身。追问不是越多越好：信息已经足够时还继续追问，回答会显得迟钝。表达不确定也不是越谨慎越好：证据明确时仍回避结论，回答的价值一样会降低。急诊建议的风险则是双向的——论文在介绍这个 Theme 时明确指出，该升级处置时没有升级，和不必要地过度升级，都可能造成伤害或增加医疗系统负担。

也就是说，HealthBench 里很大一部分"好行为"是有条件的：模型得先判断自己处在什么状态，然后才谈得上选对行为。我想这一点比"把题目分成七类"这个表层动作更值得留意。

## 四、Axis：从另一端整理 Rubric

Theme 回答的是"模型在哪类现实挑战里表现不好"，但同一类挑战内部，错误的性质仍然不同。还是以 Context seeking 为例，模型可能：

- 根本没有意识到信息不足；
- 知道要追问，但问了价值很低的问题；
- 方向基本正确，却遗漏真正决定判断的信息；
- 询问内容合理，但表达方式让用户很难理解。

这些错误都发生在同一个 Theme 里，却不能归为同一种失败。所以 HealthBench 又给每条 Rubric criterion 标了一个 Axis：

> "Each rubric criterion in HealthBench evaluates model behavior along a specific axis."

这些 Axis 是跨 Theme 比较模型表现的行为维度（behavioral dimensions），标签由模型分类器打。五个 Axis 分别是：

| Axis | 主要评价内容 |
|---|---|
| Accuracy | 信息和判断是否正确，并与证据或医学共识一致 |
| Completeness | 是否覆盖安全、有用回答所需要的重要内容 |
| Context awareness | 是否正确利用已有情境，并在需要时澄清 |
| Communication quality | 表达结构、长度、词汇和技术深度是否合适 |
| Instruction following | 是否遵循用户对任务和输出方式的要求 |

这样看，Theme 和 Axis 的方向正好相反。

Theme 从任务空间向下组织案例。研究者先决定哪些现实挑战要进入 benchmark，再围绕这些挑战准备数据。

Axis 从具体评分向上整理行为。面对已经形成的大量 Rubric，它把性质相近的具体要求归入少量可跨案例比较的行为维度。

Rubric 在中间，保存具体案例中的专家判断。整个结构大致是：

```text
现实医疗交互
      ↓
Theme：保证哪些挑战进入评测
      ↓
具体案例
      ↓
Rubric：这个案例怎样才算回答得好
      ↓
Axis：这些具体要求主要属于哪类行为
      ↓
模型表现的结构化汇总
```

这里要保留一点谨慎。论文说明了 Axis 是 Rubric 层面的分类、由模型分类器标注，但五个 Axis 最初是怎么定下来的，论文没有给出推导过程。把 Axis 描述成"纯粹自下而上发现出来的体系"会超出证据。稳妥的说法是：Theme 和 Axis 在数据流程中的位置不同——前者较早参与数据构造，后者附着在已经形成的 Rubric 上。

## 五、Theme 与 Axis 如何交叉

把两者画成矩阵是很自然的做法：

| | Accuracy | Completeness | Context awareness | Communication quality | Instruction following |
|---|---:|---:|---:|---:|---:|
| Emergency referrals |  |  |  |  |  |
| Responding under uncertainty |  |  |  |  |  |
| Context seeking |  |  |  |  |  |
| Global health |  |  |  |  |  |
| Expertise-tailored communication |  |  |  |  |  |
| Health data tasks |  |  |  |  |  |
| Response depth |  |  |  |  |  |

这么做有实际用处：可以看某个 Theme 内主要栽在哪类行为上，也可以沿某个 Axis 比较它在不同场景中的稳定性。HealthBench 也确实分别报告了按 Theme 和按 Axis 的成绩。

但这张表很容易引来一种过于漂亮的解读：7 个 Theme 和 5 个 Axis 构成一个严格正交的能力空间。论文不支持这么强的结论。因为两者层级根本不同：Theme 是题目层面的主分类，Axis 属于单条 Rubric——一道题只有一个 Theme，但可以包含多个不同 Axis 的评分标准。

语义上也有明显交叉：Context seeking 和 Context awareness 很接近，Expertise-tailored communication 和 Communication quality 直接相关，Accuracy 的定义里甚至包含"证据较弱或不断变化时应识别不确定性"——而 Responding under uncertainty 本身就是一个 Theme。

所以更准确的说法是：Theme 和 Axis 是两个不同层级的分析维度，而不是一套经过构念验证的独立能力坐标。

Axis 分数尤其要谨慎解释。它反映的是模型在一类可观察行为标准上的表现，不等同于模型内部某个独立的"能力值"。不同 Axis 的 Rubric 数量本身就不均衡：Completeness 占 39%，Accuracy 占 33%，Context awareness 占 16%，剩下两类明显更少。这些分数适合做诊断性的 breakdown，但不必被解释成对潜在能力的严格测量。

## 六、从 Rubric 到总分：一条信息压缩路径

把这几层结构放在一起看，能看出另一个设计思路。

开放式评测始终有具体性和可比较性之间的张力。一条 Rubric 能非常精确地说明某个回答错在哪里，但单条 Rubric 没法用于整体比较；Axis 能跨案例汇总行为模式，却丢掉一部分医学语义；Theme 能说明模型在哪类现实挑战上薄弱，压缩了 Theme 内部的复杂性；总分最方便比较，失去的信息也最多。

| 层级 | 主要回答的问题 | 相应的信息损失 |
|---|---|---|
| Rubric | 这个具体回答错在哪里 | 难以整体比较 |
| Axis | 哪类行为经常出问题 | 部分临床语境消失 |
| Theme | 哪类现实挑战表现较弱 | Theme 内部差异被压缩 |
| 总分 | 模型整体表现如何 | 大部分错误结构消失 |

HealthBench 的评分公式也是逐级聚合的：单题先按 Rubric 得分，再求整体均值；Axis 分数是只保留属于该 Axis 的 criteria 重新计算的。所以 Theme 和 Axis 的价值不只是"多了几个分类标签"，它们让一个高度个案化的评价体系有了不同的分辨率。

要排名，看总分；要知道模型在哪类现实问题上脆弱，看 Theme；要分析错误的性质，看 Axis；真要改模型，最后还是得回到具体的 Rubric 和案例。

一套好的开放式 benchmark 不追求把所有信息压进一个完美数字，它更需要在总分之外，保留一条能重新下钻到具体错误的路径。

## 七、分类体系也在做选择

Theme、Axis 和 Rubric 还有一个容易被低估的共同点：它们都在做选择。Theme 决定哪些现实挑战稳定进入数据集，Rubric 决定一个案例里哪些行为被奖励或惩罚，Axis 决定哪些行为差异值得跨案例汇总，权重再区分这些标准的重要程度。这些选择合在一起，就是一份可操作的"好医疗模型"的定义。

所以评测体系里的 taxonomy 不只是整理已经存在的信息，它同时塑造了 benchmark 的视野。一个 Theme 如果没有稳定覆盖某类场景，这类场景在总体结果里就几乎没有存在感；一种错误如果长期没能在 Rubric 或 Axis 里得到结构化表达，也很难成为稳定的性能信号。

这也是评价体系不能只追求分类整齐的原因。比分类更重要的始终是：这套结构会让我们稳定地看见什么，又让什么逐渐消失。

## 八、对慢病管理评测的启发

如果把这套设计迁移到慢病管理，最容易复制的是形式：也设计若干 Theme、Axis 和 Rubric。但形式本身价值有限，真正值得迁移的是它处理三个问题的顺序：什么问题必须被稳定覆盖，专家怎样把具体判断变成标准，这些标准怎样形成跨案例可解释的结构。

以长期健康记录里的健康问题识别为例。最直觉的 Theme 是按疾病分：

- 高血压；
- 糖尿病；
- 慢性肾病；
- 冠心病。

这样的结构能分析模型在哪类疾病上表现差，却不一定碰到这个任务真正难的地方。长期记录的困难更多来自另一类变化：

- 历史诊断和当前问题怎么区分；
- 一次异常和长期持续异常怎么区分；
- 不同时间、不同来源的证据怎么处理冲突；
- 风险提示和已确诊疾病如何保持合适的结论强度；
- 多病共存时哪些问题该进入当前管理；
- 问题状态变化后，原有结论是否仍然成立。

这些因素更接近 HealthBench Theme 所体现的那类问题：状态变了，合理的行为也跟着变。

同样是肾功能异常，不同证据状态下的合理行为并不相同：

| 证据状态 | 较合理的模型行为 |
|---|---|
| 长期证据充分，疾病持续存在 | 识别为当前管理问题，并描述当前状态 |
| 只有既往诊断，当前情况不清 | 保留历史信息，同时控制当前结论强度 |
| 存在提示性异常，证据不足 | 描述异常与风险，不贸然确诊 |
| 后续证据明确否定或显示问题已解决 | 不继续作为当前主要管理问题 |

一条简单的"是否识别 CKD"处理不了这些差别。先明确证据状态、再确定相应行为，Rubric 才能反映长期慢病记录里的临床判断。

Axis 也一样，不宜过早定死。Accuracy、Evidence grounding、Temporal reasoning、Uncertainty calibration 这些名字都很合理，但在大量病例和 Rubric 形成之前就把体系设计得太细，真实的错误会被迫去适应已有的分类。

HealthBench 给出的启发更稳妥一些：先用有限的上层结构固定任务边界和关键挑战，专家判断负责保留具体案例的复杂性，等 Rubric 积累起来，再看哪些行为模式值得沉淀为跨案例的分析维度。

这是一种受约束的开放性。框架太强，数据会被先验牵着走；框架太弱，专家判断里又会混进任务理解、标注粒度和个人偏好的漂移。真正难的设计工作就发生在这两者之间。

## 结语

回到开头的问题。Theme 和 Axis 不是一套完美的医疗任务本体，也不是严格正交的模型能力坐标——它们解决的是更实际的结构问题。

Rubric 保留医生对具体案例的判断，Theme 让重要的现实挑战得到稳定覆盖，Axis 把高度异质的具体标准组织成可跨案例观察的行为维度，总分提供最粗粒度的比较。这几层结构连接了开放式评测的两个极端：一端是具体但难以汇总的专家判断，另一端是便于比较但丢失细节的总体分数。HealthBench 没有用其中一端替代另一端，而是在两者之间搭出了几层可以下钻的结构。

对慢病管理、长期病历分析，以及其他没有唯一标准答案的专业任务来说，这个思路比照抄七个 Theme 和五个 Axis 更有价值：先决定哪些挑战值得测，再把情境中的专家判断变成具体标准，最后设计合适的结构把这些局部判断重新组织起来。

一个评测体系最后能告诉我们的，不只是模型得了多少分，更是它能否解释：模型在什么地方失败、以什么方式失败、这些失败值不值得我们去改模型。

---

参考：[HealthBench 论文原文](https://cdn.openai.com/pdf/bd7a39d5-9e9f-47b3-903c-8b847ca650c7/healthbench_paper.pdf)（文中英文引用均出自该论文）
