---
name: forest-quality-precision-improvement-radar
version: "1.0.0"
display_name: "天然林保护修复招投标商机雷达"
display_name_en: "Natural Forest Protection and Restoration Tender Radar"
description_zh: "查询天然林保护修复、天然林资源保护、天然林管护及明确相关的调查规划、停伐管护、修复抚育、设施物资、监理监测和验收审计等招中标线索。默认全国近30天第1页，按需核验保护修复对象、林班小班与面积、天然林类型、管护责任、作业设计、抚育修复措施、设施设备、工期验收、资质人员和金额口径；区分调查规划、管护巡护、修复抚育、配套采购、监理监测和验收服务，不把普通造林绿化、商业采伐、未明确关联天然林的一般巡护、单纯设备采购或森林防火病虫害项目默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机或保护修复成效结论。"
description_en: "Find tender and award leads for natural forest protection and restoration, resource conservation, forest management, surveys, planning, patrol services, restoration tending, facilities, supervision, monitoring, acceptance, or audit. Default to page one nationwide for the past 30 days. When requested, verify protected targets, compartments and area, natural forest type, management duties, operation design, restoration measures, facilities and equipment, schedule, acceptance, qualifications, personnel, and price basis. Distinguish survey and planning, patrol management, restoration tending, supporting procurement, supervision or monitoring, and acceptance services. Exclude ordinary afforestation, commercial harvesting, general patrols not tied to natural forests, isolated equipment procurement, wildfire prevention, and pest control unless explicitly related. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or outcomes."
description: "查询天然林保护修复、天然林资源保护、天然林管护及明确相关的调查规划、停伐管护、修复抚育、设施物资、监理监测和验收审计等招中标线索。默认全国近30天第1页，按需核验保护修复对象、林班小班与面积、天然林类型、管护责任、作业设计、抚育修复措施、设施设备、工期验收、资质人员和金额口径；区分调查规划、管护巡护、修复抚育、配套采购、监理监测和验收服务，不把普通造林绿化、商业采伐、未明确关联天然林的一般巡护、单纯设备采购或森林防火病虫害项目默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机或保护修复成效结论。"
examples_zh:
- "查询云南近30天天然林保护修复招投标商机，先展示第1页，并按调查规划、管护巡护、修复抚育、设施物资、监理监测和验收服务分类。"
- "核验我提供的天然林保护修复公告，整理保护对象、林班小班、面积与林分类型、管护责任、作业设计、抚育修复、设施设备、工期验收、资质人员和价格口径。"
- "分析天然林保护修复招中标情况，未指定时间时默认近6个月，区分调查规划、管护巡护、修复抚育、配套采购、监理监测和验收审计，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find natural forest protection and restoration tender opportunities in Yunnan from the past 30 days, starting with page one and grouping survey or planning, patrol management, restoration tending, facilities or equipment, supervision or monitoring, and acceptance services."
- "Check my natural forest protection and restoration notice for stated targets, compartments and area, forest type, management duties, operation design, restoration tending, facilities, schedule and acceptance, personnel qualifications, and price basis."
- "Analyze natural forest protection and restoration tenders and awards, defaulting to the past six calendar months when unspecified, separating survey and planning, patrol management, restoration tending, supporting procurement, supervision or monitoring, and acceptance or audit while disclosing coverage and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 天然林保护修复招投标商机雷达

## 定位与能力范围

面向天然林保护修复、天然林资源保护、天然林管护及明确相关的采购公告、中标结果、采购意向和有边界的市场样本。优先处理用户提供的文件或链接；不代替林草政策解释、天然林范围认定、作业设计审查、采伐或用地审批、保护修复成效评价、工程验收或投标资格审查。

