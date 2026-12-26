# 外贸 B2B 网站架构规划 Skill

群鱼学院 · `v0.14.0` · `$b2b-seo-site-architecture`

给准备新建或改版外贸独立站的工厂、贸易公司和建站团队。把产品目录、关键词原表和同行页面数据交给 Codex，它会规划网站要建哪些页、每页回答什么采购问题、关键词由哪个页面和内容模块承接，并交付可逐页确认的工作台。

已有译站和当地词库时，第一轮按当地材料核需求，第二轮对照英文来源与译站记录。先看中文逐页核对表，再到同一工作台分开选「要建」和「安排优化」。例如原类目补比较区，原型号只做 SEO，询价页保留。确认采用后才生成差异文件。

## 安装到 Codex

复制下面这段话发给 Codex。

```text
请用 $skill-installer 安装群鱼学院的外贸 B2B 网站架构规划 Skill。
https://github.com/QunYu-Academy/b2b-seo-site-architecture/tree/v0.14.0/skills/b2b-seo-site-architecture
请核对版本是 0.14.0，安装完成后告诉我如何调用。此次只安装。
```

离线安装时，下载并解压 ZIP，把整个 `b2b-seo-site-architecture` 文件夹放进 Codex 使用的用户 Skill 目录。内置安装器默认使用 `~/.codex/skills/`，配置了 `CODEX_HOME` 时使用该目录下的 `skills/`。安装后可打开新会话，用 `$b2b-seo-site-architecture` 调用。[安装 ZIP](https://github.com/QunYu-Academy/b2b-seo-site-architecture/releases/download/v0.14.0/b2b-seo-site-architecture-0.14.0.zip) · [SHA-256 校验文件](https://github.com/QunYu-Academy/b2b-seo-site-architecture/releases/download/v0.14.0/b2b-seo-site-architecture-0.14.0.zip.sha256)

本 Skill 可独立安装。脚本使用 Python 3.11 或更新版本的标准库。查表时如需直接读 XLSX，可选装 `openpyxl`，也可以用原表另存的 CSV。同行页面实访需要可用的浏览器。已有的 Ahrefs 或 Semrush 导出可以直接使用，也可先从企业介绍和产品目录做起。

已安装旧版时，先让 Codex 核对安装位置与本机改动，备份后再升级。旧项目按用途沿用登记过的目录，保留原有文件名和编号。

## 英文站与小语种站怎么衔接

先按英文站课程完成建站和 On-page。用[小语种市场与建站规划](https://github.com/QunYu-Academy/b2b-seo-local-market)在独立目标项目建四个目录，用 Codex 全量翻译并核对可编辑预览 A。当地词库和四类原表齐备后，本 Skill 连用两次。

1. **独立规划 B。** 复用当地词号。先核 02 的可比同行，以 01 与 03 补漏，再按 03 的具体排名网址查 04 和当地实页。按采购任务交付当地需求清单，区分页、章节、筛选、参数、暂缓或排除。暂时放下英文导航。
2. **融合为 C。** 通过英文页号和 A 当前记录对照 B。逐页列保留、改造、新增、拆并与去向。交一份工作台，分别确认结构和 SEO，采用后生成差异报告。多页同组时逐页分配需求，避免重复承接。按差异在 A 上改结构，回读后再做 On-page。

[四类数据怎么合、每页怎么分、如何检查采用版](skills/b2b-seo-site-architecture/references/translation-fusion.md)

### 直接复制给 Codex

```text
用 $b2b-seo-site-architecture 接着做德国站。英文站已做好，先核对英文架构和已译的德语站。
查德国 01–04，缺哪家哪张表，告诉我从哪导、存到哪。已有资料直接用。
根据德国买家的需求，对照原有页面，做一份德国站工作台。
列清哪些原页沿用、哪些要改结构、哪些需要新增，以及为什么。建页和 SEO 分开让我确认。
```

[只差一张表时怎么继续](skills/b2b-seo-site-architecture/references/local-market-intake.md) · 面向其他国家时把德国和德语换成自己的目标市场、语言。

## 第一步登记项目资料

在自己的网站项目中打开 Codex。资料可以放在不同目录，优先沿用项目已有位置。四类原件登记在项目根 `AGENTS.md` 的「网站架构资料数据」，方便后续会话在同一站点复用。

| 资料 | 建议保留的字段 |
| --- | --- |
| 01 产品种子词拓词表 | 原始查询、市场或国家库、已有搜索量与关键词难度 |
| 02 同行网站名单 | 可比外贸 B2B 独立站的域名或官网网址 |
| 03 竞品排名关键词 | 同行域名、自然搜索关键词、排名位置及实际排名页面 URL |
| 04 竞品 Top Pages | 同行页面 URL，以及可得的整页流量、排名词数量和导出口径 |
| 企业和产品资料 | 公司角色、产品目录、目标国家和语言、可公开的规格和供货范围 |

改版时也可以给现有网站地址。手头只有产品目录时，先让 Codex 提取种子词、核验同行，再按同行说明分别要导出哪份表。课堂可用较小样本演练，正式规划保留各相关同行可取得的原表和实际覆盖范围。[资料收集与缺表处理](skills/b2b-seo-site-architecture/references/data-collection-guide.md)

```text
请用 $b2b-seo-site-architecture 为当前建站项目准备资料位置。
沿用已有文件，缺的位置放到「网站架构资料」下。请登记产品种子词拓词表、
同行网站名单、竞品排名关键词、竞品 Top Pages 这四类原件，以及现有公司介绍和产品目录。
把用途和实际位置写进根 AGENTS.md 的「网站架构资料数据」。
完成后列出四个位置。等我放好原表再做规划。
```

## 第二步生成工作台

原表到位后，在同一个项目中开始规划。也可直接提供附件、原表路径或旧工作台已收录的资料。

```text
用 $b2b-seo-site-architecture 读取当前项目的「网站架构资料数据」。
目标市场是【国家或地区】，网站语言是【语言】，产品线是【产品】。
请按同行核对排名词和 Top Pages；有缺项就列出同行、报告名、字段和保存位置。
用现有资料规划商业页、导航、模板及各页内容模块。请把每个采购词的归属、
拆页或合并的理由、依赖的企业事实和原表来源写进工作台。
交付可编辑工作台、可离线查看的成果目录和逐页设计简报。这次只做规划。
```

例如，买家既可能按吨位找小型挖掘机，也可能按管沟作业找适用设备。工作台可以把吨位作为产品分类或筛选维度，把管沟作业放到应用方案页，并核对每种吨位是否有足够的独立需求和可展示的产品。若本轮跳过 3 吨独立页，可记录哪些采购词交给总览页的机型对比小节，哪些需求暂缓。

## 拿到结果后怎样操作

1. 打开 Codex 给出的工作台地址。点页面名，查看主辅词、内容模块、竞品 URL、拆并理由和业务资料缺口。
2. 对每页选择「要建」「不建」或「待定」，单独安排「安排优化」。页面不单独建设时，可以指定承接页及小节，也可以记录暂缓。
3. 审阅后告诉 Codex 采用哪版。新增产品或同行资料时，保留已采用版本，另生成修订草案供比较。
4. 继续建站或优化时，在同一个项目提供要用的工作台地址或页号。协作工具可按实际实施结果回写对应进度。

`index.html` 可以离线预览。编辑时打开 Codex 启动的本机工作台，或在支持的 Mac 上双击成果目录里的「打开可编辑工作台.command」。换电脑继续维护时一起保留整个站点项目、根 `AGENTS.md`、`.seo-architecture`、各版工作台及回执。[工作台与项目交接约定](skills/b2b-seo-site-architecture/references/output-contract.md)

## 主要交付文件

| 文件 | 用途 |
| --- | --- |
| `index.html`、`design.html` | 查看架构、词库分析、逐页规划、模板及设计简报 |
| `workbench-handoff.json` | 随工作台保存每版逐页选择、SEO 排期及执行回执 |
| `pages.csv`、`navigation.csv`、`templates.csv` | 查页面职责、父子结构、URL、导航和可复用模板 |
| `commercial-planning.csv`、`keyword-decisions.csv`、`content-modules.csv` | 从原词追到承接页、模块编号、采购答案和拆并决定 |
| `product-attributes.csv`、`design-briefs.md` | 查筛选器、详情字段的单位及来源，交接逐页设计 |
| `research-report.md`、`analysis-index.md` | 回看竞品研究、原始数据、分析文件和待补证据 |

想用合成数据跑通流程，可按仓库示例生成一个小型成果目录。[最小可运行示例](skills/b2b-seo-site-architecture/references/minimal-example.md)

## 接着做页面和内链

已经确定每个页面承接哪些采购词后，可把页号、工作台和企业资料交给 On-page，整理 Title、H1 与可用正文。站点有了可阅读的页面后，再用内链 Skill 找读者从当前段落值得点往的下一页。[群鱼学院 On-page SEO Skill](https://github.com/QunYu-Academy/b2b-seo-onpage) · [群鱼学院网站内链优化 Skill](https://github.com/QunYu-Academy/b2b-seo-internal-links)
