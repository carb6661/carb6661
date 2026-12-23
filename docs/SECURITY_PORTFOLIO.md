# 安全项目演示与核验

以下项目是公开工程实践，不作为商业项目经验或真实事件处置经历。命令从相应项目目录执行，安装依赖以各仓库 README 为准。

当前深入建设的主项目是 [Compliance RAG Assistant](https://github.com/carb6661/compliance-rag-assistant)，优先展示真实业务闭环、实验反例与[设计复盘/简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)，而不是用仓库数量替代能力证据。

## Archive Ingest Guard：不可信归档与文件系统边界

[仓库](https://github.com/carb6661/archive-ingest-guard) · [12情境证据](https://github.com/carb6661/archive-ingest-guard/blob/main/examples/expected.json) · [测试](https://github.com/carb6661/archive-ingest-guard/blob/main/tests/test_archiveguard.py) · [问题与最终方案](https://github.com/carb6661/archive-ingest-guard/blob/main/docs/TECHNICAL_DEEP_DIVE.md) · [威胁模型](https://github.com/carb6661/archive-ingest-guard/blob/main/docs/THREAT_MODEL.md)

Python3.11–3.13、纯标准库，从仓库根目录运行：

```bash
python -S -X utf8 -m unittest discover -s tests -v
python -S -X utf8 -m archiveguard demo
python examples/make_bundle.py
python -X utf8 -m archiveguard check output/synthetic.zip
python -X utf8 -m archiveguard extract output/synthetic.zip output/new-private-container
```

Windows/Python3.12.8本地106项注册测试，105通过、1项真实符号链接创建因权限跳过；没有把跳过记为通过。[首次发布CI](https://github.com/carb6661/archive-ingest-guard/actions/runs/39974907963)对应eea141b，Windows/Linux × Python3.11/3.12/3.13六组均106项通过、无跳过，12情境全部重放；CI允许创建的真实目录symlink用例也通过。良性ZIP368字节，输出2文件/132字节。

可展示AppSec/安全开发的不可信路径、NUL原名、设备/流/大小写前缀冲突、声明与实际解压预算、先校验再写、全新容器独占、私有暂存与payload发布、故障回滚和证据最小化。后续成员CRC失败时不发布首个文件；已有目录/文件与竞争创建者的marker保持原状；清理失败明确返回error而非宣称回滚。微型坏路径只检查元数据，不运行有漏洞基线、不写出隔离区外。

明确只支持保守ASCII路径，中文正文可保留；高压缩率正常文本可能被拒绝。后缀不是内容验证：txt包裹ZIP的案例仍获准隔离，不阻止恶意Markdown/CSV/提示词。无HTTP上传、杀毒、强CPU/内存沙箱、抗恶意本地竞态或崩溃持久事务；尚未与Compliance RAG跨仓库集成，不冒充完整RAG系统。公开文件为原创代码与合成数据。

## Webhook Replay Lab：可信回调与事务幂等

[仓库](https://github.com/carb6661/webhook-replay-lab) · [10情境报告](https://github.com/carb6661/webhook-replay-lab/blob/main/examples/report.json) · [测试](https://github.com/carb6661/webhook-replay-lab/blob/main/tests/test_webhooklab.py) · [威胁模型](https://github.com/carb6661/webhook-replay-lab/blob/main/docs/THREAT_MODEL.md) · [故障与重试手册](https://github.com/carb6661/webhook-replay-lab/blob/main/docs/OPERATIONS.md)

安装requirements.lock后，从仓库根目录运行：

```bash
python -X utf8 -m webhooklab demo
python -X utf8 -m webhooklab live-smoke
python -X utf8 -m pytest -q
```

Windows/Python3.12.8实际78项测试通过。真实回环HTTP状态[201,200,401,409,401,201]，最终2个回执/计数器8；固定10情境另验证轮换、发送方命名空间及重新打开DB。20个相同并发请求只产生1次新增，20个独立事件不丢增量；测试覆盖两表间故障回滚、提交后异常与同ID重试恢复历史ACK。

[首次发布CI](https://github.com/carb6661/webhook-replay-lab/actions/runs/39627078032)在Windows/Linux × Python3.11/3.12/3.13六组环境全部通过，包含78项测试、依赖检查、固定报告与真实回环HTTP；对应提交80492a7。

可展示AppSec/API消息认证、raw body与元数据覆盖、时间窗口/提交检查、稳定发送方命名空间、SQLite原子幂等、最小审计与故障解释。HMAC覆盖key id/时间/事件ID，防止仅改未认证元数据绕过去重；回执与本地合成效果在同一事务，不把内存集合当持久幂等。

WHLAB v1是原创本地教学协议，不兼容Stripe/GitHub，不处理真实付款或外部效果。HMAC不是加密或不可抵赖签名；HTTP500不证明未提交，审计null表示不能确认；重复ACK是历史结果，不是当前计数查询。无在线撤销、生产TLS/限流/持久审计或跨主机exactly-once，不包装成生产支付经验。

## Incident Timeline Lab：多源事件时间与证据解释

[仓库](https://github.com/carb6661/incident-timeline-lab) · [未修正假设报告](https://github.com/carb6661/incident-timeline-lab/blob/main/examples/report-uncorrected.json) · [校准假设报告](https://github.com/carb6661/incident-timeline-lab/blob/main/examples/report-calibrated.json) · [测试](https://github.com/carb6661/incident-timeline-lab/blob/main/tests/test_incidenttime.py) · [调查手册](https://github.com/carb6661/incident-timeline-lab/blob/main/docs/ANALYST_RUNBOOK.md)

Python3.11+，纯标准库，从仓库根目录运行：

```bash
python -X utf8 -m incidenttime examples/uncorrected --format json
python -X utf8 -m incidenttime examples/calibrated --format json
python -X utf8 -m unittest discover -s tests -v
```

Windows/Python3.12.8实际45项测试通过。两组原创合成案例各3来源、6事件、5项指定比较，原始JSONL摘要相同；终端修正−120秒后，一项关系从after变为不能判定，一项从after变为before，校准组仍有2项indeterminate。不是执行真实设备校时或处理真实入侵。

[首次发布CI](https://github.com/carb6661/incident-timeline-lab/actions/runs/39268453568)在Windows/Linux × Python3.11/3.12/3.13六组环境全部通过，包含45项测试、依赖一致性检查和两组CLI重放；对应提交9fbaa94。

可展示SOC/IR的时钟误差分析、UTC/显式偏移、闭区间比较、行级摘要与定位、严格输入、只读快照和整体失败语义。与Auth Log Triage的认证阈值告警不同，这里不检测攻击；与文件完整性监测不同，这里摘要绑定分析输入，不扫描文件变更。

必须解释校时/误差是未自动核验的分析假设；显示排序不等于因果；相交连通组不等于所有成员两两重叠。摘要不证明真实性或法律证据链，规范化JSONL不能冒充原生EVTX/pcap保全。工具不联网、不执行日志，不上传真实个人/客户记录。

## Workflow Trust Auditor：DevSecOps与CI信任边界

[仓库](https://github.com/carb6661/workflow-trust-auditor) · [修正前报告](https://github.com/carb6661/workflow-trust-auditor/blob/main/examples/report-before.json) · [修正后报告](https://github.com/carb6661/workflow-trust-auditor/blob/main/examples/report-after.json) · [测试](https://github.com/carb6661/workflow-trust-auditor/blob/main/tests/test_workflowguard.py) · [威胁模型](https://github.com/carb6661/workflow-trust-auditor/blob/main/docs/THREAT_MODEL.md)

安装requirements.lock后，从仓库根目录运行：

```bash
python -X utf8 -m workflowguard examples/before.workflow --format json --fail-on none
python -X utf8 -m workflowguard examples/after.workflow --format json
python -X utf8 -m workflowguard . --format json
python -X utf8 -m unittest discover -s tests -v
```

Windows/Python3.12.8实际43项测试通过。原创合成配置6项发现→修正后0匹配，报告精确重放；共7条规则，缺失权限声明由另一个测试验证。位置包含文件、job、行号、结构路径与输入摘要，不回显脚本原文；坏批次不输出部分报告。审查本身不联网、不执行工作流、不修改输入，依赖安装需要网络。

[首次发布CI](https://github.com/carb6661/workflow-trust-auditor/actions/runs/39035514199)在Windows/Linux × Python3.11/3.12/3.13六组环境全部通过，包含43项测试、依赖检查及自身工作流/修正后样本审查；对应提交7a64230。

可讨论顶层/job权限覆盖、令牌最小权限、PR到特权checkout/runner边界、直接依赖SHA固定、有界YAML事件/节点、CI退出码和敏感输出最小化。明确展示if:false仍命中的保守误报，以及下标表达式未识别的漏报；不是完整表达式污点引擎、GitHub schema、lockfile/传递依赖审计或执行利用证明。新版checkout保护可能实际阻断风险配置；0匹配不是安全证书。

## RAG Document Authorization Lab：对象权限与租户隔离

[仓库](https://github.com/carb6661/rag-document-authz-lab) · [修复前后报告](https://github.com/carb6661/rag-document-authz-lab/blob/main/examples/report.json) · [矩阵与API测试](https://github.com/carb6661/rag-document-authz-lab/blob/main/tests/test_lab.py) · [威胁模型](https://github.com/carb6661/rag-document-authz-lab/blob/main/docs/THREAT_MODEL.md)

安装仓库 requirements.lock 后运行：

```bash
python -X utf8 -m doclab experiment
python -X utf8 -m pytest -q
python -X utf8 -m doclab.live_smoke
python -X utf8 -m doclab.race_diagnostics
```

0.3版保留16组对照共32次固定请求；Windows/Python3.12.8 本地200项测试通过。真实回环HTTP除读取/列表/检索隔离，还验证评分中版本变化409、重新检索版本2成功、评分中撤销401且无原hits。

[0.3竞态修正报告](https://github.com/carb6661/rag-document-authz-lab/blob/main/docs/REVOCATION_CHECKPOINTS.md)记录四项修复前后证据：评分中撤销、版本变化、仅归属变化，以及认证后写入前撤销。方案为锁内写入会话检查及成功响应发布前会话/当前权限/版本复核，固定会话→文档锁顺序。新增36项回归，也明确验证提交后撤销可返回401但修改保留，审计mutation_committed区分副作用；最终检查后仍有发送窗口，不能撤回已发送数据。

[0.2历史技术深挖](https://github.com/carb6661/rag-document-authz-lab/blob/main/docs/TECHNICAL_DEEP_DIVE.md)保留五项旧版问题：重复JSON/关键头、异常审计遗漏、空ASGI帧积累及过期会话清理。未授权对象不进入评分的回归保持；0.2评分中撤销仍200的旧限制已由0.3发布检查缩小，不再当作当前版本预期。

[0.3版CI](https://github.com/carb6661/rag-document-authz-lab/actions/runs/39034667745)在 Windows/Linux × Python3.11/3.12/3.13 六组环境全部通过，包含200项测试、16组对照、依赖检查及真实回环HTTP竞态验证；对应提交5138e18。

[0.2版CI](https://github.com/carb6661/rag-document-authz-lab/actions/runs/38830703117)在 Windows/Linux × Python 3.11/3.12/3.13 六组环境全部通过，包含164项测试、16组对照与真实回环HTTP；对应提交9632b64。

[首次发布CI](https://github.com/carb6661/rag-document-authz-lab/actions/runs/38735835633)在 Windows/Linux × Python 3.11/3.12/3.13 六组环境全部通过，包含测试、对照实验和真实回环HTTP；对应提交5408e89。发布前扫描的3项疑似凭据经逐项审查为运行时变量赋值，具体记录见该仓库验证说明，不把扫描描述为零匹配。

可讨论认证与对象授权的区别、可信身份来源、角色×对象×动作矩阵、列表一致性、受保护字段拒绝、锁内版本检查、认证/提交/发布时点、审计副作用语义，以及统一404不等于消除时间侧信道。审计不保存令牌、摘要或正文。

只使用合成内存数据；关键词检索不等于语义RAG，短期会话不是生产IdP，无持久化/共享授权/生产性能承诺。缺陷版仅进程内对照，不开放外部目标或删除功能。接入真实向量库后需重新验证授权，不把本实验通过当作下游无泄漏证明。

## Compliance RAG Assistant：可持久更新的合规证据问答

0.14增加 `POST /v1/evidence`，普通读者可核对当前获准引用的精确原文、行号及同块上下文。合成案例在“回放记录保留46天”前后写有隔离演练限制，reader完整来源读取403，原文核验200，隐藏来源、换版旧引用和撤权后404。新接口复用任务额度和SQL来源授权，发布前复核修订。 [接口与资产边界](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/EVIDENCE_REPLAY.md) · [流程报告](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/evidence-replay.json) · [复盘与简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)

658项本地测试通过，含35项新增专项。Unicode坐标、行号、高亮、相邻安全类截断、隐藏元数据损坏、凭据轮换、换版与恢复、读取只读及撤权复核均有回归，真实Uvicorn HTTP验证200/404，wheel导入确认路由及schema。可展示对象授权、证据溯源和版本一致性。样例为AI辅助原创合成，来源真实性及条件语义需独立人工核对。

提交 `94f9e83` 的Windows/Linux × Python3.11/3.12/3.13六组工程CI成功，包含新原文核验流程和原校对及问答诊断。 [0.14 CI记录](https://github.com/carb6661/compliance-rag-assistant/actions/runs/51241244750)

0.13 用离线双人校对发现评测草稿的错误参考答案。公开潮池案例的原草稿引用交接记录的45天，两份模拟评审都选归档目录的90天，比较器标出草稿分歧。五题结果为1题接受，另有待定、答拒分歧、锚点分歧和草稿分歧各1题。工程证据包含原文与范围绑定、问题包指纹、完整提交、不覆盖写入和敏感内容隔离。[操作手册](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/QUALITY_REVIEW.md) · [五题报告](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/quote-review.json) · [复盘与简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)

623项本地测试通过，含20项新增专项。wheel内CLI可复现退出3和报告。获许可的私有草稿走本地抽取，测试用合成资料验证在读取生成设置前拒绝LLM路径。标注为AI辅助模拟提交，审阅独立性、身份和证据完整性由组织者核对。

提交 `23a8440` 在Windows和Linux的Python 3.11、3.12、3.13六组环境各通过623项测试。六组均复现合成校对门禁退出3及原问答质量诊断，工程CI成功表明两份诊断可重放。[0.13 CI记录](https://github.com/carb6661/compliance-rag-assistant/actions/runs/50738340120)

0.12：[条件原文、API、升级](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/FACT_CONTEXT.md) · [真实ASGI/SQLite合成重放](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/fact-context.json) · [19项专项](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_fact_context.py) · [背景、问题、解决方案与简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

[0.12功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/50603418641)对应 `6285dba`，Windows/Linux × Python 3.11/3.12/3.13六组各603项通过。六组都重现了原18题中6条不受支持的回答及质量诊断 `FAILED`；工程CI通过不表示该语义门禁通过。

可展示安全资料治理与条件证据合同：先来源授权、再资料范围和条件选择、最后判冲突和发布前复核。原合成示例把72小时和6小时判冲突；重审条件后可按两种状态分别引用。漏选、无同键证据、同键逐字文本不一致时整组拒答，不从未标条件卡回退。隐藏来源不参与决策，第6条候选也检查。603项本地测试通过；旧真实HTTP、真实本地BGE恢复回归与新ASGI专项分别验证。schema6不改旧卡片；必须停旧读写，旧程序重开新库拒绝，恢复仍清审批。条件键和坐标是AI辅助合成审核计划，不能证明真实状态、完整语义或独立人审；未调用真实LLM，旧18题仍仅拒2/8。

```bash
python -X utf8 -m compliance_rag.fact_context_demo
python -X utf8 -m pytest tests/test_fact_context.py -q
```

0.11补知识库私有恢复：[流程/信任边界/CLI/切换清单](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/RECOVERY.md) · [合成证据](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/private-recovery.json) · [46项专项](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_recovery.py) · [复盘与简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

完整584项本地测试，实际SQLite/WAL/ASGI及真实CLI子进程：一致快照、严格manifest/摘要/外键/历史边界、复制后重校验、全新目录与最终发布；恢复切换instance，清读ACL/字段/trace并同事务追加恢复事件，保留原文/块/向量和历史。备份revision3后原库撤权到4，恢复也到4但身份不同，旧三个ETag412/审计游标409；重授ACL后还需字段重审才返回21天。审计前后故障回滚、满额与回执失败不发布，4个竞争恢复仅1个创建者。可选真实512维BGE在禁socket/DNS下验证实际向量/模型身份保留，重授前三检索模式全拒，重授后hit/score相同。

可展示安全数据生命周期、撤权/维护epoch、事务故障恢复及可核验运维能力。仅本地可信私有bundle，含全部资料与授权摘要，不是恶意SQLite沙箱；无加密/自动隔离旧服务/选主或硬RPO/RTO，外部身份策略需人工复核，maintainer/可信SDK仍可读全库。10,000事件上限仍阻断恢复新增事件，正式归档待做；AI辅助原创合成实验，非生产灾备/真实LLM/独立人工效果，旧18题拒答2/8不变。

[0.11功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/49270949487)对应b973389，Windows/Linux × Python3.11/3.12/3.13六组各584项通过、pip check通过，新恢复演示及旧真实HTTP流程通过；旧18题质量诊断仍FAILED。106个拟公开文件扫描11条匹配逐项核查为运行时生成/配置引用/合成测试，无真实凭据或受限资料上传，不写成0匹配。

```bash
python -X utf8 -m compliance_rag.recovery_demo
python -X utf8 -m pytest tests/test_recovery.py -q
```

0.10处理单位表达与证据派生值：[合同/语法/API/边界](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/DURATION_COMPARISON.md) · [合成报告](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/fixed-duration.json) · [59项专项](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_durations.py) · [背景/问题/方案/简历](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

默认literal保持，客户端每字段显式fixed-duration才按有界语法/精确有理数对齐72小时与3天、90分钟与1.5小时；原quote/value不改写，规范量为字符串分数。完整538项本地测试、真实HTTP合成180天换算，ASGI+SQLite验证多来源、月单位不可比较整组拒答、隐藏来源及第6候选、精度/JSON边界与撤标清空。数据库schema5和旧记录保持，无新依赖/迁移；真实BGE只回归，未调用真实LLM。

可展示AI业务合同、输入校验、证据/派生数据分离和授权前置。固定天不是日历天，数量相同不证明两个要求等价；明确保留操作者截掉“至少”等条件时仍接受的限制例。新资料/计划AI辅助原创，非独立人工或生产质量评测；旧18题仍2/8拒答，字段语义/独立审核/IdP/归档与恢复仍待做。以下为历史成果。

[0.10功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/48965755343)对应a88e3ea，Windows/Linux × Python3.11/3.12/3.13六组各538项通过，pip check/新单位演示及原真实HTTP流程通过；旧18题门禁仍FAILED。101个拟公开文件有11处扫描匹配，逐项确认运行时生成/引用或合成测试，无真实凭据字面量，不写成0匹配。

0.9把材料核验变为显式字段合同：[设计/API/使用/升级](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/STRUCTURED_FACTS.md) · [合成证据](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/structured-facts.json) · [39项专项](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_facts.py) · [背景/问题/方案/简历](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

维护者标记来源块中的证据/值区间并定义subject/property，服务端切片生成值/引用与scope，不接受客户端自报答案；SQL先来源授权，全字段覆盖且无字面冲突才返回supported。标记集合独立CAS/ABA、revision/审计同事务、正文/配置换版及删除重建清除。完整479项本地测试，真实SQLite/ASGI新灯塔流程完整返回21天/150天，缺失/部分/错范围/授权冲突均空answers；实际Uvicorn HTTP标记→来源授权返回180天→换版清1卡→删除后5事件。真实BGE仅回归，未调用真实LLM。

可展示AI业务合同、来源授权、证据生命周期和事务一致性。此模式要求显式字段，不做自然语言映射、不证明操作者标签/否定/条件语义或来源真伪；新计划AI辅助原创，非独立人工审核，不把演示写成消除幻觉或旧18题效果提升。原自由问答仍仅拒2/8，真实IdP、归档/恢复、独立审核仍待做；schema5只验证临时迁移，没有改用户私有库。以下为历史成果。

[0.9功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/47608076509)对应9943c55，Windows/Linux × Python3.11/3.12/3.13六组各479项通过，pip check、新字段演示和原真实HTTP流程通过；旧18题门禁仍FAILED。95个拟公开文件有11处扫描匹配，逐项确认运行时生成/环境读取/设置引用/合成测试，无真实凭据字面量，未写成0匹配。

0.8继续深化资料治理：[同事务维护记录/分页/导出/升级](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/MAINTENANCE_AUDIT.md) · [固定合成证据](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/maintenance-audit.json) · [55项专项回归](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_audit.py) · [背景/问题/方案/简历](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

来源创建/实际替换/删除/读ACL替换与事件同SQLite事务，API actor由认证lease注入、本地调用标local；前后摘要及读者列表保留且不复制正文/凭据。440项本地测试：四类事件插入前后故障全量回滚、并发CAS/容量、独立schema3无回填迁移/回滚、伪造actor及提交后响应失败。真实Uvicorn回环HTTP导出删除后4事件；52事件实际ASGI按50+2分页，固定上界排除后续提交，失败/超限导出不覆盖文件。

可展示AppSec数据治理、事务一致性、证据生命周期和私有运维边界。真实BGE禁止socket/DNS下重跑旧开发集及来源ACL，原效果保持，未调用真实LLM。仅已提交维护，不是失败尝试日志/IdP/WORM；数据库管理员/旧写者能绕过，10,000事件上限后实际写入阻塞，无自动归档。18题6个不充分返回和质量门禁失败未修复，AI合成标注不作独立评测；未迁移用户工作区私有库。以下0.7及更早保留历史成果与当时限制。

[0.8功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/45423348444)对应6c8f826，Windows/Linux × Python3.11/3.12/3.13六组各440项通过，pip check、新审计实验及原真实HTTP流程通过；18题质量诊断仍明确FAILED。CLI默认100条/最多100页以匹配默认120次/分钟额度；89个拟公开文件扫描11处匹配逐项核查，无真实凭据字面量，不写成0匹配。

0.7继续深入RAG事实支持与质量工程：[设计/运行/评分合同](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/QUALITY_EVALUATION.md) · [逐题报告](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/quote-quality.json) · [55项评分/重放/比较测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_quality_eval.py) · [背景/问题/方案/简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

新增4份原创合成手册/18题（10有答案/8无答案），来源清单和原文摘要绑定scope及逐项事实锚点，目标只接收AskRequest。评分分离检索、完整事实引用、语义拒答和操作故障；空引用不算引用有效，模型未配置/超时不算正确拒答。可保存本地原始观测重评分、逐题比较改进/退化，指纹/完整清单阻止换题删题后直接比较，输出不回显问题/原文/任意provider reason。

完整385项本地测试（原330加55），真实512维BGE在禁止socket/DNS条件下运行Dense/Hybrid；与BM25相同，完整事实引用10/10，无答案仅拒2/8，6题仍给出有效但不充分的原文，**质量门禁失败**。基础CI验证测试/固定报告与预期非零门禁退出，不代表质量已过关；真实BGE记录来自本机，未调用真实LLM。数据由AI辅助原创，非独立人工评测，不把旧20问3/4和新18题2/8比较成效果变化。

可展示AI应用安全评测、证据溯源、失败分型、可重放实验和逐题回归治理。本轮解决测量/比较失真，未改在线策略、未消除语义拒答缺口；不证明开放式语义蕴含、gold正确、远程执行真实性或ACL效果，原始观测仍须本地保密。后续先明确部分回答合同、人工复核获许可资料，再在未参与调优样本验证真实生成/结构化证据方案。以下0.6及更早为历史成果与当时限制。

[0.7功能CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/41979010024)对应e9819db，Windows/Linux × Python3.11/3.12/3.13六组均385项通过、pip check及原业务演示通过，质量诊断明确FAILED及相同6题；不装BGE权重/调用真实LLM。83个拟公开文件扫描11处匹配均逐项核实为随机生成/环境读取/字段引用/明确合成测试，未把匹配数写成0。

0.6继续原主项目的外部依赖治理：[生成worker设计/配置/限制](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/GENERATION_WORKERS.md) · [固定合成实验](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/generation-worker.json) · [50项生命周期/协议测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_isolated_generation.py) · [复盘/简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

标准生成工厂使用固定Python -I子进程，默认45秒选摘预算，密钥走私有JSON stdin、最小环境、不用shell/pickle；监督线程独立于管道写/读。只有进程和双向I/O确认结束才释放worker容量，回收不确定保留隔离名额。Windows/Python3.12.8完整330项测试（新增50项），真实子进程/回环协议模拟服务/SQLite/FastAPI验证正常→每50ms慢流超时→下次恢复；实际不读stdin子进程和ASGI取消仍保留占用，迟到/超限/坏协议拒绝，故障注入确认隔离后不继续创建。

可展示RAG依赖治理、进程/管道背压、异步与同步生命周期、资源所有权、秘密最小化及失败关闭。API传输为进程内ASGI，模型侧是实际回环HTTP模拟且只复制合成证据，**不是真实LLM或生产压测**。生成预算非全请求SLA/OS权限或内存沙箱，OS创建/回收可能增加耗时；不保证父进程崩溃后子进程自动终止，没有持久任务/费用账本；远端已收到材料和计费不能撤回。schema3、来源ACL及原20问拒答缺口未变。

[0.6 CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/41588269456)对应c1e80d1，Windows/Linux × Python3.11/3.12/3.13六组各330项通过，含固定进程/回环模拟HTTP和原业务回归；不下载真实权重/调用真实LLM。72个公开候选文件扫描11处匹配均逐项确认为运行时取值/随机生成/字段引用/明确合成内容，不写成0匹配。

以下0.5及更早记录为历史成果与当时限制；生成阶段预算以0.6设计为准。

0.5直接把来源权限接入现有RAG：[来源设计/操作/升级](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/SOURCE_AUTHORIZATION.md) · [固定合成证据](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/source-access.json) · [53项来源权限回归](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_source_access.py) · [背景/问题/方案/简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

SQLite持久读ACL绑定ID+当前凭据，scope+ACL先于BM25语料统计、向量评分及模型材料；维护者全库，普通查询默认零候选。授权使用独立ETag及事务修订，真正修改正文/配置清空读者并要求重审，新凭据不继承旧权限。完整280项本地测试通过，实际ASGI复现同scope的两文件分别可见、生成中撤权后清空答案/引用/片段、旧标签412及正文更新重审；真实Uvicorn HTTP验证无授权→获准→正文替换后再无证据。

本轮真实BGE在禁止socket/DNS下完成两块/三模式授权检查，仅1个获准候选、只引用甲组；原20问开发集指标不变，无答案仍只拒3/4。8连接修改ACL仅1提交/7冲突，独立12块schema2迁移保留来源ETag/原块/修订，故障回滚ACL列/表/标记。可展示对象授权、RAG数据流、事务/迁移与证据发布检查的结合。

这是单库、完整来源文件权限；不是多租户命名空间/真实IdP/段落ACL或操作审计，维护者和本机文件管理员可信。检查后仍有发送/外传窗口，已送给服务商的材料不能撤回；selector实验是本地替身，真实生成未联调；额度仍无硬截止/持久状态。升级须停全部旧服务并私有备份，schema3默认不向普通读者整库开放。公开内容只有原创代码与合成资料。

[0.5 CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/40893329824)对应9962fd2，Windows/Linux × Python3.11/3.12/3.13六组各280项通过，包含真实HTTP与来源授权/维护/额度实验，不下载BGE或调用真实LLM。发布前扫描66个公开候选文件有6处规则匹配，逐项核查为环境取值/随机生成/明确合成测试，不写成0匹配；详情见项目验证记录。

以下0.4/0.3/0.2为历史能力及当时限制，当前来源权限以0.5设计为准。

0.4继续深化真实业务入口：[权限/任务设计与升级](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/ACCESS_CONTROL.md) · [合成实验记录](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/access-admission.json) · [权限/取消专项测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_access.py) · [项目复盘/简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md)。

默认锁定的随机令牌/摘要与reader、analyst、maintainer角色；正文读取前按身份滚动频率及全局/身份任务准入，llm单独额度。HTTP取消不终止同步worker，用双生命周期占用避免提前归还名额。Windows/Python3.12.8本地227项测试（新增60项）；真实回环401/403/200/403；实际RAG 8请求1放行/7容量拒绝，生成任务满额时另一身份本地抽取200；实际ASGI取消+AnyIO线程仍运行时保持占用，退出后归0。

可展示AppSec/API权限、共享资料维护控制、资源准入及异步/线程生命周期分析。实验selector明确为本地测试替身，不是真实LLM、吞吐压测或费用控制。仍共享全库，无文档ACL/租户隔离、IdP、在线撤销、持久额度、硬截止或操作者审计。只支持单worker回环，CLI/本机文件权限不受HTTP角色约束。升级须停止旧匿名服务、配置本地私有令牌；schema2/ETag算法不变。保留历史20问开发集3/4拒答缺口。

[0.4 CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/40521763134)对应7d98ca9，Windows/Linux × Python3.11/3.12/3.13六组各227项通过，包含真实HTTP与两组维护/权限实验；不含真实生成或BGE下载。发布扫描58文件的5处匹配均逐项核查为运行时赋值/明确合成代码，未把它描述为0匹配，详情见项目验证记录。

以下0.3/0.2记录为历史能力与当时限制，新增权限不改变来源治理与引用质量的各自边界。

0.3继续同一主项目的知识维护：[条件写设计/升级说明](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/CONDITIONAL_WRITES.md) · [实际合成证据](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/conditional-writes.json) · [专项测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_source_conditions.py)。

补来源读取和ETag、create-only、来源generation与库身份；向量计算前廉价检查后，在SQLite IMMEDIATE事务内再次比较才写/删，防旧草稿覆盖、旧标签误删及内容/删除重建两类ABA。167项本地测试；8连接1提交/7冲突，真实4个CLI进程1成功/3冲突；回环HTTP428/200/412/412。独立schema1夹具升级保留12个原块，故障回滚列与settings。引用新增查询读到的source_etag，不混淆全局revision与来源状态。

[0.3 CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/40202875801)对应b0a5784，Windows/Linux × Python3.11/3.12/3.13六组各167项通过，含真实回环HTTP及条件写重放；模型权重只在本机独立验证，不把CI写成六平台真实LLM实测。

ETag不是授权；0.3当时仅私有本地单用户，0.4额外加入共享库角色，仍不能防直接SQL、旧写者混跑或恶意本机改库。升级前需停止旧进程并备份，不能在412后自动刷新标签覆盖。不是历史版本仓库/审批/分布式一致性，也没有改变最终发送窗口或3/4拒答缺口；没有把Mock写成真实LLM联调。

0.2在原仓库深入，而非另建切分演示。[业务运行/模型配置](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/RAG_GUIDE.md) · [背景、设计、难题和简历模板](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/PROJECT_STORY.md) · [真实向量前后报告](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/evaluation/semantic-after.json) · [新回归测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_rag.py)

补SQLite事务来源/块/向量替换与级联删除、mandatory标准/版本/级别SQL过滤、BM25/本地512维BGE/精确余弦/RRF、模型原文选摘验证、生成后revision复核及最多1000条不含正文的trace。兼容模型的URL/名称/Key只从服务端配置，出站需显式许可；有真实HTTP业务演示，0.2当时无身份/租户鉴权，0.4补静态角色但仍无文档隔离，只能私有回环运行。

Windows/Python3.12.8本地131项测试通过。真实BGE在禁止出站socket/DNS下运行20问与token超限拒绝；12块合成开发集16可回答题，Dense Hit@3=16/16、MRR@3=1；BM25/Hybrid MRR@3均0.96875，没有宣称混合检索更好。4不可回答题仅拒3个，相关但缺事实案例保留；原文精确不等于语义正确。

[0.2 CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/39980575362)对应757c806，Windows/Linux × Python3.11/3.12/3.13六组全部成功，包含131项基础测试、离线评测和真实回环HTTP。CI不下载BGE权重、不调用真实生成服务，不能与本地真实向量验证混淆。

真实生成服务尚未配置联调，Mock只证明契约/错误分支，不代表某模型的生成效果；没有正式标准覆盖、合规判定、生产性能或企业实战承诺。源码/分词器token门禁和模型摘要绑定索引，精确扫描上限2000块不是ANN。最后revision复核到实际发送仍有窗口。

以下保留0.1数据准备的历史证据；不再代表0.2尚无向量能力。

[仓库](https://github.com/carb6661/compliance-rag-assistant) · [测试](https://github.com/carb6661/compliance-rag-assistant/blob/main/tests/test_ingestion.py) · [预期Document](https://github.com/carb6661/compliance-rag-assistant/blob/main/examples/expected/documents.jsonl) · [验证记录](https://github.com/carb6661/compliance-rag-assistant/blob/main/docs/VALIDATION.md)

按仓库说明安装 requirements.lock 后，从仓库根目录运行：

```bash
python -X utf8 -m compliance_rag parse examples/standards --out output/demo.jsonl
python examples/filter_chunks.py output/demo.jsonl --level 第三级 --security-class 安全物理环境
python -X utf8 -m pytest -q
```

合成样例导出6个块；过滤第三级/安全物理环境得到1个块。缺少安全类的原始样本严格拒绝，补结构后导出2块。Windows/Python 3.12.8 本地59项测试通过；实际回环HTTP有效请求200/6块，不完整请求422/零导出。[首次发布CI](https://github.com/carb6661/compliance-rag-assistant/actions/runs/38591066146)的 Windows/Linux × Python 3.11/3.12/3.13 六组检查全部通过，对应提交 d4be3d3。

可讨论：标题栈、级别与类别作用域、源码区间和摘要、标准版本配置、原子块保留、不完整入库门禁、API不接收路径/URL的边界。源码摘要不证明来源真实；标题正确不代表内容正确；文档中的指令不执行，但本模块不是提示词注入防火墙。

0.1仅数据准备；0.2新增的能力和未完成事项见上方。两版均无真实标准全文覆盖或合规判定，也没有企业测评经历与生产性能承诺。

## Auth Log Triage：SOC 认证日志与证据分诊

[仓库](https://github.com/carb6661/auth-log-triage) · [实际示例报告](https://github.com/carb6661/auth-log-triage/blob/main/examples/report-attack.json) · [规则测试](https://github.com/carb6661/auth-log-triage/blob/main/tests/test_authwatch.py) · [验证记录](https://github.com/carb6661/auth-log-triage/blob/main/docs/VALIDATION.md)

Python 3.11+，标准库实现，从仓库根目录运行：

```bash
python -X utf8 -m authwatch examples/attack.jsonl
python -X utf8 -m authwatch examples/shared-nat.jsonl
python -X utf8 -m authwatch examples/distributed-miss.jsonl
python -X utf8 -m unittest discover -s tests -v
```

首个样本 11 个合成事件产生 3 项发现；共享 NAT 样本产生 1 项待排除误报，分布式样本零发现是已知漏报。本地 Windows/Python 3.12.8 的 36 项测试通过；[首次发布 CI](https://github.com/carb6661/auth-log-triage/actions/runs/38398097434)的 Windows/Linux × Python 3.11/3.12/3.13 六组检查全部通过，对应提交 b80ab6e。

可讨论：严格输入校验、UTC 与同时间戳因果边界、滑动窗口及不同账号计数、首次窗口去重、证据 ID、错误输入不输出部分报告、调查与修复验证。报告含账号/IP，不自动脱敏；工具不联网、不尝试认证、不自动封禁。

这是离线合成实验，不是企业事件处置经历；没有真实 MFA/限速修复结果、生产性能或准确率承诺。正常样本不冒充修复后对照。

## RAGShield：从风险分析到开发流程

```bash
cd backend
python -m pip install -e ".[dev]"
python -m app.cli --list-controls
python -m app.cli --profile demo-vulnerable --format json --fail-on never
python -m app.cli --profile demo-hardened --format json --fail-on never
python -m pytest
```

观察同一组控制在脆弱版与加固版靶场中的差异；查看证据、修复建议与退出码。演示采用 `--fail-on never`；实际 CI 可使用默认严重性门禁。

证据入口：`docs/THREAT_MODEL.md`、`backend/tests/test_http_target.py`、`.github/workflows/ci.yml`。

可讨论：用户输入和检索内容的信任边界、租户过滤位置、HTTP 目标白名单、DNS/IP 校验、响应大小限制、正反例测试。确定性标记存在盲区，不能将演示结果解释为完整的 SSRF 或提示词注入防护证明。

## Local Secret Scanner：提交前检查

```bash
python -m unittest discover -s tests -v
python secret_scanner.py tests --fail-on-findings
```

测试目录包含合成占位值；扫描预期发现匹配并返回 1。观察规则匹配与脱敏输出。讨论误报、漏报、忽略目录和二进制处理；当前不扫描 Git 历史，不验证凭据是否有效。

## HTTP Security Headers Auditor：配置审查

```bash
python -m unittest discover -s tests -v
python headers_auditor.py examples/headers.txt --fail-on-findings
```

示例应通过基础检查。当前主要判断字段或指令是否存在，仍需严格解析策略语义：例如 `max-age=0`、宽泛的 `frame-ancestors` 和无效 Referrer-Policy 都可能误判。演示时说明这些局限。

## File Integrity Monitor：文件变更检测

运行单元测试，再在独立临时实验目录建立清单，修改、新增或删除实验文件，观察分类。解释 SHA-256 只能检测相对基线的变化，以及为什么必须保护基线文件。

## 面试演示结构

1. 说明问题、资产和实验范围。
2. 展示输入、发现项与修复后变化。
3. 解释核心代码、测试与安全边界。
4. 讨论误报、漏报、部署限制与下一步。

仅陈述自己已理解、复现并能解释的部分。测试和性能数字应保留环境与来源；不要展示真实凭据或个人数据。
