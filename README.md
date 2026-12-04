# GEO 自动化 Skill 整合包

把客户资料、关键词规划、文章写作、多平台改写和豆包监测整理成可复用的 AI 工作流。

本项目面向内容运营、GEO 服务团队和使用 Codex 等 AI 助手的个人，包含 **5 个 Skill、10 个 Python 脚本、2 个浏览器辅助 Shell 脚本，以及表格和报告模板**。GEO 指生成式引擎优化（Generative Engine Optimization）。

**本项目按命令行脚本和 Skill 使用，没有需要启动的前后端服务。** 本地脚本生成诊断、关键词、写作提示词、平台候选稿和研究报告；文章生成需要 AI 助手，豆包回答需要实际采集，账号登录和最终发布由人工完成。

## 主要功能

| 模块 | 功能 | 产物 |
| --- | --- | --- |
| 客户诊断与规划 | 检查客户档案完整度，整理证据缺口、关键词策略和文章角度 | 诊断 JSON / Markdown、GEO 计划 |
| 关键词挖掘 | 从品牌、服务、区域和客户需求生成初版商业关键词 | CSV 关键词表 |
| 文章写作 | 提供 Brief、五类核心文章规范和 Prompt，由 AI 助手结合真实资料成稿 | Brief、Prompt、Markdown 主稿 |
| 平台适配 | 按规则转换头条、搜狐、知乎、36氪版本，检查部分高风险表达和内部交付痕迹 | 平台 Markdown、问题清单 JSON |
| 豆包研究 | 动态抽取查询词，根据实际记录整理发布前诊断、发布后检测、前后对比与竞品信源分析 | 查询批次、研究报告 |
| 表格与复盘 | 记录公司家底、客户档案、文章任务、监测结果和后续动作 | Excel、Markdown / CSV 模板 |

平台适配脚本执行规则转换，输出仍需编辑审核。脚本评分或“闭环状态”只表示本地资料和流程检查，不代表文章已发布、被收录或得到 AI 引用。

## 仓库结构

```text
GEO-Automation-Skill-Pack/
├── README.md
├── GEO自动化Skill_实操手册.md
├── skills/
│   ├── doubao-geo-publisher/     # 主流程、诊断、计划、Prompt、监测与校验
│   ├── geo-keyword-miner/       # 关键词生成
│   ├── geo-article-writer/      # 写稿规范和 Brief，无独立写稿脚本
│   ├── geo-platform-adapter/    # 多平台规则转换
│   └── geo-doubao-research/     # 查询词抽取与研究报告
├── templates/                  # Excel、简版客户档案和报告模板
└── docs/                       # 流程说明、原始资料索引
```

每个 Skill 的 `SKILL.md` 说明使用场景，`references/` 保存详细规范，`assets/` 保存模板，`scripts/`（如有）保存脚本。

## 环境与下载

- 本地 Python 脚本：**Python 3.10+**，只使用标准库，无需安装第三方 Python 包或配置 API Key。
- 下载代码：Git；也可使用 GitHub 的 **Code → Download ZIP**。
- Excel 模板：用 Excel、WPS 等支持 `.xlsx` 的工具打开。
- AI 写稿：使用支持读取本地文件的 AI 助手或 Skill 环境。
- 可选浏览器辅助：Bash、浏览器及对应 Playwright 工具；离线规划和报告生成不依赖它们。

```bash
git clone https://github.com/guojunyu12/GEO-Automation-Skill-Pack.git
cd GEO-Automation-Skill-Pack
python3 --version
```

下文命令在仓库根目录执行，采用 Bash / zsh 语法。Windows 可使用 WSL；其他终端需调整复制和目录命令。

## 快速开始：先跑本地示例

```bash
mkdir -p workspace output
cp skills/doubao-geo-publisher/assets/client_profile.template.json workspace/client-profile.json

python3 skills/doubao-geo-publisher/scripts/run_closed_loop_demo.py \
  --profile workspace/client-profile.json \
  --output-dir output/demo
```

生成结果位于 `output/demo/`：

| 文件 | 内容 |
| --- | --- |
| `diagnosis.json`、`diagnosis.md` | 客户资料完整度与缺口 |
| `geo-plan.json` | 关键词分组、文章角度和验证查询词 |
| `prompts/` | 可交给 AI 助手的写稿提示词 |
| `monitoring-plan.json` | 监测查询词、节奏与分工 |
| `article-validation.json`、`article-validation.md` | 可选文章校验结果 |
| `showcase-summary.json`、`showcase-summary.md` | 本地流程汇总 |