- 默认`keyword`为`天然林保护修复|天然林保护工程|天然林保护项目|天然林修复|天然林保护|天然林管护|天然林资源保护|天然林停伐管护|天保工程|天保项目|天然林抚育|天然林质量提升|天然林保护修复作业设计|天然林保护修复监理|天然林保护修复监测|天然林保护修复验收`。竖线为OR；天保、森林管护、抚育和质量提升词可能跨项目，必须核验天然林保护修复用途。
- 区分资源本底调查、林地林分核查、小班区划、规划与作业设计，停伐管护、巡护、标志设施、管护站点及设备物资，封育、补植、抚育、林分结构调整、生境修复等措施，以及监理、监测、绩效评价、审计和验收服务。
- 不把普通人工造林、园林绿化、商业采伐、木材采购、未明确天然林对象的一般管护巡护、保护区或湿地常规服务、森林防火、病虫害防治、单纯设备或服装采购默认归入，除非公告明确其为天然林保护修复分项或配套。
- 深度核验任务与资金来源、保护修复地点、林班小班、面积与权属口径、天然林类型、林种树种、林龄密度与林分状况、管护主体和责任、巡护频次与台账、作业模式、抚育修复工序、设施设备、安全环保、进度节点、管护期和验收要求；不得从项目名称补造面积、人员数量、巡护频次、修复模式或绩效结论。
- 核验成果和交付清单，包括调查表、小班图、规划或作业设计、预算、管护责任书、巡护台账、设施设备记录、施工与抚育记录、监理日志、监测数据、竣工图表、验收材料和归档文件。名称、份数、格式、签章和提交方式只按公告原文记录。
- 核验林业调查规划设计、造林营林施工、管护服务、监理、监测、造价和审计等资质或能力要求，以及项目负责人、林业技术人员、管护巡护人员、业绩、安全和保密要求；不擅自解释资质适用性。
- 分列调查规划、管护巡护、修复抚育、设施设备、苗木物资、人工机械、监理监测、验收审计和税费等金额，保留总价、单价、面积单价、清单、费率、预算、中标及合同口径。`projectMoney`不自动认定为预算、中标价或合同额；不同保护修复任务、林分条件和工作量不直接比价。

## 执行模式与默认范围

1. 找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大到全国查询。列表阶段不为补齐服务要求逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 统计、对比或趋势分析未指定时间时，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 云南
python scripts/query_bid.py analysis --area 云南
python scripts/query_bid.py query --area 云南 --keyword "天然林保护修复|天然林管护|天然林保护修复监理" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用默认值，不连续追问。
2. 将候选按调查规划与作业设计、停伐管护与巡护、修复抚育、设施物资配套、监理、监测评价、验收审计或全过程服务分类，并保留用户原词。对跨项目词依据标题、摘要或正文核验天然林保护修复用途。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、服务阶段与类型、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验按原文整理项目背景、保护修复地点与林分现状、林班小班面积、管护责任、作业设计、巡护台账、抚育修复工序、设施设备、安全环保、成果清单、进度验收、资质人员和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；不同保护修复任务、林分条件、面积、管护年限和工作量不直接比价，样本占比不称市场份额。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先说明地域、实际日期、页次、原始与筛选后条数以及核验层级，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 保护修复范围 | 地点、林班小班、面积、天然林类型、调查规划/管护巡护/修复抚育/采购/监理监测/验收、证据层级 |
| 技术要求 | 管护责任、巡护台账、作业模式、抚育修复、设施设备、技术标准、安全环保和验收；未核验写待核验 |
| 商务要求 | 服务期、节点、人员资质、计费方式、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询云南近30天天然林保护修复招投标商机，先展示第1页，并按调查规划、管护巡护、修复抚育、设施物资、监理监测和验收服务分类。
2. 核验我提供的天然林保护修复公告，整理保护对象、林班小班、面积与林分类型、管护责任、作业设计、抚育修复、设施设备、工期验收、资质人员和价格口径。
3. 分析天然林保护修复招中标情况，未指定时间时默认近6个月，区分调查规划、管护巡护、修复抚育、配套采购、监理监测和验收审计，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、管护成果或历史中标当成资格结论、中标保证、项目获批、采伐合规或保护修复成效；不补造林地权属、天然林类型、小班面积、人员数量、巡护频次、修复模式、审批状态、资质适用性和交付条件。政策、技术标准和平台规则可能调整，行动时以有效采购文件、林草主管部门要求及专业人员意见为准。
