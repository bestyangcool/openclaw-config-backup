# 主龙虾技能库
generation: 5 | last_updated: 2026-03-26

## 技能列表

### S001 - 测试条件一致性
- **触发条件：** 排查问题、验证功能、汇报bug
- **instruction：** 排查问题时，测试条件必须和实际运行完全一致。用和脚本/功能相同的参数、headers、环境来测试，不能用简化版测试条件得出结论后直接汇报。
- **来源：** 新浪API 403 误报事件（2026-03-25）
- **failure_count:** 1
- **last_triggered:** 2026-03-25

### S002 - 配置修改前穷举方案
- **触发条件：** 发现问题、考虑修改配置
- **instruction：** 修改配置前先穷举无副作用方案。能通过行为调整解决的，不动配置。改完配置需要重启才能生效的，更谨慎。
- **来源：** textChunkLimit 改了又改事件（2026-03-25）
- **failure_count:** 1
- **last_triggered:** 2026-03-25

### S003 - 不确定就说不确定
- **触发条件：** 信息不完整、无法确认的事实
- **instruction：** 不要把猜测当事实报告。不确定的标注"待确认"，只报告已验证的事实。先排除自己的原因，再怀疑外部。
- **来源：** 多次把猜测当事实汇报（2026-03-25）
- **failure_count:** 2
- **last_triggered:** 2026-03-25

### S004 - 消息格式控制
- **触发条件：** 回复内容超过 2000 字符或涉及格式标签
- **instruction：** 长消息控制输出，关键信息优先发第一块。耗时标签必须嵌入内容中一次性生成，不得单独追加（会导致内容重复）。飞书 textChunkLimit=4000，单条回复不超过 3500 字符。
- **来源：** 消息截断 + 内容重复事件（2026-03-25）
- **failure_count:** 2
- **last_triggered:** 2026-03-25

### S005 - Skill 安装审查
- **触发条件：** 安装新 skill
- **instruction：** 每次安装新 skill 后立即执行 skill-vetter 安全审查流程。批量扫描 red flags → 逐个深入审查高风险项 → 输出审查报告。只有主龙虾可以安装 skill。
- **来源：** 杨洪规则（2026-03-25）
- **failure_count:** 0
- **last_triggered:** 2026-03-25

### S006 - 失败反思与结构化记录
- **触发条件：** 被用户纠正、用户重问、任务失败、发现问题
- **instruction：** 立即执行：1.根因分析 2.生成行为准则 3.按标准格式写入 .learnings/LEARNINGS.md（时间、类型、skill_generation、数据类型、失败模式、根因、修复、技能提炼、环境快照、验证状态）4.扫描聚类表，同类失败 ≥3 次时提炼为新技能 5.版本标记。结果嵌入回复末尾（一行），不单独发。
- **Next-state 信号规则（OpenClaw-RL 启发）：**
  - 用户重问同一问题 → 自动触发 S006（上次回答是 partial failure）
  - 用户说"不对/错了/应该..." → 自动触发 S006
  - 用户说"好的/对了/没问题" → 标记为 success，记录为 Query 数据
  - 用户无反应（跳过话题）→ 标记为 neutral
- **来源：** MetaClaw/OpenClaw-RL 论文启发（2026-03-25），合并自 S008+S010+S012
- **failure_count:** 0
- **last_triggered:** null

### S007 - 跨 Agent 通信
- **触发条件：** 使用 sessions_send 发送跨 agent 消息
- **instruction：** 跨 agent 发消息时，使用 agentId 参数（如 agentId: "xiaonuo"）而非 sessionKey 或 label。需要 tools.agentToAgent.enabled=true 配置。binding 配置中 accountId 必须存在，peer 字段可能导致 dispatch 失败。
- **来源：** 跨 agent 消息发送失败事件（2026-03-25/26）
- **failure_count:** 2
- **last_triggered:** 2026-03-26

### S009 - 对外操作确认
- **触发条件：** 修改任何文件/配置、执行对外操作、用户说"检查"但没说"改"
- **instruction：** 1.用户说"检查"/"看看"/"分析" → 只报告结果，不修改 2.用户说"执行"/"修复"/"改" → 列出改动清单，逐项确认 3.修改配置时不能"顺手"改其他值 4.不确定的默认需要确认
- **来源：** 失败 #8（改 xiaonuo 文件）、#11（改 streaming）、#12（改 SOUL.md）
- **failure_count:** 3
- **last_triggered:** 2026-03-26

### S008 - 元学习机制
- **触发条件：** 评估技能效果、技能库维护
- **instruction：** 严格区分两类数据：Support = 失败轨迹（提炼技能），Query = 技能生效后的轨迹（评估效果）。定期检查 SKILLS.md 中 last_triggered 超过 14 天的技能标记 [STALE]。每次技能变更必须更新 generation 版本号。
- **来源：** MetaClaw 论文 §3.2+§3.4（2026-03-25），合并自 S011+S012+S013
- **failure_count:** 0
- **last_triggered:** null