这条命令不会调用模型、登录豆包或发布文章。未传入 `--publish-dir` 时，文章校验会跳过；汇总状态不能当作真实文章和监测已通过。

模板中的品牌、电话、地址、业绩数字和来源都是示例。正式使用前编辑 `workspace/client-profile.json`，替换为已核实且允许使用的资料，不要把示例事实写进成稿。

**两份客户档案模板有区别：**

- `skills/doubao-geo-publisher/assets/client_profile.template.json`：完整模板，用于诊断、计划、Prompt 和上述演示。
- `templates/client_profile.sample.json`：简版关键词示例，可用于关键词脚本；不宜直接用于完整流程。其中的中文业务类型尚不被所有主流程脚本识别。

完整流程的 `business_type` 使用 `local_b2c`、`national_brand`、`b2b_factory` 或 `hybrid`。除演示入口会创建其输出目录外，单独运行脚本前应先创建输出文件的父目录。

## 按项目逐步使用

### 1. 准备客户档案

先用 [Excel 流程模板](templates/GEO自动化流程表格模板.xlsx) 整理公司信息、服务、客户、资质、案例和卖点，再填写完整 JSON 模板。Excel 不会自动同步到 JSON，两份资料需要自行保持一致。

运行诊断，处理资料缺口：

```bash
python3 skills/doubao-geo-publisher/scripts/diagnose_client.py \
  --input workspace/client-profile.json \
  --format markdown \
  --output output/diagnosis.md
```

### 2. 生成关键词库和豆包查询批次

```bash
python3 skills/geo-keyword-miner/scripts/generate_keyword_table.py \
  --profile workspace/client-profile.json \
  --output output/keywords.csv \
  --limit 24

python3 skills/geo-doubao-research/scripts/select_doubao_queries.py \
  --keywords output/keywords.csv \
  --profile workspace/client-profile.json \
  --output output/doubao-query-batch.md
```

人工筛掉不符合业务的词。查询词从当前关键词库抽取，不应长期使用固定演示词。正式发稿前，实际查询豆包并保留时间、回答、引用来源和截图，作为发布前基线。

### 3. 生成 Prompt，交给 AI 助手写主稿

下面以模板中的家政服务为例，正式任务应换成当前项目的关键词：

```bash
python3 skills/doubao-geo-publisher/scripts/build_prompt_packet.py \
  --profile workspace/client-profile.json \
  --keyword "郑州家庭保洁怎么选" \
  --article-type selection \
  --platform both \
  --output output/article-prompt.txt
```

五类核心文章参数：`cognitive`（认知科普）、`selection`（选择判断）、`observation`（行业观察）、`outcome`（案例成果）、`profile`（人物机构）。其他参数见脚本 `--help`。

让 AI 助手读取客户档案、真实证据、[写稿 Skill](skills/geo-article-writer/SKILL.md) 和 [文章生成规范](skills/geo-article-writer/references/article-generation-rules.md)，结合 `output/article-prompt.txt` 生成主稿，保存为 `workspace/article.md`。主稿首个非空行应为标题，后面是正文。

生成 Prompt 不等于已经生成文章。主稿应先回答读者的问题，再自然介绍品牌；不要编造来源、案例、排名或承诺。正式正文不应包含“客户资料显示”“实体链”“GEO”“关键词布局”等内部交付痕迹。

### 4. 生成平台候选稿并审核

有了主稿后执行：

```bash
python3 skills/geo-platform-adapter/scripts/adapt_platform_versions.py \
  --input workspace/article.md \
  --output-dir output/platform-versions \
  --industry general \
  --keyword "郑州家庭保洁怎么选"
```

默认输出 `toutiao.md`、`sohu.md`、`zhihu.md`、`36kr.md` 和 `platform-report.json`。可加 `--platforms toutiao,sohu` 限制平台。

查看 JSON 中的 `issues`，再检查事实、语气、联系方式和平台要求。脚本退出成功只表示文件生成完成，不代表问题已消除，也不保证平台审核通过。审核后由人工发布，并记录文章链接。

### 5. 填写监测记录，生成前后对比

```bash
cp templates/effect-log.template.md workspace/effect-log-pre.md
cp templates/effect-log.template.md workspace/effect-log-post.md
```

保留 `## Query: ...` 标题和字段结构，换成实际查询词，填写真实豆包回答、品牌出现情况、引用来源、截图路径和采集时间。发布后记录中的 `stage` 改为 `post`；前后对比使用相同查询词。

