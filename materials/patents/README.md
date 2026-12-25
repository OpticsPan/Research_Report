# 专利资料库

这里保存专利原始 PDF 的 Markdown 转写。每个公开号使用一个目录，保留国家或地区代码和文献种类代码。多篇报告引用同一公开文本时，共用同一份转写稿。

## 独立交付与引用

每件用于报告的专利单独归档。交付文件为 `materials/patents/<公开号>/fulltext.md`，同目录的 `README.md` 可存研究摘录和引用入口。报告撰写与原件转写分别记录进度。

逐页稿须从封面起标出连续页码，覆盖到 PDF 末页，包括权利要求和纯图页。验收时核对公开号及文献种类、原件链接、总页数、图表和公式是否对应原页。将页数覆盖与文字校对分别记录，OCR 疑点定位到原页。原件尚未取得时在索引登记「待原件」，只完成部分页时登记实际覆盖页码。

## 收录方法

先将目标版本 PDF 下载到本地，再用本地 MineU 按物理页序输出 Markdown。若公开阅读器逐页提供 PDF，可以按原序合本，记录来源、附加的文摘页、总页数和合本校验值，不能将合本指纹当作发行方文件的指纹。

1. 在本目录下新建以完整公开号命名的目录，把[转写模板](TEMPLATE.md)复制到其中，命名为 `fulltext.md`。填写原文标题、申请人、公开日、原文语种和 PDF 来源。
2. 按 PDF 的原文顺序转写全文。在每页起始处用二级标题标记 `## PDF 第 1 页` 等页码，从 PDF 首页起按 1 计数。保留原段落号、权利要求编号及其从属引用、实施例号、图号和表号。如需翻译或解读，另设小节并注明。
3. 表格保留行列、单位和脚注。逐项核对 OCR 容易混淆的数字、负号、上下标和公式符号。识别不清的位置写作 `[待核对：PDF 第 N 页，位置]`。部分转写须注明覆盖页码。
4. 提取的附图放在该公开号目录的 `figures/` 中，在正文对应位置使用相对链接嵌入，并写明原图号、页码和简短说明。
5. 在下方索引登记转写稿。报告引用时，在报告的 `sources.md` 中同时链接转写稿及原始 PDF，并注明具体页码、权利要求、实施例或图表编号。

## 已收录专利

