# GitHub Agent Skills 精选清单

> 核验日期：2026-12-01。面向系统开发、前后端开发、人工智能、机器学习与大模型工程。
> 这里的 Skill 指带有 SKILL.md 的 Agent 技能及其插件／工作流集合；普通模型框架、MCP 服务和提示词合集不混作同一类。
> 推荐等级是基于来源、内容匹配度和集成成本的编辑判断，尚未逐库安装或跑效果评测。链接与用途依据各仓库 README 核验。

## 先选这几个

| 需求 | 优先选择 | 选择理由 |
| --- | --- | --- |
| 完整软件开发流程 | [obra/superpowers](https://github.com/obra/superpowers) | 需求澄清、计划、TDD、调试和代码审查形成完整流程 |
| 想按需调用工程方法 | [mattpocock/skills](https://github.com/mattpocock/skills) | 技能可组合，适合需求梳理和工程设计 |
| React / Next.js | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel 官方维护，覆盖性能和界面规范 |
| Vue / Vite / Nuxt | [antfu/skills](https://github.com/antfu/skills) | Anthony Fu 的工具链与文档型技能；仍标注概念验证 |
| 后端、数据库 | [supabase/agent-skills](https://github.com/supabase/agent-skills) + [affaan-m/ECC](https://github.com/affaan-m/ECC) | 分别补足 PostgreSQL 和多语言后端工程模式 |
| 安全审查、C/C++、Rust | [trailofbits/skills](https://github.com/trailofbits/skills) | 安全团队维护，覆盖审计、静态分析和测试 |
| 模型训练、微调、Embedding | [huggingface/skills](https://github.com/huggingface/skills) | Hugging Face 官方技能，覆盖数据、训练和模型部署 |
| LLM Agent / RAG / 评测 | [langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) | LangChain 官方，覆盖 LangGraph、Deep Agents 和 LangSmith |
| 科学计算、传统机器学习 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 覆盖科研软件、统计、机器学习和研究流程 |

## 一、系统开发、后端与工程流程

| 仓库 | 来源／形态 | 代表内容 | 适合场景 | 推荐与边界 |
| --- | --- | --- | --- | --- |
| [obra/superpowers](https://github.com/obra/superpowers) | 社区；开发方法与插件 | brainstorming、writing-plans、systematic-debugging、test-driven-development、代码审查 | 新系统开发、复杂改造、难复现缺陷 | **优先**。流程介入较强，小修改可以只选相关技能 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 个人作者；可组合技能 | grill-with-docs、需求澄清、TDD、设计与任务拆分 | 需求不清、接口设计、功能迭代 | **优先**。适合保留团队现有流程、按需补方法 |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 社区；技能、规则、hooks、agents 综合包 | backend-patterns、golang-patterns、django-patterns、springboot-patterns、docker-patterns、deployment-patterns | Go / Python / Java 后端、API、容器与交付流程 | **按栈精选**。原名 everything-claude-code；不同客户端支持程度有差异，建议从 minimal profile 开始 |
| [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills) | 社区；全栈技能与工作流 | 语言、后端框架、基础设施、API、测试、安全和数据／ML 专项 | 多技术栈项目、补齐专项开发知识 | **按需补充**。Claude Code 插件路径明确，其他客户端需核对技能与运行时依赖 |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | Supabase 官方；专项技能 | supabase、supabase-postgres-best-practices | SQL、索引、连接池、锁、RLS、迁移和 Supabase Auth | **优先**。PostgreSQL 指南可单独使用；产品集成部分依赖 Supabase |
| [trailofbits/skills](https://github.com/trailofbits/skills) | Trail of Bits 官方；安全插件市场 | c-review、rust-review、static-analysis、differential-review、property-based-testing、testing-handbook-skills | C/C++ / Rust 审查、内存安全、模糊测试、依赖与 CI 审计 | **优先**。部分任务依赖 CodeQL、Semgrep、编译器或测试工具 |

系统开发的理解：Superpowers / Matt Pocock 解决开发过程；ECC / Jeffallan 补语言与框架；Trail of Bits 补底层代码和安全验证。不要把任何一个综合库视为完整的操作系统、内核或分布式系统专用知识库。

## 二、前端与全栈开发

| 仓库 | 来源／形态 | 代表内容 | 适合场景 | 推荐与边界 |
| --- | --- | --- | --- | --- |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel 官方；专项技能 | React / Next.js 性能、组合模式、web-design-guidelines、React Native、部署优化 | React 页面、请求瀑布、渲染性能、可访问性、组件 API | **优先**。README 展示名称与安装器技能名可能不同，安装前先列出 |
| [anthropics/skills](https://github.com/anthropics/skills) | Anthropic 官方；示例技能 | frontend-design、webapp-testing、mcp-builder、skill-creator | UI 设计、Web 验证、MCP 工具开发、自建 Skill | **优先**。仓库明确用于示范与教育；客户端行为和工具依赖需本地验证 |
| [antfu/skills](https://github.com/antfu/skills) | Anthony Fu 个人维护；部分从官方文档生成 | vue、nuxt、pinia、vite、vitest、unocss、pnpm | Vue / Nuxt 工程、构建、测试与工具链 | **按栈精选**。作者明确标注 PoC，尚未充分测试；个人偏好型规则需与团队规范对齐 |
| [vuejs-ai/skills](https://github.com/vuejs-ai/skills) | 社区实验；Vue 专项技能 | vue-best-practices、vue-router-best-practices、vue-pinia-best-practices、vue-testing-best-practices | Vue 3 Composition API、状态、路由、测试与调试 | **候选**。不是 Vue 官方仓库；README 明确提醒早期实验、内容可能不完整 |
| [openai/plugins](https://github.com/openai/plugins) | OpenAI 官方；Codex 插件示例集合 | build-web-apps、build-ios-apps、build-macos-apps、expo、figma 等目录 | Codex 中选择开发插件、研究插件组织方式 | **Codex 入口**。包含 Skill、MCP 和 hooks 等多种能力，不能把整库当作一个普通 Skill 安装 |

## 三、人工智能、机器学习与大模型

| 仓库 | 来源／形态 | 代表内容 | 适合场景 | 推荐与边界 |
| --- | --- | --- | --- | --- |
| [huggingface/skills](https://github.com/huggingface/skills) | Hugging Face 官方；AI/ML 技能 | hf-cli、hf-mem、huggingface-datasets、trl-training、train-sentence-transformers、huggingface-vision-trainer、huggingface-spaces、huggingface-trackio | SFT 等微调工作、Embedding / Reranker、视觉训练、显存估算、实验跟踪与演示部署 | **优先**。训练任务可能需要 GPU、Hub 权限或云算力；具体训练方法以所选技能为准 |
| [langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills) | LangChain 官方；技能与文档 MCP 插件 | LangChain、LangGraph、Deep Agents、LangSmith 评测与 Harbor 基准工作流 | Agent 应用、RAG、状态编排、可观测性与评测 | **优先**。项目标注早期开发，内容会变；旧版细分技能已存在迁移／重定向，不建议沿用旧清单盲装 |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | K-Dense 维护；科研与计算技能 | scikit-learn、PyTorch Lightning、强化学习、可解释性、贝叶斯、时间序列与科研分析 | 传统 ML、科研实验、统计分析、科学计算 | **按需精选**。原名 claude-scientific-skills；领域很广，先选与你的数据与方法对应的少量技能 |

### 按工作选择 AI 技能

- **RAG / 知识库**：LangChain Skills 处理应用编排；HF 的 train-sentence-transformers 处理检索模型训练；PostgreSQL 部分可补数据库工程。
- **大模型微调**：HF 的 trl-training + huggingface-datasets + hf-mem + huggingface-trackio。
- **目标检测／分类／分割**：HF 的 huggingface-vision-trainer，并核对其支持模型和任务。
- **传统机器学习**：Scientific Agent Skills 中选择 scikit-learn、统计分析、模型解释相关技能。
- **Agent 工程质量**：LangChain Skills 的评测与追踪能力 + 一套开发流程技能。
- **模型演示上线**：HF 的 huggingface-gradio / huggingface-spaces；应用前端再配 Vercel 或 Vue 技能。

Skill 提供流程和工具使用知识；训练框架、GPU、数据集、模型 API 和测试集仍需项目单独配置。

## 四、继续发现技能的入口

| 入口 | 用途 | 如何使用 |
| --- | --- | --- |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 社区技能与相关工具索引 | 先发现，再到每个原始仓库核验；不将整份索引当作已审核的安装包 |
| [skills.sh](https://skills.sh/) | 技能搜索、安装量和分类导航 | 看具体技能的来源与安装量，留意旧名、重复条目和索引滞后 |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | Agent Skills 开放规范 | 自建或迁移技能时核对格式，不属于某一开发领域的技能包 |

## 五、热度与核验依据

热度仅作为发现线索，不等同于质量或安全保证。以下为本次读取页面显示的约数，非实时 API 统计：

| 来源 | 页面显示值 | 核验入口 |
| --- | --- | --- |
| Superpowers | GitHub 约 331k stars | [GitHub](https://github.com/obra/superpowers) |
| Vercel Agent Skills | GitHub 约 35.2k stars；skills.sh 整库约 3.5M 安装 | [GitHub](https://github.com/vercel-labs/agent-skills) / [目录](https://skills.sh/vercel-labs/agent-skills) |
| Anthropic Skills | skills.sh 整库约 4.1M 安装；frontend-design 约 1.2M | [目录](https://skills.sh/anthropics/skills) |
| Hugging Face Skills | skills.sh 整库约 46.5K 安装；hf-cli 约 3.9K | [目录](https://skills.sh/huggingface/skills) |

其他条目本次未取得可一致比较的 Star／安装量，按来源与 README 内容收录，不能据此推断其热度。目录数量可能包含历史技能；当前技能名以源仓库和安装器枚举为准。

**已确认的更名／状态变化：**

- [openai/skills](https://github.com/openai/skills) 的当前 README 明确标注弃用，指向 [openai/plugins](https://github.com/openai/plugins)。保留旧链接用于识别历史教程，不作为新安装首选。
- everything-claude-code 当前指向 [affaan-m/ECC](https://github.com/affaan-m/ECC)。
- claude-scientific-skills 已更名为 [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)。
- antfu/skills、vuejs-ai/skills 和 LangChain Skills 各自声明了概念验证或早期开发状态。

## 六、安装示例

以下是供选择时使用的命令，本次整理**没有安装任何技能**。仅当对应项目已使用该技术栈时选装。

### 使用 Skills CLI 查看并选择

```bash
# 先枚举技能；以实际输出的 name 为准
npx skills add vercel-labs/agent-skills --list
npx skills add huggingface/skills --list

# 交互选择需要的技能
npx skills add vercel-labs/agent-skills
npx skills add anthropics/skills

# Supabase 官方 README 给出的单技能安装方式
npx skills add supabase/agent-skills --skill supabase-postgres-best-practices
```

### Hugging Face

其 README 当前建议从 hf-cli 开始，再按需安装：

```bash
# 已具备支持 skills 子命令的 hf CLI 后
hf skills add trl-training
hf skills add train-sentence-transformers
```

### Claude Code 插件

下面是 Claude Code 内的命令，各选所需，避免一次装入多个完整流程包：

```text
/plugin install superpowers@claude-plugins-official

/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills

/plugin marketplace add langchain-ai/langchain-skills
/plugin install langchain-skills@langchain-skills
```

### Codex 及其他客户端

优先查看所选仓库 README 的当前客户端章节；插件支持和 CLI 版本可能变化。单独的 SKILL.md 通常更容易迁移，hooks、commands、MCP 配置与 agents 运行时需要逐项适配。只复制 SKILL.md 可能遗漏其引用的脚本和资源。

## 七、建议的最小组合

| 工作类型 | 建议先用 | 确有需要再补 |
| --- | --- | --- |
| React / Next.js 全栈 | Vercel + Supabase PostgreSQL 技能 | Anthropic frontend-design / webapp-testing |
| Vue / Nuxt 全栈 | antfu 的对应栈技能 + PostgreSQL 技能 | vuejs-ai 的专项调试／测试技能 |
| Python / Go / Java 后端 | ECC 中对应语言与后端技能 | Trail of Bits 安全审查、Superpowers 或 Matt Pocock 工程流程 |
| LLM 应用 / RAG | LangChain Skills | HF Embedding 训练、数据库与前端技能 |
| 大模型／视觉训练 | HF 对应训练与数据技能 | Scientific Agent Skills 的分析方法 |
| 底层系统与安全 | Trail of Bits 对应 C/C++ / Rust / 测试技能 | 一套需求、调试与评审流程 |

同一个项目先采用一套主要流程；专项知识可以按需叠加。安装前检查 SKILL.md、脚本、依赖及许可证，确认与当前技术栈版本匹配；首次用一个真实小任务验证效果。

## 维护方法

更新清单时重新核验 README、目录和安装器输出，记录更名、弃用及兼容性变化；不要只更新 Star 数。上述推荐是公开资料整理，未复刻或分发各仓库的技能源码。