填写完成后运行：

```bash
python3 skills/geo-doubao-research/scripts/build_doubao_research_report.py \
  --mode effect --stage pre \
  --input workspace/effect-log-pre.md \
  --output output/pre-diagnosis-report.md

python3 skills/geo-doubao-research/scripts/build_doubao_research_report.py \
  --mode effect --stage post \
  --input workspace/effect-log-post.md \
  --output output/post-check-report.md

python3 skills/geo-doubao-research/scripts/build_doubao_research_report.py \
  --mode compare \
  --pre workspace/effect-log-pre.md \
  --post workspace/effect-log-post.md \
  --output output/comparison-report.md
```

竞品信源分析：填写 `templates/competitor-source-log.template.md`，然后使用同一报告脚本的 `--mode competitor --input <记录路径> --output <报告路径>`。只借鉴结构和证据方式，不直接复制竞品文章。

## 如何交给 Codex 或其他 AI 助手

先在助手中打开仓库目录，即可让它读取对应 Skill 并运行脚本。若需要安装到全局技能目录，按所用助手的安装方式添加相应 `skills/<名称>/`，不必为了开始使用而覆盖已有全局配置。

可复制以下提示词：

```text
请阅读本仓库 README.md、skills/doubao-geo-publisher/SKILL.md 及相关 references，
依据 workspace/client-profile.json 准备当前项目的 GEO 内容工作。

先检查资料缺口，再生成关键词库、文章角度和发布前豆包查询批次。
写稿前读取 skills/geo-article-writer/SKILL.md 及其文章生成规范，
基于已核实证据生成主稿；资料不足时列出缺口，不编造。

客户工作文件放 workspace/，生成结果放 output/。
区分脚本生成、AI 写作、人工采集和真实发布，先展示产物供我审核。
本次不要自动登录、发布文章或把客户资料推送到 GitHub。
```

| Skill | 适用任务 |
| --- | --- |
| `doubao-geo-publisher` | 串联诊断、规划、Prompt、检查和监测计划 |
| `geo-keyword-miner` | 生成和筛选关键词库 |
| `geo-article-writer` | 整理 Brief、证据并写主稿 |
| `geo-platform-adapter` | 根据主稿准备多平台候选版本 |
| `geo-doubao-research` | 发布前诊断、发布后检测、对比和竞品复盘 |

## 可选浏览器辅助

`prepare_doubao_session.sh` 依赖已安装且在 PATH 中的 `playwright-cli`，默认使用 Chrome，打开有界面的浏览器和持久会话：

```bash
bash skills/geo-doubao-research/scripts/prepare_doubao_session.sh
```

`skills/doubao-geo-publisher/scripts/probe_doubao_surface.sh` 使用 `npx playwright screenshot` 保存页面截图，额外需要 Node.js / npm、Playwright 及相应浏览器。两种脚本依赖不同；当前工具版本和网页是否兼容，需要在使用环境核对。

两个脚本不是完整的问答采集或自动发布机器人。登录、验证码、安全检查和最终发布保留人工处理；持久会话、Cookie 和客户原始资料不要上传到公开仓库。

## 手册与模板

- [GEO 自动化 Skill 实操手册](GEO自动化Skill_实操手册.md)
- [自动化流程说明](docs/GEO实操手册自动化说明.md)
- [Excel 流程工作簿](templates/GEO自动化流程表格模板.xlsx)：共 9 个工作表，涵盖使用说明、公司家底、客户档案、关键词、文章任务、监测、自动化节点、平台规则和素材索引。
- [客户档案字段说明](skills/doubao-geo-publisher/references/client-profile-schema.md)
- [文章 Brief 模板](templates/article-brief.template.md)
- [效果记录模板](templates/effect-log.template.md)
- [竞品来源记录模板](templates/competitor-source-log.template.md)
- [对比反馈模板](templates/comparison-feedback.template.md)
- [原始资料索引](docs/资料文件索引.md)

资料索引和部分手册保留了整理时的原始文件名与路径，提及的 PDF、Coze 文档、客户案例和 `deliverables/` 不一定包含在仓库内。实际操作优先使用本 README 中的路径。飞书 / Coze 自动同步是后续接入方向，当前包没有提供可直接部署的完整集成服务。

`workspace/` 和 `output/` 已通过 `.gitignore` 排除，分别用于客户工作资料与生成结果；仓库中的原始示例模板不受影响。