| 公开号与转写稿 | 专利名称 | 转写状态 |
| --- | --- | --- |
| [US6952253B2](US6952253B2/fulltext.md) | ASML 扫描/步进投影与气封浸没式光刻装置 | [公报](US6952253B2/original.pdf)，MinerU 覆盖 21/21 页，部分核对，第 1、4–6、11–13 页，Fig.1–2，Step/Scan 与液槽气封 |
| [US6008500A](US6008500A/fulltext.md) | Nikon 动态隔振反力框曝光掩膜台 | [公报](US6008500A/original.pdf)，MinerU 覆盖 13/13 页，部分核对，第 1–3、9 页，Fig.1 窗框导轨与重心驱动 |
| [US4391494A](US4391494A/fulltext.md) | Ultratech/Hershel Wynne-Dyson 1:1 折反步进光刻机 | [公报](US4391494A/original.pdf)，MinerU 覆盖 17/17 页，部分核对，第 1–2 页，首页光路图与 Fig.1–2 |
| [CN110119070A](CN110119070A/fulltext.md) | SMEE 封装用大视场 -2X 投影物镜与曝光系统 | [公报](CN110119070A/original.pdf)，MinerU 覆盖 22/22 页，部分核对，第 1–3 页，权利要求 1–17，图 1（Ø135 mm，NA 0.14） |
| [CN117130226A](CN117130226A/fulltext.md) | SMEE 全对称 -1X 宽场投影物镜与光刻机 | [公报](CN117130226A/original.pdf)，MinerU 覆盖 16/16 页，部分核对，第 1–3 页，权利要求 1–10，图 1（≤14 片，Ø≤200 mm） |
| [US3748015A](US3748015A/fulltext.md) | Perkin-Elmer Offner 1:1 全反射同心球面镜扫描系统 | [公报](US3748015A/original.pdf)，MinerU 覆盖 8/8 页，部分核对，第 1–8 页，Fig.1–3/6–7，圆弧狭缝与单滑架 1:1 扫描 |
| [US4708465A](US4708465A/fulltext.md) | Canon MPA 1:1 镜面投影扫描曝光装置 | [公报](US4708465A/original.pdf)，MinerU 覆盖 11/11 页，部分核对，第 1–6 页，Fig.1 一体滑架与气浮导轨扫描 |
| [CN116009365A](CN116009365A/fulltext.md) | 智慧星空 365–405 nm 无掩膜 SLM 紫外投影物镜 | [公报](CN116009365A/original.pdf)，MinerU 覆盖 17/17 页，部分核对，第 1–3 页，权利要求 1–9，图 1（12/14 片球面双远心） |
| [US4136459A](US4136459A/fulltext.md) | Karl Süss 掩膜对准机楔形误差补偿头（WEC）定隙规 | [公报](US4136459A/original.pdf)，MinerU 覆盖 5/5 页，部分核对，第 1–5 页，Fig.1 球铰链与 10–200 μm 箔片规 |
| [CN117930602A](CN117930602A/fulltext.md) | 上海图双精密多点距离传感器掩膜对准系统 | [公报](CN117930602A/original.pdf)，MinerU 覆盖 19/19 页，部分核对，第 1–3 页，权利要求 1–8，图 1 |
| [CN119805888A](CN119805888A/fulltext.md) | 合肥芯碁微装 LDI 多相机等距触发对位方法 | [公报](CN119805888A/original.pdf)，MinerU 覆盖 16/16 页，部分核对，第 1–3 页，权利要求 1–8，图 1 |
| [US6334960B1](US6334960B1/fulltext.md) | 步进-闪光纳米压印光刻（SFIL） | [公报](US6334960B1/original.pdf)，MinerU 覆盖 8/8 页，部分核对，第 1–2 页，Fig.1A/1B |
| [CN122982022A](CN122982022A/webtext.md) | 智风起基于虚拟光栅的类莫尔条纹对准方法 | 待原件，保留[公开网页](https://patents.google.com/patent/CN122982022A/zh)的文字稿，权利要求 1–10 |
| [CN123283418A](CN123283418A/webtext.md) | 智风起光刻机三臂滚轮闭环晶圆对中装置 | 待原件，保留[公开网页](https://patents.google.com/patent/CN123283418A/zh)的文字稿，权利要求 1–9 |
| [CN123267585A](CN123267585A/webtext.md) | 米莱芯程 4f 双远心沙姆调焦调平测量系统（FLS） | 待原件，保留[公开网页](https://patents.google.com/patent/CN123267585A/zh)的文字稿，权利要求 1–16 |
| [CN123267405A](CN123267405A/webtext.md) | 米莱芯程 12 片式宽波段离轴对准物镜与系统 | 待原件，保留[公开网页](https://patents.google.com/patent/CN123267405A/zh)的文字稿，权利要求 1–12 |
| [CN115857281A](CN115857281A/fulltext.md) | 整面扫描的接近式方案 | [公报](CN115857281A/original.pdf)，MinerU 覆盖 15/15 页，部分核对，第 2、9–11、13–15 页，权利要求 1，图 1、3、4 |
| [CN116610006A](CN116610006A/fulltext.md) | 整面扫描的投影方案 | [公报](CN116610006A/original.pdf)，MinerU 覆盖 30/30 页，部分核对，第 2、7–9、12–14、16、20、29 页，权利要求 8，图 2、4、13、27 |
| [CN113960894A](CN113960894A/fulltext.md) | 接触与接近曝光 | [公报](CN113960894A/original.pdf)，MinerU 覆盖 12/12 页，部分核对，第 4、5、9 页，图 1–3 |
| [CN114690589A](CN114690589A/fulltext.md) | 全自动接近曝光 | [公报](CN114690589A/original.pdf)，MinerU 覆盖 22/22 页，部分核对，第 8–10、20–21 页，图 1、12、13 |
| [CN119439652A](CN119439652A/fulltext.md) | 接近曝光的调平 | [公报](CN119439652A/original.pdf)，MinerU 覆盖 18/18 页，部分核对，第 4、16–17 页，图 8、9 |
| [US7283236B2](US7283236B2/fulltext.md) | 步进与扫描投影 | [公报](US7283236B2/original.pdf)，MinerU 覆盖 14/14 页，部分核对，第 2、10 页，图 1，Step mode 与 Scan mode |
| [US6154269A](US6154269A/fulltext.md) | 扫描投影 | [公报](US6154269A/original.pdf)，MinerU 覆盖 11/11 页，部分核对，第 2、6、8 页，图 1 与扫描速度关系 |
| [CN101086627A](CN101086627A/fulltext.md) | 步进重复式投影 | [公报](CN101086627A/original.pdf)，MinerU 覆盖 28/28 页，部分核对，第 6、19、26 页，图 5a、14a、14b |
| [CN104076613A](CN104076613A/fulltext.md) | 扫描步进投影 | [公报](CN104076613A/original.pdf)，MinerU 覆盖 14/14 页，部分核对，第 4、10 页，图 1 和 [0002]–[0003] |
| [CN115981113A](CN115981113A/fulltext.md) | 无掩模光学直写 | [公报](CN115981113A/original.pdf)，MinerU 覆盖 12/12 页，部分核对，第 6–7、11–12 页，图 1、3 |
| [CN111316166A](CN111316166A/fulltext.md) | 双光子激光直写 | [公报](CN111316166A/original.pdf)，MinerU 覆盖 17/17 页，部分核对，第 6–8、13 页，图 1 |
| [CN112882353A](CN112882353A/fulltext.md) | 电子束直写 | [公报](CN112882353A/original.pdf)，MinerU 覆盖 12/12 页，部分核对，第 6–8、10–11 页，图 1–3 |
| [CN117761967A](CN117761967A/fulltext.md) | 紫外纳米压印 | [公报](CN117761967A/original.pdf)，MinerU 覆盖 9/9 页，部分核对，第 5、7–8 页，图 1、2 |
| [US20070035731A1](US20070035731A1/fulltext.md) | 掩模对准 | [公报](US20070035731A1/original.pdf)，MinerU 覆盖 9/9 页，部分核对，第 3–4、7–8 页，图 2、3 及 [0025] |
| [US20040156028A1](US20040156028A1/fulltext.md) | 双面投影曝光 | [公报](US20040156028A1/original.pdf)，MinerU 覆盖 16/16 页，部分核对，第 2–4、12–13 页，图 1、2A、2B、3A、3B |
| [US5959784A](US5959784A/fulltext.md) | 大面积投影 | [公报](US5959784A/original.pdf)，MinerU 覆盖 15/15 页，部分核对，第 4–5、10 页，图 3、4 与第二实施例 |
| [CN121680000A](CN121680000A/webtext.md) | 双光子激光直写 | 待原件，保留[公开网页](https://patents.google.com/patent/CN121680000A/zh)的文字稿，网页 [0017]–[0019]，图 1 的文字说明 |
| [CN121091610A](CN121091610A/webtext.md) | 电子束直写 | 待原件，保留[公开网页](https://patents.google.com/patent/CN121091610A/zh)的文字稿，网页 [0067]、[0081]–[0086]，图 2 的文字说明 |
| [US6806942B2](US6806942B2/README.md) | ZEISS i-line 投影曝光系统 | [40 页本地 MineU 稿](US6806942B2/fulltext.md) · [原件](US6806942B2/original.pdf)，图 1 分页拼接；图 2、表 1 已逐面复核并计算 32 件几何 |
| [DE102024111454A1](DE102024111454A1/README.md) | ZEISS 248 nm／NA 0.80 第四实施例 N801 | [36 页本地 MineU 稿](DE102024111454A1/fulltext.md) · [DPMA 原件](DE102024111454A1/original.pdf)，表 9、9A 的 37 行处方、7 个非球面的系数与图 9 |
| [EP1006387A2](EP1006387A2/README.md) | ZEISS 248 nm 图 5 的欧洲同族公开本 | [29 页 MineU 稿](EP1006387A2/fulltext.md) · [原件](EP1006387A2/original.pdf)，第 5 页说明、表 5 第 15–17 页核对 37 片处方及单面 Hmax。 |
| [US6522484B1](US6522484B1/README.md) | ZEISS 高 NA 投影物镜 | [17 页本地 MineU 稿](US6522484B1/fulltext.md) · [原件](US6522484B1/original.pdf)，核对 248 nm 第五实施例、表 5、37 片透镜与末端平板 |
| [US6816325B1](US6816325B1/README.md) | ZEISS 光学元件可调镜框 | [6 页本地 MineU 稿](US6816325B1/fulltext.md) · [原件](US6816325B1/original.pdf)，已核对图 1–3 与权利要求 24–30 |
| [US20060038968A1](US20060038968A1/README.md) | ASML 浸没光刻液体回收 | [14 页本地 MineU 稿](US20060038968A1/fulltext.md) · [原件](US20060038968A1/original.pdf)，已核对图 5、8 与段 0059–0064 |
| [JPH08190047A](JPH08190047A/README.md) | i-line 投影物镜 | [25 页 MineU 稿](JPH08190047A/fulltext.md) · [原件](JPH08190047A/original.pdf)；已核对图 2 与表 1 关键数值 |
| [JP2000056218A](JP2000056218A/README.md) | KrF 投影物镜 | [8 页 MineU 稿](JP2000056218A/fulltext.md) · [原件](JP2000056218A/original.pdf)；已核对图 1 与表 1 关键数值 |
| [EP1019992B1](EP1019992B1/README.md) | 准分子激光脉冲能量控制 | [23 页逐页原文](EP1019992B1/fulltext.md)，附中文摘录 |
| [US6084673A](US6084673A/README.md) | 扫描曝光双台干涉测量 | [27 页逐页原文](US6084673A/fulltext.md)，附中文摘录 |
