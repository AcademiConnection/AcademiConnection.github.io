# 浙江大学 ZIP Lab 学者关系网络报告集

报告生成时间：2026年9月15日（庄博涵报告）；2026年11月20日（Zhiwei Tang 报告增补）\
调研范围：浙江大学计算机科学与技术学院 ZIP Lab（Zhuang Intelligent Processing Lab），高效 AI / MLSys 方向

---

## 一、实验室概况与调研说明

ZIP Lab（Zhuang Intelligent Processing Lab）由庄博涵百人计划研究员创建并任独立 PI，2020 年始建于澳大利亚蒙纳士大学，2024 年前后随庄博涵全职回国落地浙江大学计算机科学与技术学院，聚焦高效深度学习（模型剪枝、量化、加速）、高效算法—系统协同设计（MLSys）与多模态大基础模型高效化，并以"Zip"系列论文（ZipVL、ZipAR、ZipCache 等）与 SC25-IndySCC 全球总冠军（浙大超算队共同指导）在国内大模型效率方向形成辨识度。本目录依据用户补充提交"老师遗漏 #3"（庄博涵，浙江大学计算机学院/ZIP Lab）及其后续"同实验室其他老师也需要找一下"的需求立项，共完成 2 份独立学术关系网络报告，经"调研子代理撰写 → 独立核验子代理交叉检查 → 主线程修正"流程，逐条对照浙大官方个人主页（person.zju.edu.cn/bohan_zhuang）、ZIP Lab 官网（ziplab.co）及其成员页与论文页、两位学者的个人学术主页（bohanzhuang.github.io、tzw1998.github.io）与官方新闻核实。

关于"同实验室其他老师"的边界：据 ZIP Lab 官网成员页（2026-11-04 更新）分类，实验室除 PI 庄博涵外，仅有 1 位非学生身份成员——列于"Research Fellows"栏的 Zhiwei Tang（标注 DAMO Academy & Zhejiang University）；其余均为博士生（7 名在读）、硕士生（10 余名）与已出站的本科科研助理（RA），不属教师/研究岗，故不单独立档（其代表性成员已在两份报告的"学生培养"章节覆盖）。因此本文档集的教师/研究岗覆盖为 PI + 唯一 Research Fellow 两人，结构与本仓 pku_dair_faculty_network（PI 崔斌 + 骨干副研究员杨智两人）类似。

## 二、报告文件列表

| 姓名 | 职称 | 团队/角色 | 报告文件 |
|---|---|---|---|
| 庄博涵 | 百人计划研究员（ZJU100 Young Professor） | ZIP Lab 负责人/独立 PI；蒙纳士大学 Adjunct Faculty；阿德莱德大学沈春华博士毕业生 | [zju_ziplab_zhuangbohan_network.md](zju_ziplab_zhuangbohan_network.md) |
| Zhiwei Tang（中文姓名公开资料未披露） | 阿里巴巴达摩院研究人员（职级未披露） | ZIP Lab「Research Fellow」（实验室唯一非学生成员）；扩散模型加速 / 高效推理方向 | [zju_ziplab_zhiweitang_network.md](zju_ziplab_zhiweitang_network.md) |

需要说明的边界：其一，提交材料中的"副教授"职称不成立，其浙大官方职称为百人计划研究员；其二，庄博涵与金小刚实验室物理仿真/图形学方向无关（本库金小刚报告原将其误列为该方向 PI，本次已修正为正确口径并加注），其为 ZIP Lab 独立 PI；其三，其本科/硕士院校、博士毕业精确年份、是否入选国家级人才计划等官方渠道未披露，报告均已如实标注；其四，Zhiwei Tang 的中文姓名、达摩院具体职称、浙大人事序列（研究员/博士后/兼聘）与博士学位导师均未取得官方一手证据，报告统一使用"公开资料未披露"口径，不将合著关系推定为师生关系，也不将其描述为 ZIP Lab 既有代表项目（T-Stitch、R-Stitch、WorldAttention 等）的参与者。

## 三、研究方向与圈层结构的整体观察

