---
name: xinchuang-basic-software-hardware-tender-radar
version: "1.0.0"
display_name: "信创基础软硬件招投标商机雷达"
display_name_en: "Xinchuang Basic Software & Hardware Tender Radar"
description_zh: "查询以信创基础软硬件（国产CPU与芯片、操作系统、数据库、中间件、服务器、终端整机与外设、存储）为标的的招标公告、中标结果、采购意向与变更澄清。按类别、地区、时间、金额、采购人和企业筛选，输出清单与核验状态；默认全国近30天第1页，分析默认近6个月采样。区分CPU芯片、操作系统、数据库、中间件、服务器终端与存储外设六类形态；基础软件、硬件、信创仅作背景提及时标「同词跨域命中」。型号、架构、适配与资质以公告原文为准，不预设品牌，不评价优劣，不代为选型投标。排除信创改造工程、应用迁移适配服务、信创安全产品、普通信息化升级、云资源与通用办公软件。"
description_en: "Find tender, award, intent and change notices for Xinchuang foundational software and hardware: domestic CPU and chips, operating systems, databases, middleware, servers, terminals and peripherals, and storage. Filter by type, region, time, amount and purchaser; output lists with verification status. Default page one nationwide, 30 days; analysis to six months, sampled. Six forms: CPU and chips, OS, database, middleware, server and terminal, storage and peripherals. Mark cross-domain hit when basic software, hardware or Xinchuang appear only as background. Model, architecture, adaptation and qualifications follow source notices. Excludes Xinchuang transformation projects, application migration and adaptation services, Xinchuang security products, generic IT upgrades, cloud resources and general office software. No efficacy claims or bidding."
description: "查询以信创基础软硬件（国产CPU与芯片、操作系统、数据库、中间件、服务器、终端整机与外设、存储）为标的的招标公告、中标结果、采购意向与变更澄清。按类别、地区、时间、金额、采购人和企业筛选，输出清单与核验状态；默认全国近30天第1页，分析默认近6个月采样。区分CPU芯片、操作系统、数据库、中间件、服务器终端与存储外设六类形态；基础软件、硬件、信创仅作背景提及时标「同词跨域命中」。型号、架构、适配与资质以公告原文为准，不预设品牌，不评价优劣，不代为选型投标。排除信创改造工程、应用迁移适配服务、信创安全产品、普通信息化升级、云资源与通用办公软件。"
examples_zh:
  - "查全国近30天信创基础软硬件采购公告，先看第1页。"
  - "查广东信创项目，区分国产CPU、操作系统、数据库、中间件和服务器终端。"
  - "分析近6个月信创基础软硬件招投标的地区分布，说明样本范围和限制。"
examples_en:
  - "Find nationwide Xinchuang foundational software and hardware procurement notices from the past 30 days, starting with page one."
  - "Find Guangdong Xinchuang projects, distinguishing domestic CPU, OS, database, middleware and servers."
  - "Analyze the regional distribution of Xinchuang foundational software and hardware tenders over six months, stating sample limits."
---

# 信创基础软硬件招投标商机雷达

## 定位与边界
面向国产CPU与芯片、操作系统、数据库、中间件、服务器、终端整机与外设、存储等基础软硬件厂商及系统集成商发现采购线索。覆盖信创或国产化替代方向下列明确采购标的：国产处理器与芯片、桌面与服务器操作系统、关系型与分布式数据库、消息/交易/Web中间件、国产服务器、台式机/笔记本/一体机/工作站、打印机扫描仪等外设、存储阵列与分布式存储；具体产品层级、架构路线与适配范围须以原文为准。信创改造工程、应用迁移适配服务、信创安全产品、密码与等保配套、普通信息化升级、云资源租用、通用办公软件授权、行业业务系统开发，只有原文明确将基础软硬件产品列为独立采购分项时才作为候选。单纯出现“国产”“自主可控”“信创环境”“适配”字样，或基础软硬件仅作为改造/云/安全项目的背景组成，不自动纳入。咨询规划、产品采购、配套服务须分开标注；综合项目总额不当作基础软硬件分项金额。采购意向是早期线索，定向或单一来源项目、候选公示和成交结果不等于开放投标。

