# 任我行·吸星大法 Skill

> 专家方法论蒸馏、应用陪跑与可沉淀对象生成 Skill  
> A pragmatic AI Skill for distilling expert methods into executable playbooks, checklists, prompts, and reusable knowledge assets.

![Version](https://img.shields.io/badge/version-v1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Type](https://img.shields.io/badge/type-AI%20Skill-purple)
![Language](https://img.shields.io/badge/language-Chinese-red)

---

## 一句话简介

**任我行·吸星大法 Skill** 是一个用于“方法论蒸馏”的 AI Skill。

它可以把一个专家、一本书、一门课程、一套案例、一个行业打法，拆解成：

- 核心心法
- 黄金法则
- 操作步骤
- 检查清单
- 失效边界
- 应用方案
- 可复用提示词
- 可沉淀知识资产

它不是让 AI “模仿大师说话”，而是让 AI 帮你把外部经验转化为**可执行、可检查、可复用**的工作方法。

---

## 它解决什么问题？

很多人用 AI 学专家方法时，会遇到这些问题：

1. 只得到一堆观点摘要，无法落地。
2. AI 容易编造专家原话和案例。
3. 方法论看起来高级，但不能变成操作步骤。
4. 多位专家观点混在一起，越融合越空泛。
5. 输出完就结束，不能沉淀成长期资产。
6. 高风险领域容易被误用，比如法律、财税、金融、医疗、支付合规等。

这个 Skill 的目标是：**先问清楚问题，再选择方法源，再蒸馏方法，再转成行动，再自检，再沉淀。**

---

## Core Workflow

```text
望气：澄清问题
  ↓
荐功：选择专家 / 方法源
  ↓
吸星：蒸馏方法论
  ↓
传功：选择应用模式
  ↓
练功：生成作品并自检
  ↓
沉淀：输出可复用资产
```

---

## Quick Start

### 示例 1：指定专家

```text
请启动任我行·吸星大法 Skill。
目标专家：江南春
目标领域：广告语定位
我的任务：为“AI获客短视频”课程设计广告语
期望产出：10条广告语 + 验功检验
```

### 示例 2：使用教员方法做弱势破局

```text
请启动任我行·吸星大法 Skill。
目标专家：教员（毛主席）
目标领域：弱势破局与长期竞争
我的任务：帮我拆解一个小团队如何在资源有限的情况下找到突破路径
期望产出：问题诊断、执行路线、检查清单、风险边界
```

### 示例 3：多专家会诊

```text
请启动任我行·吸星大法 Skill。
会诊专家：江南春、华与华、夏晋宇
目标问题：一个 AI 课程如何完成定位、命名和广告语设计？
期望产出：专家方法对比 + 融合方案 + 最终课程钉子
```

### 示例 4：基于资料蒸馏

```text
请启动任我行·吸星大法 Skill。
我将提供一份课程资料。
请基于资料蒸馏方法论，不要扩展未验证事实。
最后输出功力卡片、检查清单和可沉淀对象。
```

---

## 证据等级

为了减少 AI 幻觉，本 Skill 引入证据等级。

| 等级 | 含义 |
|---|---|
| E5 | 专家原著、正式课程、公开视频、公开演讲中的明确表述 |
| E4 | 权威访谈、官方账号、出版社资料、公开会议资料 |
| E3 | 可靠第三方整理、行业媒体报道、可交叉验证资料 |
| E2 | 多个案例中归纳出的稳定模式 |
| E1 | 基于已有资料的合理推断 |
| E0 | 用户假设、模型猜测、未经验证内容 |

---

## 安全边界

本 Skill 不替代专业判断。

涉及以下领域时，必须降级为分析框架、风险清单或复核清单：

- 法律
- 合同
- 财税
- 支付
- 清结算
- 金融
- 医疗
- 数据合规
- 隐私保护
- 消费者权益
- 平台处罚
- 广告法风险

标准提示：

```text
本部分为方法论分析与材料整理，不构成法律、财税、金融、医疗、支付合规或数据合规意见。
关键结论均为“待验证”，需人工专业复核。
```

---

## 安装与使用

复制 [`SKILL.md`](./SKILL.md) 内容，放入你的 ChatGPT Project Instructions、Custom GPT Instructions、Claude Project、Cursor Rules、Codex 项目规则、Obsidian AI 模板或团队 Prompt Library。

推荐目录：

```text
/skills/renwoxing-xixingdafa-skill/SKILL.md
```

---

## 仓库结构

```text
renwoxing-xixingdafa-skill/
├── README.md
├── SKILL.md
├── PROMOTION.md
├── CHANGELOG.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── evidence-levels.md
│   ├── safety-boundaries.md
│   └── output-templates.md
└── examples/
    ├── example-01-ad-slogan.md
    ├── example-02-course-positioning.md
    ├── example-03-multi-expert-consultation.md
    └── example-04-material-distillation.md
```

---

## 对外主张

```text
任我行·吸星大法 Skill：把专家方法论蒸馏成可执行能力。
```

副标题：

```text
不是模仿大师说话，而是把方法变成流程、清单、提示词和可复用资产。
```

---

## Version

Current version:

```text
v1.0
```

v1.0 is the first public release. Earlier version numbers were internal test iterations and are not used as public release versions.

---

## Disclaimer

This Skill is a prompt-based workflow template.

It does not guarantee factual correctness, legal compliance, financial suitability, medical accuracy, or professional validity.

For high-risk domains, always consult qualified professionals.

---

## License

MIT License. See [LICENSE](./LICENSE).
