# Literature Weekly｜学术文献周刊

[精选样刊 · 第 0 期](issues/2026-12-24-pilot.md) · [创建自己的周刊](#创建自己的周刊) · [配置说明](#配置说明)

用 AI 助手或 Dot 筛选论文，区分作者结论和编辑判断。原刊跟踪无人机科学观测、摄影测量和定位。试刊保留旧版标签与选文。今后仅由所有者另行指定并通过隐私和版权检查后增加样刊，不自动新增或轮换。

正式刊的目标是仅存 Dot 私有空间并私人推送。仓库是声明式模板，无法证明线上任务已切换。原刊所有者请核对[归档替换指令](DOT.md)。克隆不会复制 Dot、权限、额度、凭据、调度或阅读历史。

## 创建自己的周刊

1. 让支持读取文件的助手在个人工作区打开本项目的只读副本。选择[教育示例](profiles/education.yaml)，或填写[空白模板](profiles/blank.yaml)。可直接指定文件，也可在自己的副本中用它替换 [config.yaml](config.yaml)。无需原仓库写权限。
2. 复制下段试跑。[固定候选](demo.yaml)全为虚构，和[预期预览](EXPECTED.md)对照。每次使用仓库外全新目录，不提交输出。
3. 真实检索时将首行改为“联网模式，使用我填写好的 config.yaml，按实际运行日期计算窗口”。授予公开网页和 HTTPS 读取权限，需写文件时只授权预览目录。按 [OpenAlex 文档](https://developers.openalex.org/)在助手的安全设置中配置自己的 OPENALEX_API_KEY，勿贴进提示词。无密钥时仅使用可用匿名或公开来源。先查免费剩余额度，禁止自动付费。核查可用 [Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) 和出版商，全文需要合法访问权限。
4. 手动核对覆盖、样卡和权限后，如需调度，在自己的 Dot 中新建任务，按所选 schedule 填时区、星期、时间和自己的起始日，绑定自己的配置与私有存储，单独确认私人收件人。先测试无推送预览，再自行启用。原刊起始日仅为历史信息。这里没有独立程序、命令行、Pages 或 Actions。

### 单次生成提示词

> 离线演示模式，使用 profiles/education.yaml，以 demo.yaml 的日期与候选为唯一输入，不联网，不读预期答案。
> 读取 RULES.md 和所选配置及其引用文件，按规则生成一次周刊。联网模式忽略演示文件，执行刊源和跨刊两路检索及证据核验。报告实际覆盖、去重、排除理由、待核和入选卡片。仅在仓库外新建的独立私有目录预览，无权限就在本私聊显示。使用空历史，不读旧刊或个人记录，不写历史，不写 GitHub，不创建任务，不发布或推送。

## 配置说明

[通用规则](RULES.md)规定不可覆盖的安全与核验要求。[公共接口配置](sources.yaml)只维护一次。每次只选一个领域文件，禁止与原刊层叠。遇到冲突先停止。

|字段|如何修改|
|---|---|
|schedule、retrieval.coverage|分别设时区与运行时间、最近窗口及两段回看天数|
|retrieval.journals、supplementary_only_if_direct、conference_sources、preprints|填 OpenAlex 来源 ID 与刊名、补充刊 ID 子集、会议官方来源及预印本策略|
|selection.directions、queries、exclusions|填方向、带上下文的检索式、先于评分的排除项。纯卫星门槛和[判断样例](ORIGINAL.md)仅属原刊|
|selection.weights、target_total、suggested_recent、suggested_catchup|设四项百分权重、总篇数及新近和补读区间|
|publication|修改语言、输出格式和配图策略，默认隔离预览，不允许配置开启公开写入|
|history.scope|fresh 表示空历史。持续运行用自己的独立范围名，按本人、刊物与范围隔离。名称不授予访问权，只有核验绑定后才能延续私有历史|

## 授权待定

未见仓库级许可证。本次不授予新许可。建议所有者确认权属后，模板与提示词考虑 MIT，样刊原创文字考虑 CC BY 4.0 并明确署名方式。第三方图片、摘要、数据与论文按各自许可处理，逐项核实来源和例外，未获许可仅链接。公开任何副本前检查个人配置、密钥、历史、缓存、本地数据、附件和提交历史。
