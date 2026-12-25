# 仓库变更记录

本日志收录报告首次发布、影响关键数字或结论的修订，以及目录、模板和协作流程的调整。错字和排版调整可通过 Git 历史查询。

把新条目连同对应变更一次提交到 `main`，并将条目写在最上方，按日期（YYYY-MM-DD）归档。每条写明改了什么、对读者或作者有什么影响，并链接对应的报告、Issue 或提交。报告勘误还应在正文修订记录中保留原值、新值和修订依据。

## 2026-12-25

- 为国产光刻设备调研的 [Antigravity v1.0](reports/semiconductor-equipment/2026-12-china-lithography-antigravity/README.md#配套文件) 和 [Codex v1.2](reports/semiconductor-equipment/2026-12-china-lithography/README.md#配套文件) 四份附件补齐完成 Agent 和版本号。两版报告各自编号，Codex 的首次发布及两次修订依次为 v1.0、v1.1、v1.2。保留原文件内容与历史版本。[首页](README.md#调研结果)改为进入报告或文件目录，下载由读者在文件页手动发起。同步更新[发布约定](PREFERENCES.md#已确认的长期要求)和[检查清单](templates/pre-commit-checklist.md)。
- 发布[国产光刻设备发布汇总与竞品专利架构分析（Antigravity 独立版）](reports/semiconductor-equipment/2026-12-china-lithography-antigravity/README.md)，单独归档且保留既有版本入口不覆盖旧版。交付[7-Sheet 按技术路线分类的 Excel（首表为扫描-步进投影式，收录 35 条设备含智风起 ZPH700）](reports/semiconductor-equipment/2026-12-china-lithography-antigravity/国产光刻设备调研汇总_Antigravity_v1.0.xlsx)、[13 页含原理图/动画与专利附图对照的 PPTX](reports/semiconductor-equipment/2026-12-china-lithography-antigravity/国产光刻机原理与竞品专利结构解析_Antigravity_v1.0.pptx)及[来源与专利结构证据表](reports/semiconductor-equipment/2026-12-china-lithography-antigravity/sources.md#专利与结构证据)；同步在[专利资料库](materials/patents/README.md)新增 12 件 MinerU 全页转写专利公报与 4 件 2026 年公开网页文字稿（并复用已有 `CN115857281A`），更新[首页](README.md#调研结果)与[报告目录](reports/README.md)。
- 修订[国产光刻设备分类](reports/semiconductor-equipment/2026-12-china-lithography/README.md)，根据容道社产品资料及星空的两件专利，将成像方式与扫描覆盖范围分开。保留 33 条性能记录，补充[20 页原理图解](reports/semiconductor-equipment/2026-12-china-lithography/光刻机的成像与扫描原理_竞品专利图解_Codex_v1.2.pptx)、[Excel 专利索引](reports/semiconductor-equipment/2026-12-china-lithography/国产光刻设备发布与性能汇总_2021-2026_Codex_v1.2.xlsx)和[18 件专利的出处与图文定位](reports/semiconductor-equipment/2026-12-china-lithography/sources.md#专利与结构证据)。其中 16 件附完整公报及逐页稿，另 2 件标为待原件。
- 将[国产光刻设备汇总](reports/semiconductor-equipment/2026-12-china-lithography/README.md)的 33 条记录按技术路线拆成 [9 张 Excel 工作表](https://github.com/OpticsPan/Research_Report/blob/f57fbc110ca78dc7286b277f1c74665d30891f18/reports/semiconductor-equipment/2026-12-china-lithography/国产光刻设备发布与性能汇总_2021-2026.xlsx)。第一张列扫描-步进投影式光刻机，光源单列，另设待核实表。在线表同步分组并[补充分类依据](reports/semiconductor-equipment/2026-12-china-lithography/sources.md#s56)。
- 发布[国产前道与先进封装光刻设备汇总](reports/semiconductor-equipment/2026-12-china-lithography/README.md)，提供[可筛选的 Excel 表格](https://github.com/OpticsPan/Research_Report/blob/7873c456118045e4dd5c1fe357d2a1a861c1efcc/reports/semiconductor-equipment/2026-12-china-lithography/国产光刻设备发布与性能汇总_2021-2026.xlsx)和[逐项来源](reports/semiconductor-equipment/2026-12-china-lithography/sources.md)。收录 18 家厂商的 33 条记录，分别标注新品、发运、验证及资料披露的时间与指标条件。
- 在[首页](README.md#调研结果)增加全部已发布调研的直达链接，最新成果排在最前。把保留历史入口和同步更新顺序写入[长期偏好](PREFERENCES.md)及[提交前检查清单](templates/pre-commit-checklist.md)。

## 2026-11-03

- [两页 ASML 时间轴](reports/semiconductor-equipment/2026-11-asml-product-timeline/ASML_光刻机发展时间轴_2页.pptx)改为展示上市进度：保留已确认的出货季度；其余机型采用官方发布、产品引入、型号公布或最晚已存在的产品记录，并逐项注明时间依据。23 个条目均恢复时间轴定位，只有年份的用全年短横线，`≤` 表示时间上界，NXT:1960Bi 的 2011 / 2013 冲突年份并列显示。继续使用两页、微软雅黑和等比例年份轴，技术参数及其 `NAN` 判定保持上一核查版一致。

- [两页 ASML 时间轴](reports/semiconductor-equipment/2026-11-asml-product-timeline/ASML_光刻机发展时间轴_2页.pptx)按官方来源逐项复核：分辨率改为 CD，套刻标注 SMO / DCO / MMO，产率采用中文。时间节点统一为实际首次出货季度 `YYYY-Qn`，23 个机型条目中确认 8 个季度，其余日期及无法核实的具体型号参数、套刻类型标为 `NAN`。XT:1700i 首次出货从原稿的 2006-Q1 改为 2006-Q2，NXT:1980Di 从 2015-Q4 改为 2015-Q3；依据原厂年报与季度公告，详情及字段来源保留在 PPT 备注。继续保留 2004—2024 等比例轴和微软雅黑，NAN 日期不绑定时间节点。

- [两页 ASML 时间轴](reports/semiconductor-equipment/2026-11-asml-product-timeline/ASML_光刻机发展时间轴_2页.pptx)恢复第一版共用的 2004—2024 等比例年份轴，保留所有原始时间节点坐标，以显示实际时间跨度。仅微调字号、文字位置和连线，原始参数、日期说明及来源备注保持一致。

- [两页 ASML 时间轴](reports/semiconductor-equipment/2026-11-asml-product-timeline/ASML_光刻机发展时间轴_2页.pptx)调整布局：按系列分行、按代际顺序展开，统一日期、机型和三项参数的位置，明确节点间距不代表年份间隔。保留全部 23 个机型条目、微软雅黑及来源备注，本次未重新调整研究数据。

- 新增 [ASML 光刻机发展时间轴（两页 PPT）](reports/semiconductor-equipment/2026-11-asml-product-timeline/ASML_光刻机发展时间轴_2页.pptx)，展示干式与浸没式产品的时间节点、分辨率、套刻和产率；全篇使用微软雅黑，资料来源和指标口径见幻灯片备注。

- [XT:860 晶圆台专项](reports/semiconductor-equipment/2026-11-krf-vs-i-line/xt860-ws-performance.md)经 SciBot 检索和论文读取，追溯 MA＝3 nm 为第三方模型估算，保留重复性资料缺口；把 XT:1000H 实测、其他平台噪声及整机套刻分开列示，并补入[正文](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md#xt860-ma-repeatability)。

- [ASML 报告](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md#optics-and-mounts)恢复 ZEISS 官网具名的 Starlith 400、860 对照图，转回 37 片透镜的 248 nm 图 5。新增[70 件逐片参数](reports/semiconductor-equipment/2026-11-krf-vs-i-line/optical-manufacturing.md)和[欧洲同族公报的 29 页本地 MineU 稿](materials/patents/EP1006387A2/README.md)，区分单面通光高度与双面共同边厚。

- [ASML 报告](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)纠正 Starlith 86X 系列配图，以 865 为目标实机型号；据[德国公报原件与 MineU 全文](materials/patents/DE102024111454A1/README.md)及另一套 i-line 处方，新增[49 件逐片加工几何及复算](reports/semiconductor-equipment/2026-11-krf-vs-i-line/optical-manufacturing.md)。晶圆台新增噪声带宽、热漂、残振和扫描套刻的同项对照。

- [ASML 报告](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)以 ZEISS 0.65 NA i-line 和 0.80 NA KrF 专利图为正文主对照，新增晶圆台平台实测与十项功能比较，移除历史整机样本；[Nikon 设计](reports/semiconductor-equipment/2026-11-krf-vs-i-line/nikon-lens-supplement.md)改为补充。两件新公报的 57 页本地 MineU 稿及原件已入[资料库](materials/patents/README.md)。

- [ASML 产品与研发难度](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)补入两条产品线的研发和出货节点、870 机群 13 周表现、870B 的 7 处硬件及系统升级。逐项区分晶圆台、镜框、控制板、热调节工位与独立机柜，新增 ZEISS、ASML [两件专利原件及本地 MineU 逐页稿](materials/patents/README.md)。

- [光刻机调研](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)以 XT:400M 与 NXT:870 为主样本；区分标准与选配分辨率、ATP 负载及套刻定义，加入 XT:860N 同波长对照。历史样本保留作参照。
- [专利资料库](materials/patents/README.md)补齐两件 Nikon 日本公报，按原始页序用本地 MineU 转写，登记来源、页数、校对范围，并排展示两件专利的物镜剖面。
- [写作偏好](PREFERENCES.md)增加对比报告的并排呈现要求。

## 2026-11-02

- **单分支管理**　将报告写作、PDF 转写、专利归档和后续修订统一到 `main`。原有分支的内容和提交历史已整合，审阅改为[提交前检查](templates/pre-commit-checklist.md)。[整合记录](https://github.com/OpticsPan/Research_Report/commit/7252d63fba69baa5d28c866fa419f23c8f91c919)

- **PDF 来源转写**　将逐页转写、扫描页核对和原件定位纳入研究来源管理。作者按[首页流程](README.md#pdf-来源转写)处理 PDF，审阅者按 PR 清单核对覆盖范围和疑点。[PR #6](https://github.com/OpticsPan/Research_Report/pull/6)

- **报告写作偏好**　将已确认的[五条写作偏好](PREFERENCES.md#行业调研报告写作偏好)用于行业调研报告的撰写与审阅，涵盖摘要、段落、数字口径、图题图注和核算细节的放置。

- **单篇报告偏好**　在[光刻机报告](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md#本篇图表与行文约定)登记柱状图、时间箭头、多参数对照表和专利附图的使用场景，并从用户偏好页提供入口。

- **专利来源归档**　把每件专利的[逐页 Markdown](materials/patents/README.md#独立交付与引用)列为独立交付。光刻机报告的[来源表](reports/semiconductor-equipment/2026-11-krf-vs-i-line/sources.md)已直链两份逐页稿，并标明另两件待补原件。

- **专利原文归档**　补录 [Cymer 脉冲能量控制](materials/patents/EP1019992B1/fulltext.md)和 [ASML 扫描台测量](materials/patents/US6084673A/fulltext.md)两份按 PDF 原页组织的 Markdown，共 50 页。附图和公式可返回原页核对。

- **光刻机报告修订**　补充[官方数据底稿](reports/semiconductor-equipment/2026-11-krf-vs-i-line/official-data.md)和四件专利的技术摘录，加入线宽对照图与研发时间线。按专利实施例将 KrF 物镜最大 NA 从 0.55 改为 0.60，镜片计数维持 29 片。[报告与修订记录](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)

- **资料库**　建立[专利资料库](materials/patents/README.md)和全文转写模板，统一记录 PDF 来源、页码、权利要求和附图编号，方便跨报告复用与核查。

- **报告发布**　新增[KrF 与 i-line 光刻机工程难度对照](reports/semiconductor-equipment/2026-11-krf-vs-i-line/README.md)，分别核对同架构整机指标、投影物镜实施例和研发投入边界，登记板卡及机型级预算的资料缺口。

- **用户偏好管理**　新增[长期偏好登记表](PREFERENCES.md)，记录已确认的变更留痕要求。选题时可补充单篇要求，审阅时按对应范围核对。

- **变更管理**　建立本日志。读者可从[仓库首页](README.md)查看重要更新，提交者需在 [当时的 PR 清单](https://github.com/OpticsPan/Research_Report/blob/7252d63fba69baa5d28c866fa419f23c8f91c919/.github/pull_request_template.md)中核对登记情况。
- **目录与模板**　新增[报告目录](reports/README.md)、[报告模板](templates/report.md)和[来源表](templates/sources.md)，并为选题和审阅提供统一入口。作者可据此准备初稿，审阅者可逐项核查引用与统计口径。[提交 2d309c9](https://github.com/OpticsPan/Research_Report/commit/2d309c95cb8c1c671d766681c77a28b9e24bb497)
- **仓库初始化**　在首页约定选题、撰写、审阅、发布和修订流程，并说明数据口径、引用方式与公开材料的使用要求。[提交 8d6e3ed](https://github.com/OpticsPan/Research_Report/commit/8d6e3ed8f89cd51d609b941166353e0a6ff01344)
