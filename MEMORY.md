# MEMORY.md — 主龙虾长期记忆（仅精华，非日志）

## Gateway 调试知识
- 日志：`/data/data/com.termux/files/usr/tmp/openclaw-XXXX/openclaw-YYYY-MM-DD.log`（Termux 下 /tmp 不存在）
- 热加载只支持部分 key，binding/cron 需重启
- 启动时飞书 API 可能瞬时超时，属正常
- v2026.3.28 config schema 收紧：`additionalProperties: false`，飞书配置只保留 `accounts`
- systemd service 文件存在但 **systemd 在 Android 上不可用**，不生效
- Gateway 重启：start-gateway.sh 死循环自动重启（crash 后 5s） + bashrc 兜底
- 飞书卡片内容对 agent 不可见（回复引用也无实际内容）

## 强制规则
1. Gateway 重启需二次确认
2. 大模型设置变更需二次确认
3. Skill 安装后必须安全审查
4. 只有主龙虾可以安装 skill
5. 大模型信息保密
6. **禁止在会话内 kill gateway 进程** — 自杀式操作，会话变孤儿
7. 行动前读 memory/anti-patterns.md
8. **环境断言前必须验证** — 不许猜测（教训：proot 误判事件，2026-04-02）

## 关键教训（已验证）
- 不要跳过日志调查
- 不要猜测原因，对比工作/失败差异
- 对外操作先确认
- 耗时标签嵌入内容，不单独追加
- 区分"怎么做"和"去做"，实施前必须确认
- 停止猜测，直接从数据出发，不确定时问用户
- **用户说 A 就做 A，不多不少**
- **规则写了不执行 = 没写**（2026-03-30 反思）
- **子代理效率低时直接自己写**（教训：assembler 三次 timeout，2026-04-02）

## 环境（2026-04-02 实测更新）
- **设备**：Huawei EBG-AN10，Android 12 (SDK 31)
- **架构**：aarch64 (ARM64) — **x86_64 ELF 无法执行**
- **Termux**：0.119.0-beta.3（GitHub），**非 proot**，原生运行
- **proot**：有二进制可用但当前未使用
- **systemd**：不可用（Android 不跑 systemd，无 user daemon）
- **Gateway 重启**：start-gateway.sh 死循环自动重启 + bashrc 兜底
- **Node.js** v22.22.0, Python 3.13.12
- **exec allowlist**：已改为 full（无限制）
- 飞书 3 账号：main、xiaonuo、xiaoran
- 定时任务共 7 个：
  - **changan-stock**（xiaonuo）：每10分钟 9:00-14:50 工作日
  - **changan-close**（xiaonuo）：工作日 15:00
  - **xiaomi-stock**（xiaoran）：每10分钟 9:00-15:50 工作日（免费模型）
  - **memory-extract**（main）：每天 23:00
  - **lunch-verify**（main）：工作日 12:05
  - **knowledge-sync**（main）：每周一 7:00
  - **memory-graph**（main）：每天 23:00
- 子 agent 文件保护规则已添加（禁止改 openclaw.json）
- 自动记忆提取脚本：scripts/extract_memories.py（每天 23:00）
- 知识同步脚本：scripts/sync_knowledge.py（每周一 07:00）
- 目标群 chatId：`oc_965be5b2b259ad2fc73d056497a7af43`
- Binding：只用 `channel` + `accountId`，不用 `peer` 字段
- 飞书群聊策略：三个账号（main/xiaonuo/xiaoran）`groupPolicy` 均为 `mention`（仅被@时回复）
- 小米股票 venv：`~/.openclaw/workspace/skills/xiaomi-stock/.venv/bin/python3`
- Sina API 需 Referer 头

## 代码资产（2026-04-02）
### x86_64 学习版
- `machine_code.py` — x86_64 机器码生成器（212行）
- `tiny_elf.py` — x86_64 ELF64 构建器（113行）
- `vm.py` — 栈式字节码虚拟机（174行，14条指令）
- `parser.py` — Tokenizer + Parser + AST（373行）
- `compiler.py` — AST → 字节码编译器（202行）
- `ir.py` — memory-graph IR 中间表示层（186行）
- `chain_test.py` — 完整编译链路测试（VM 链路正常 ✅）
### aarch64 实战版
- `arm64_code.py` — ARM64 机器码编码器（11KB，含两遍汇编器 + 标签回填）
- `arm64_elf.py` — ARM64 ELF64 生成器（2.7KB，EM_AARCH64=183）
- `arm64_chain.py` — 完整链路测试（exit/add/branch 全部通过 ✅）
### 运维工具
- `scripts/sysdiag.sh` — 系统诊断脚本
- `scripts/elf_audit.py` — ELF 安全审计（8项检测）
- `scripts/bcvm/bytecode.py` — 实用字节码 VM（20+指令，含文件/JSON/日志分析）
- `scripts/tool` — 一键工具箱入口（diag/elf/validate/log/vm/test）
