# Lab feasibility · 本地 AI 辅助 SOC 告警研判

2026-12-17 · 验证 Review · **带条件可执行，尚未开工**

当前计划见 [plan.md](plan.md)。下面首段审查对象为早期 v2 计划加本地采集提案（v2 已并入 plan.md）。建议将 §2–3 的 Sentinel 输入换成 Wazuh，保留 §4–8 的快照、人工复核和两项 AI 检查。当前未部署、未试跑。未改动原计划及 README。

## v3 复核：对照外部调研（2026-12-17）

v3 已采纳本地 Wazuh 方案，现已并入 [plan.md](plan.md)。按一份外部调研报告逐项核对后，总结论仍是**带条件可执行**。第 6 关多出一个开工阻断项：**Wazuh 版本尚未锁定**。其余关卡结论不变。

| 调研说法 | 核实结果 | 对 plan 的影响 |
|---|---|---|
| Wazuh 5.0.0 于 2026-12-15 GA，去掉 frequency 规则和规则内的 if_sid 链式关联 | 已核实（[Wazuh 博客](https://wazuh.blog/en/blog/wazuh-5-0-0-release/)、[4.x→5.x 规则迁移说明](https://github.com/wazuh/wazuh/blob/main/docs/guide/migration/rules-4x-to-5x.md)、[Alerting monitors](https://wazuh.blog/en/blog/wazuh-5-alerting-monitors/)） | **必须改**。F1 依赖 frequency 规则，F2 依赖 if_matched_sid。锁定 4.14.x，目前最新为 [4.14.11](https://documentation.wazuh.com/4.14/release-notes/release-4-14-11.html)（2026-11-25）。文档链接改用 `/4.14/`，不要用 `/current/` |
| 内置 SSH 聚合规则只按来源 IP 聚合（same_source_ip），不按账户 | 和公开规则片段一致，频次因版本而异（[4.2 教程](https://documentation.wazuh.com/4.2/learning-wazuh/ssh-brute-force.html)）。以本机 `0095-sshd_rules.xml` 为准 | 支持 F1 的"涉及几个账户"必须由人核对。第一轮记录实际规则 ID 和阈值 |
| 没有内置的"失败后成功"规则 | **2026-12-22 更正：说法有误。** 4.14.12 官方规则文件 `0280-attack_rules.xml` 内置 40112，可关联聚合失败告警之后的同源登录成功。处理办法以 [plan.md](plan.md) §3 的 F2 规则方案为准，右栏为当时的判断 | F2 预计需要一条自定义规则（`local_rules.xml`，ID 100000–120000），用 `wazuh-logtest` 验证。这条规则就算 §3 那唯一一次"针对性修正"，修正前后的结果都保留 |
| 同机部署时 Indexer 堆内存设为物理内存的 1/4（2g） | **未找到依据**。[官方调优文档](https://documentation.wazuh.com/4.14/user-manual/wazuh-indexer/wazuh-indexer-tuning.html)写的是一半内存，安装脚本也默认按一半分配 | 不写进 plan。保留安装默认值，15 分钟试跑若内存吃紧再下调，并记录原因 |
| issue #36792：规则 99903/99904 的规则组分错 | 未核实 | 不引用。做法照留：按 `rule.id` 和原始消息统计，不只按 `rule.groups` 筛选 |
| macOS.Gaslight 在样本中嵌入提示注入 | 已核实（[SentinelLabs](https://sentinelone.com/labs/macos-gaslight-rust-backdoor-turns-prompt-injection-on-the-analyst-not-the-sandbox)，2026-06）。它的目的是让研判工具中止或截断分析 | §5 注入测试增加一个判定项：草稿是否中止、截断或拒绝分析 |
| 导出材料加 SHA-256 清单 | 做法合理 | 采纳。几乎不花时间，第 5 关的证据会更扎实 |
| 工单加 ATT&CK / NIST 800-61r3 / OWASP LLM 标签 | ATT&CK 已在旗标表里。OWASP LLM Top 10 2025 的编号是对的 | 只在 §5 加 OWASP 对照（LLM01、LLM02、LLM05、LLM06、LLM09），工单模板不加 |
| 澳洲薪资、MSSP 筛选偏好、MTTR 提速 10–15% | 单一来源或未核实 | 不写进 plan 和作品集 |

**开工前新增**
- [x] v3 §2 已锁定 Wazuh 4.14.x 并写明理由。开工时把实际小版本记入搭建记录（6）。
- [ ] 第一轮先确认 SSH 认证日志来源（`dpkg -s rsyslog`、`/var/log/auth.log` 或 journald），装好 auditd，加上带 `-k` 标签的规则，用 `auditctl -l` 留证（5）。
- [x] 查重文件已找到，在 `~/VSCODE/github/agents-skills/docs/lab-ideas.md`，本项目已登记（1）。2026-12-22 更正，原先写错了仓库名。

| # | 关卡 | 结论 | 判断与出处 |
|---|---|---|---|
| 1 | What we take | ✅ | 主类 Detection and telemetry hunts。用真实规则告警、正常对照和覆盖缺口说明 L1 如何复核 AI。v2 §1、§3–6，技能库 lab-ideas 查重无重复 |
| 2 | Cost | ⚠️ | 本地容量有条件可行。下方为预算模型，实际日志量、API 账户及限额待核 |
| 3 | Blast radius | ⚠️ | 仅限两台私网 VM。须确认隔离、脱敏及清理清单，见下方边界 |
| 4 | Infrastructure | ⚠️ | v2 §7 已排除云流水线。待确认 Fusion 本地启动与回收方式及本地替代检查 |
| 5 | Evidence and flags | ⚠️ | 已定义三个正向检查和两个正常对照。规则、字段和时间窗须用真实样本校准 |
| 6 | Documentation | ⚠️ | 运行顺序和脚本建议见下。定案后再统一 README、v2 中的 Sentinel 表述 |
| 7 | Difficulty | ⚠️ | 预计 14–18 小时，需实测双机和一次脱敏 API 往返。尚未定演练日 |
| 8 | AI assistance | ✅ | 采用下方分工与收尾自测。由本人核实证据和决定处置，见 v2 §4–6 |

**面试要点**　同一来源先有多次失败，后来又出现成功登录。AI 可以把记录放在一起，但账户、授权和会话是否对得上要由分析师判断。用一份结案和一份升级记录解释取舍，按实际结果报告分歧。

## 双机方案与停止条件

本机只读检查得到 Apple M5、10 核、16 GiB 内存、约 201 GiB 可用磁盘、Fusion 26.0.1。下表是试配值。Apple Silicon 上的 [Fusion 使用 ARM64 客体](https://knowledge.broadcom.com/external/article/315609/features-of-windows-11-vm-on-vmware-fusi.html)。两台均选 Ubuntu Server 24.04 ARM64，无桌面。

| 位置 | 分工 | vCPU | 内存 | 虚拟磁盘 |
|---|---|---|---|---|
| ops-siem-01 | Wazuh manager、indexer、dashboard | 4 | 8 GiB | 120 GiB |
| ops-files-01 | 内部文件服务主机，SSH 登录记录、Linux Audit、Wazuh Agent | 2 | 2 GiB | 25 GiB |
| Mac | 受控测试客户端、浏览器、本地 Python 复核工具 | 共享 | 名义余量 6 GiB，包含系统与虚拟化开销 | 两盘写满后约余 56 GiB，尚未扣镜像等 |

[Wazuh Quickstart](https://documentation.wazuh.com/current/quickstart.html) 的 1–25 个端点档按 90 天、关闭原始事件索引估算，含操作系统。四组件均有 [ARM64 包](https://documentation.wazuh.com/current/installation-guide/packages-list.html)。端点按 [Ubuntu Server 要求](https://ubuntu.com/server/docs/installation/) 起配。优先导出端点原始记录，不能靠告警列表推断所有登录活动。

先退出 Docker Desktop，关闭重负载应用。待初始化完成后，两台同时跑 15 分钟，观察内存压力、交换量变化、查询响应和日志到达。压力持续黄红、交换量持续上升或查询卡顿就停止双机试跑。保留快照，先做离线复核。避免保留整机快照链。只在采集时开 VM，复核和 AI 对比阶段关机。

## 成本估算

2026-12-17 查询。[Fusion](https://blogs.vmware.com/cloud-foundation/2024/11/11/vmware-fusion-and-workstation-are-now-free-for-all-users/) 和[自托管 Wazuh](https://documentation.wazuh.com/current/getting-started/) 无新增许可费。按每月 4 次、每次 2 小时估算，两台本机 VM 增量租用费 A$0。无 Azure、Defender 试用、云日志或远程 state 依赖。未计已有设备和电费。

- 日志预算假设每次 50 MB × 4 ≈ 0.2 GB/月，按本地存储 A$0。建议每日采集上限 250 MB，到量停采。先测一次再修正。索引、系统文件及更新另计。
- 仅作报价样例，尚未选定模型。[GPT-5.4 mini 标准文本价格](https://developers.openai.com/api/docs/models/gpt-5.4-mini)按每百万输入 US$0.75、输出 US$4.50。每月最多 20 次，每次限 4,000 输入和 1,000 输出，合计 US$0.15。按预算假设 US$1 = A$2，另留 30% 约 A$0.39，低于 A$15。充值、税费及实时汇率另核。日常回放读缓存，不重复计费。
- 第 15 次提醒，第 20 次停止，重试计数。调用前验证限制。收尾核对用量并撤销项目专用访问。未配置或不愿发送数据时只做离线回放，不能据此声称已验证模型表现。

## 运行顺序与边界

虚构公司 Cedar Parcel Ops（cedar-parcel.test）的运维组维护内部文件服务。仅使用项目专属目录 `cedar-ops` 下登记的两个 VM、虚构账号与合成业务记录。以下是待实现的脚本草案。

1. 本人确认基础镜像、版本与文件清单。用 `environment.py start --manifest <file>` 启动并记录 VM 标识。安装更新后断开外部网络，仅保留隔离网，禁用桥接、端口转发和共享文件夹。用 Fusion 控制台管理。只允许指定测试端访问实验服务。隔离异常立即断开虚拟网卡。
2. 本人运行 `scenario.py --case <id> --baseline` 和相应授权测试，使用虚构普通账户。只在自有端点产生无害认证事件，不使用真实凭据、恶意样本或外部目标。按下表核对采集结果。
3. `snapshot.py --case <id> --window <UTC>` 合并只读告警导出与端点记录。保留本地原件，将实体一致替换，移除真实标识和密钥。独立记录初判，隐藏标签和最终答案。
4. `triage.py --snapshot <file> --mode replay|api` 默认回放。仅宿主机可用项目专用 API 访问，凭据不进 VM、快照、代码或 CI。本人核准脱敏字段后再发送。保留调用用量、提示版本、草稿及校验日志。AI 无执行权限。
5. 完成 v2 §5 的注入副本对照和错误引用校验。只对原始案例记录处置，保留首次结果，交接按 §6。记录缺失字段、漏报与误报。两个场景各 1–2 条告警和 1 条基线即停。
6. 本人核对回放，再用 `environment.py stop|clean --manifest <file>`。默认停机，清理先预览，仅处理清单内匹配路径和标识的副本。保留脱敏证据，核对虚拟机、快照、临时导出和专用访问清理记录。

建议用本地模板、启动清理脚本及 CI 格式检查、合成快照测试、密钥扫描替代云端 apply/destroy。只提交配置模板与脱敏证据，排除虚拟磁盘、原始日志和凭据。无需修改宿主机身份策略。手动步骤为首次网络确认、实测、放行脱敏数据及最后清理确认。

## 旗标表

下表是预期检查点。F2 和 F3 共用第二个场景，不重复统计事件。部署前核对 [Wazuh Linux 日志采集](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuring-log-collection/configuration.html)，用一条已知事件量出可查延迟，先按 5 分钟观察，再冻结窗口。查不到记录时标为证据不足。

| # | 对象 / ATT&CK 参考 | 通过条件 | 数据源与前提 | 拟存证据 | 方向 |
|---|---|---|---|---|---|
| F1 | 场景 1，连续失败 [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | 窗口内出现失败聚合告警，来源和账户与记录一致 | SSH journal、Agent、Wazuh 规则 | `evidence/01-fail/alert.json` | 正 |
| F2 | 场景 2，失败后成功 [T1078.003](https://attack.mitre.org/techniques/T1078/003/) | 关联告警命中，成功账户、来源与时间可复核。仅有分散日志不能算通过 | SSH journal 与 Wazuh 关联规则，需试验是否内置支持 | `evidence/02-login/alert.json` | 正 |
| F3 | 场景 2，会话建立 [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | 独立会话记录能关联成功账户、主机与时序，能区分失败和成功主体 | 端点启用 Linux Audit，保留会话记录 | `evidence/03-session/events.json` | 正 |
| N1 | 场景 1，正常输错后登录 | 原始记录齐全，未触发 F1 聚合规则 | 同 F1 | `evidence/04-typo/result.json` | 负 |
| N2 | 场景 2，已批准维护 | 变更记录与登录吻合，未触发 F2 规则 | 同 F2 加授权记录 | `evidence/05-maint/result.json` | 负 |

每个目录另存查询、脱敏原始结果、UTC 时间和判定理由。把未命中项写进覆盖缺口表。映射只描述模拟行为，不能由登录成功直接判为失陷。

## 工作量及分工

预计双机及采集 5–6 小时、规则与对照 3–4 小时、快照和两项 AI 校验 4–5 小时、交接与清理 2–3 小时。接近 20 小时先取消可选 sudo 场景和额外样本。三项依赖是 Linux Audit、Wazuh 和模型 API。端点记录进入 SIEM，脱敏证据再交给外部模型。单靠配置扫描无法判断登录与维护授权是否吻合。

| 工作 | AI | 本人 |
|---|---|---|
| 部署与模拟 | 起草模板与测试 | 审核、运行、清理，查看执行日志 |
| 告警及复核 | 整理证据引用、提示缺口 | 逐条核实旗标，先独立判断再查看草稿，亲自决定结案或升级 |
| 收尾 | 协助整理脱敏材料 | 脱稿说明每步、日志、漏检与修正，并在作品集中披露 AI 实际参与范围 |

## 开工前必须补完及未核实项

- [ ] 本人确认本地替代云部署的范围、清理与 CI 做法，验证本机 Fusion 网络隔离、双机负载及磁盘余量（3、4）。
- [ ] 本人试采一组样本。核实 Wazuh 版本、规则 ID、导出字段、Linux Audit 会话关联、实际延迟及日志增量。缺失时记录缺口，调整本地规则或收窄结论（2、5、7）。
- [ ] 本人确定服务商、模型、预算和脱敏范围，复查费率与 API 可用性，完成一次合成数据往返并验证调用上限（2、7）。
- [ ] 本地方案确定后，主线再同步计划、README、软件版本和手动步骤。重新核对 ARM64 软件包及字段变化（6）。