庄博涵的学术网络呈"阿德莱德师承谱系 + 蒙纳士独立执业 + 浙大平台落地"三段式结构：博士阶段（阿德莱德大学，导师沈春华）确立高效深度学习方向；蒙纳士五年（2020–2024 长聘序列助理教授）独立完成实验室从 0 到 1 的运营，与蔡剑飞（蒙纳士）、谭明奎（华南理工）等形成稳定合作轴；2024 年回国后与导师沈春华形成"师徒同校"格局（沈春华现任浙大求是讲席教授、CAD&CG 全国重点实验室副主任），并通过超算队共同指导（与陈建海、王则可、张寅、何水兵）嵌入浙大系统圈层。产业侧以阿里达摩院深绑定（联合培养学生、代码共建、Qwen 团队合作）为主轴，微软、英伟达为项目级合作，毕业生流向字节 Seed、DeepSeek、阿里达摩院等头部大模型团队，RA 出站至 UC Berkeley、普渡等名校，形成"RA 通道—硕博录取—顶会发表—头部企业/名校深造"的完整人才培养链路。

Zhiwei Tang 则代表实验室的"外部接口型"成员：博士毕业于香港中文大学（深圳）计算机科学（2025.03），本科为中山大学统计学，博士期间工作围绕数学优化（低秩矩阵恢复、联邦优化、零阶优化）与扩散模型（采样加速、推理期对齐、生成安全）展开，主要学术合作者为该校张纵辉教授，产业侧为阿里巴巴达摩院；2025 年毕业后入职达摩院，并以 Research Fellow 身份接入 ZIP Lab，合作产出 RAPID³（ICLR 2026）、K-Forcing（与实验室硕士生 Yuanyu He 并列一作）、Agent-as-a-Router 等。其价值在于把"企业工程约束（高并发批服务、定长输出、兼容现有 serving）"带入实验室选题；但他未署名 T-Stitch、R-Stitch、WorldAttention 等实验室既有代表项目，属同一技术传统下的新分支而非奠基者。两人一内一外、一学术一产业的双核配置，使 ZIP Lab 在"实验室自研"之外多了一条"企业研究院联合作战"的产出通道。

## 数据来源与说明

本报告集所有内容均基于公开网络信息独立调研整理，主要信源包括浙江大学个人主页（person.zju.edu.cn）、ZIP Lab 官网（ziplab.co）及其成员页与论文页、两位学者的个人学术主页（bohanzhuang.github.io、tzw1998.github.io）、Google Scholar、arXiv 论文元数据与会议论文集（PMLR、AAAI OJS）、浙大计算机学院官网新闻及本库既有报告（zju_cadcg 沈春华、zju_arclab 王则可）的交叉印证。庄博涵报告的独立核验环节共修正 7 处问题：ZIP Lab 全称（Zhuang Intelligent Processing Lab，原稿误记"未披露"）、研究方向栏官方口径与论文谱系推断的区分、Weijie Wang 与 MVSplat 的一作归属、RA 出站去向的准确表述、首期浙大博士毕业年份的内部矛盾、R-Stitch 的 venue 标注、Hong Zhou 的机构归属存疑标注；并修正了既有报告 zju_jinxiaogang_jinxiaogang_network.md 中将庄博涵误列为图形学方向 PI 的表述。Zhiwei Tang 报告的独立核验环节修正 8 处："博士期论文末位作者均为张纵辉"的论据错误（UAI 2023 末位为查宏远）、同名论文误收（ICBCBench）、Agent-as-a-Router 与 RAPID³ 的作者名单误列、K-Forcing 实为并列一作、标题"联合培养研究助理"的口径冲突、同名锚点中邮箱比对不成立、湖畔实验室名称规范、RAPID³ 会议归属可升级为 ICLR 2026（ZIP Lab 官方论文页确认）；并回改了庄博涵报告中 Zhangyang Wang 的机构（伊利诺伊大学香槟分校→德克萨斯大学奥斯汀分校）。学生中文姓名除有媒体公开报道者外均为音译，报告已作说明。

如需了解两人的详细学术履历、师承关系、学生培养情况或产业合作细节，请查阅上述独立报告文件。