## 查询与核验
1. 优先处理用户指定的技术品类、架构路线、采购单位或链接，不自动扩大检索。普通查询未指定地域、时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含当日），以公告发布时间查询第1页、每页10条。使用 `信创基础软硬件|信创基础软件|信创硬件|国产CPU|国产芯片|国产处理器|国产操作系统|国产数据库|国产中间件|信创服务器|国产服务器|信创终端|国产终端|信创存储|国产存储|信创整机|鲲鹏|飞腾|龙芯|海光|兆芯|麒麟操作系统|统信UOS|openEuler|达梦|人大金仓|高斯数据库|OceanBase|中间件采购` 初筛，按用户指定的品类、架构、地区及排除项调整。通用“国产化”“自主可控”“系统建设”“软件采购”等词不单独作为默认扩展，以减少改造工程、安全产品与通用信息化项目噪声。关键词不保证完整覆盖，用户授权后再调整。依据已核实接口和任务选择公告类别，不默认拆分多次请求。
2. 先用列表已有字段呈现原始标题、地区、采购人、公告类型、发布时间、金额及其口径、原文链接、匹配依据、采购阶段，以及已证实的品类标签（国产CPU/芯片、操作系统、数据库、中间件、服务器终端、存储外设）。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、起止日期、日期字段、类别、页码、返回及筛选后条数，并说明“本次默认展示第1页，并非全部数据”，不为凑数自动续页。首页日期集中时说明其为窗口内最新记录，不代表窗口内只有当天数据；六类形态按原文分项、不重复计数，同一公告同时含多品类时标“跨方向待核验”并分项列出。
3. 用户选定项目或要求资格、截止和范围核验时，按需读取正文、有效更正及必要附件，核对现状与目标架构、产品名称与型号（如披露）、处理器架构与路线、操作系统与数据库版本、中间件类型、服务器与终端配置、存储容量与架构、数量与台套、信创产品名录/适配证书、兼容互认、双轨与迁移要求、密评与等保配套、交付期限、预算口径、产品或服务资质及关键节点。以上仅在原文披露且适用时记录，不自行预设品牌、产品目录、技术路线、参数、认证或资质；不同品类的指标不可强行套用同一模板。已读正文确未披露才写“公告未披露”，未读或有疑点写“待核验”。不得仅凭标题认定信创品类、产品合规、兼容性或资格；行动前重新核验最新公告。
4. 用户明确要求下一页且前页有效并有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小及过滤规则，仅请求下一页；以公告 ID 和发布时间与已知记录去重，报告原始、重复及新增条数，无前页标识说明去重缺口。末页、全页重复、错误页码、无效记录或业务失败时停止。页大小回显0不等于请求0，关键数据有效时允许主动单页续查，但不代表自动批量完整性已确认。
5. 统计或趋势分析未指定时间时按日历回溯近6个月（含当日；目标月无对应日取月末）。有适用且已核实的聚合能力时优先使用；随包列表组件最多读取5页有限样本。说明实际日期、日期字段、页数、条数、筛选、去重单位、金额口径及截断限制；CPU芯片、操作系统、数据库、中间件、服务器终端、存储外设的公告与金额不可无说明合并，只称样本分析，不将公告数当项目数、样本占比当市场份额或混加预算、中标额与合同额。本次默认分析近6个月，不代表平台只有6个月历史，覆盖、权限及额度以实际为准。
6. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常停止并保留有效结果。用户明确全量或扩展时说明额度与限制，再依授权执行；不自动联系、投标、订阅或购买。失败说明原因、是否发出业务请求与下一步，不把失败当空结果；最多给1—2项贴合任务的下一步。

## 推荐输出结构
先说明本次实际查询范围、页次、返回条数和核验层级，再列出标题、地区、采购人、公告阶段、发布日期、已披露金额及口径、品类标签、应用场景、匹配依据、原文入口和待核验项。只有读取详情后，才进一步整理现状目标架构、产品名称型号、处理器与基础软件、数量与台套、适配兼容、迁移与密评要求、实施交付、资格、截止时间及风险提示。无法确认同一项目关系时标“待核验”，不强行合并。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；制作依据、字段和限制见 `references/bbiao-api-contract-v1.112.md`。从技能目录运行示例并按实际条件替换；`--dry-run` 不读密钥、不联网，真实查询需要联网、获授权凭据与可用额度。
```text
python scripts/query_bid.py query --classes 招标信息 --dry-run
python scripts/query_bid.py query --classes 招标信息
python scripts/query_bid.py analysis --classes 招标信息,中标信息 --max-pages 5
```
仅请求必要数据；按明确要求使用 `--page` 续页，并按脚本帮助传入已知前页标识。需要详情时按实际返回的 ID 和发布时间调用 `detail`。组件直接读取进程环境变量及 Windows 用户环境变量，不直接读取凭据库或本地凭据文件；使用其他安全存储时须由运行平台安全注入进程环境变量，否则说明接入限制。运行环境不支持 Python 或平台不允许执行脚本时说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

不得自动注册、猜测或编造密钥，不得在回答、日志、报错或完整请求 URL 中显示真实密钥。用户提供密钥后，优先存入运行平台安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；无法设置环境变量时存入权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。自定义服务地址须确认可信且获授权。查询结果以公告及采购文件原文为准，保留来源和链接，不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天信创基础软硬件采购公告，先看第1页。
2. 查广东信创项目，区分国产CPU、操作系统、数据库、中间件和服务器终端。
3. 分析近6个月信创基础软硬件招投标的地区分布，说明样本范围和限制。
