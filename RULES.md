# 学术文献周刊 · 选题与筛选规则

每周一北京时间 09:00 推送，归档每一期的周刊。覆盖上一完整周（周一至周日）首次上线的新论文，另有近期补录、近一年值得补读的精选论文及会议专题，不重复推送同一论文的预印本与正式版，正式版有实质更新时例外并注明。试刊只验证第一版数据与排版，后续随反馈调整。

## 01 · 个性化选题（v2，2026-12-24 已确认）

**A 核心，优先推荐**：无人机极地/海冰/船载/生态科学观测（ice drift, sea ice motion, melt ponds, leads, polynyas, ridges, sea ice deformation），无人机RGB–thermal infrared–LiDAR融合、热红外辐射定标和正射制图；全移动场景摄影测量、动态场景SfM/BA、基于位姿的目标运动估计、精度评价、绝对/相对定位误差、时空标定和传感器同步。优先使用无人机数据，或明确面向无人机/近景测量可迁移的科学与方法论文。

**B 方法，重点跟踪**：摄影测量与CV（image matching, dense matching, feature matching, relative pose, SfM, MVS, bundle adjustment, metric scale, MASt3R/DUSt3R, 3D Gaussian Splatting/NeRF），SLAM/视觉里程计/LiDAR–惯性、GNSS受限环境、跨模态2D–3D匹配、点云配准、在线制图、直接地理定位、水下折射与三维重建、点云赋色、相机–激光–INS标定。优先有代码、数据、独立外部评价或可复现方法。

**C 应用及前沿，少量精选**：林业结构参数、林下遥感与机器人自主感知、无人机科学观测系统与实用传感器、新型地球观测基础模型、跨域泛化、数据融合与可靠性。不泛抓所有AI分割、目标检测和通用深度学习论文。**纯卫星遥感数据处理默认排除，即使主题为极地/海冰；只有其方法在无人机观测中具有非常明确且较高的借鉴价值才例外**，并具体说明可迁移的机制、不同尺度/传感器条件及限制。不因高影响力或主题相同就推荐。排除武器、攻击/拦截与军事任务相关研究。

## 02 · 期刊和会议

核心期刊：RSE、ISPRS JPRS、Journal of Remote Sensing、IJAEOG、IEEE GRSM、GIScience & Remote Sensing、TGRS、Geo-Spatial Information Science、IJDE、JSTARS、Remote Sensing、Drones、The Photogrammetric Record、PFG、IEEE T-RO、Journal of Field Robotics、Nature、Nature Geoscience、Science、Science Robotics、Nature Sensors。

已确认增补：**The Cryosphere、Cold Regions Science and Technology、Earth System Science Data、Geophysical Research Letters、JGR: Oceans、IEEE RA-L、IEEE TPAMI、IJCV**；补充源 Remote Sensing Letters、Journal of Physical Oceanography（只在直接相关时）。会议保留 CVPR、ICCV、ICLR，增加 ECCV、NeurIPS、ICRA、IROS、CoRL、3DV、WACV、ISPRS Congress/Geospatial Week。会议公告与论文集集中发布时专题补录；CVF/OpenReview/IEEE/ISPRS官方记录为准。arXiv 作为提前跟踪，显著标记未经同行评议。

## 03 · 周刊编排与筛选

一屏总览（本周扫描与入选量、方向、必看3篇及理由）→ 8–12篇精选（核心优先，少而精；不足不凑数）→ 每篇英文原标题、中文主题、作者及作者单位（列去重后的各单位，能核实则标注第一/通讯作者与单位对应关系；来源为OpenAlex authorships.institutions / 作者原文，缺失标注未核实，不猜测）、期刊会议、上线日期、DOI/原文、OA与代码/数据链接、中文摘要、与相关研究方向的联系、一个证据局限或值得核查的问题；优先每篇代表性原图或图表链接，能合法直接嵌入则注明图号、来源和许可。无法取图时不仿造实验图；可选用明确标为自绘的方法示意。忠实区分作者报告与编辑判断。

**近一年补读专区（2026-12-24 确认）**：总篇幅仍为每期8–12篇；通常6–9篇上周新文/近期补录，2–3篇近365天发表但值得精读且尚未推送的重要工作，按质量调整、不凑数。优先有重要新方法、成熟开源代码/数据、关键科学结论、可直接支撑研究的文章；不靠引用数量单独排序，不选择已知读过或已推送的文章。每条明确标注原始发表日期和补读原因；与新文分开统计。

评分依据：主题相关性（40）、方法/科学发现价值（30）、可迁移性（20）、证据/可复现性（10），优先级 A 必读 / B 推荐 / C 略读。所有新论文的引文量都很低，不靠引用数决定是否入选。阅读反馈（如必读、收藏、不感兴趣、太偏应用）用于逐期调整。 纯卫星工作先过严格的无人机方法迁移门槛，不符合则不评分、不入选。

## 04 · 数据与归档

主源 [OpenAlex](https://help.openalex.org/api/authentication/)（以ISSN/稳定source ID + 上线日期分页，标题/摘要语义相关性筛选；试刊已验证无Key请求），[Crossref](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) 与出版商用于核对 DOI、日期、摘要和更正；[Scite](https://docs.scite.ai/introduction) 用于未来的引用语境/撤稿核查，不是首期必需。公开接口失败则回退到官方目录和可用学术搜索，报告覆盖缺口。OpenAlex 认证检索已于 2026-12-24 测试通过（HTTP 200）；优先使用安全配置中的 API Key，未能认证时回退到匿名或其他公开来源，不购买服务，不记录或发布密钥。

每周保存固定日期命名的 Markdown 周刊、原始 DOI、分类、日期、摘要与来源，合法复用的图存在相应 assets 目录。检索窗口按北京时间记录；回看至少28天抓索引延迟并跨期DOI/规范化标题/arXiv去重。第0期为2026-12-14至12-20小范围试刊。Markdown 与相对路径图片可直接浏览或离线使用。

## 05 · 公开归档与质量控制

每期发布至 `issues/YYYY-MM-DD.md`，合法复用图片放置于 `assets/YYYY-MM-DD/`；首页 README 追加新期索引（历史记录保留，不重复创建）。公开版本不含私人计划、个人联系信息、内部数据、私有页面链接或密钥。文献作者及其公开署名机构是学术元数据，可以列出。未知作者单位明确标注未核实。数字结论区分作者报告和编辑判断。

原有试刊如实保留初版推荐，不因后续规则调整而悄悄改写；过去一期推荐过的论文按 DOI、arXiv ID 和规范化标题去重。正式版有实质更新才例外，并注明版本关系。
