
# Self-Improving Skill 深度分析报告

> **Skill名称**: Self-Improving + Proactive Agent  
> **版本**: v1.2.16  
> **作者**: Iván (ivangdavila)  
> **下载量**: 189k  
> **许可证**: MIT-0  
> **ClawHub地址**: https://clawhub.ai/ivangdavila/self-improving

---

## 一、功能概述

### 1.1 核心定位

Self-Improving 是一个**AI Agent自我进化框架**，通过结构化记忆、纠错学习和优雅的跨项目/时间尺度扩展，实现知识的复利积累。它让Agent能够：

- **自我反思** — 评估自己的工作质量
- **自我批评** — 发现并纠正错误
- **自我学习** — 从用户反馈中持续改进
- **自组织记忆** — 自动管理知识的生命周期

### 1.2 五大触发场景

| 场景编号 | 触发条件 | 示例 |
|---------|---------|------|
| 1 | 命令/工具/API/操作失败 | `npm install` 报错后学习解决方案 |
| 2 | 用户纠正或拒绝工作 | "不对，应该用TypeScript而不是JavaScript" |
| 3 | 知识过时或不正确 | "React 18已经不用这种方式了" |
| 4 | 发现更好的方法 | Agent自行发现更优实现 |
| 5 | 用户显式安装或引用skill | 用户主动启用自我改进功能 |

### 1.3 核心能力矩阵

```
┌─────────────────────────────────────────────────────────────┐
│                    Self-Improving 能力矩阵                    │
├──────────────┬──────────────┬──────────────┬────────────────┤
│   学习信号    │   记忆管理    │   自我反思    │    安全边界     │
│  识别与分类   │  三级存储     │  主动评估    │    隐私保护    │
├──────────────┼──────────────┼──────────────┼────────────────┤
│ • 纠错信号   │ • HOT(热)    │ • 任务后复盘  │ • 不存敏感数据 │
│ • 偏好信号   │ • WARM(温)   │ • 持续改进   │ • 不推断偏好   │
│ • 模式候选   │ • COLD(冷)   │ • 模式识别   │ • 可追溯审计   │
│ • 忽略规则   │ • 自动升降级  │ • 知识沉淀   │ • 一键清除     │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

---

## 二、架构深度分析

### 2.1 三层记忆存储架构（Tiered Memory）

这是Self-Improving最核心的设计，模拟人脑的记忆层级：

#### HOT层（热记忆）— `memory.md`
- **容量**: ≤100行
- **加载策略**: 每次会话自动加载
- **内容**: 最高频使用的规则、确认偏好、活跃模式
- **类比**: 人脑的工作记忆/短期记忆

**示例结构**:
```markdown
# Self-Improving Memory

## Confirmed Preferences
- Code style: Prefer explicit over implicit
- Communication: Direct, no fluff
- Time zone: Europe/Madrid

## Active Patterns
- Always use TypeScript strict mode
- Prefer pnpm over npm
- Format: ISO 8601 for dates

## Recent (last 7 days)
- prefer SQLite for MVPs (corrected 02-14)
```

#### WARM层（温记忆）— `projects/` + `domains/`
- **容量**: 每个文件≤200行
- **加载策略**: 按需加载（上下文匹配时）
- **内容**: 项目特定知识、领域专用模式
- **类比**: 人脑的中期记忆/专业知识

**文件组织**:
```
~/self-improving/
├── projects/
│   ├── my-web-app.md      # 项目特定规则
│   ├── backend-api.md     # API项目规则
│   └── legacy-system.md   # 遗留系统规则
└── domains/
    ├── code.md            # 编程通用规则
    ├── writing.md         # 写作风格规则
    └── comms.md           # 沟通模式规则
```

#### COLD层（冷记忆）— `archive/`
- **容量**: 无限制
- **加载策略**: 仅在显式查询时加载
- **内容**: 过期模式、历史归档、不活跃项目
- **类比**: 人脑的长期存储/档案库

### 2.2 自动晋升/降级机制（Promotion/Demotion）

```
┌──────────────┐    7天内使用3次     ┌──────────────┐
│  WARM/W/COLD │ ──────────────────→ │     HOT      │
│   候选模式    │    满足条件晋升     │   活跃规则    │
└──────────────┘                     └──────┬───────┘
       ↑                                    │
       │          30天未使用                │
       └────────────────────────────────────┘
                    降级到WARM

┌──────────────┐    90天未使用      ┌──────────────┐
│     WARM     │ ──────────────────→│     COLD     │
│   温存模式    │    自动归档        │   冷存储      │
└──────────────┘                     └──────────────┘
```

### 2.3 命名空间隔离与继承（Namespace Isolation）

**继承链**（从最一般到最特殊）:
```
global (memory.md)
  └── domain (domains/code.md)
       └── project (projects/my-app.md)
            └── temporary (session-only)
```

**冲突解决规则**:
1. **最特殊优先** — project > domain > global
2. **最新优先** — 同层级时，最近的规则生效
3. **模糊时询问** — 无法确定时，向用户确认

**示例场景**:
```
Global:    "Use tabs" (confirmed preference)
Project:   "Use spaces" (project override)
─────────────────────────────────────────
Result:    Use spaces for this project
           Log conflict for review
```

### 2.4 学习信号分类系统

#### 高置信度信号（立即记录）
| 信号类型 | 示例 | 处理动作 |
|---------|------|---------|
| 直接纠错 | "No, do X instead" | 立即记录到corrections.md |
| 重复提醒 | "I told you before..." | 标记重复，提升优先级 |
| 显式偏好 | "Always/Never do X" | 直接晋升到preference |
| 项目限定 | "For this project..." | 写入项目命名空间 |

#### 中置信度信号（观察后记录）
| 信号类型 | 示例 | 处理动作 |
|---------|------|---------|
| 用户编辑输出 | 用户修改了你的回复 | 记录为临时模式 |
| 相同纠错3次 | 同一问题被纠正3次 | 询问是否设为永久规则 |

#### 应忽略的信号（不记录）
- 沉默（不等于确认）
- 一次性指令（"现在做X"）
- 上下文特定的指令（"在这个文件中..."）
- 假设性讨论（"如果...会怎样"）
- 第三方偏好（"John喜欢..."）

### 2.5 模式进化生命周期

```
Tentative（临时）    → 单次纠错，观察中
     │
     ▼ 再次出现
Emerging（出现）     → 2次纠错，可能是模式
     │
     ▼ 第三次出现
Pending（待确认）    → 3次纠错，询问用户确认
     │
     ▼ 用户确认
Confirmed（已确认）  → 用户批准，永久规则（除非撤销）
     │
     ▼ 90天未使用
Archived（已归档）   → 保留但失效，可恢复
```

---

## 三、使用方法详解

### 3.1 安装与初始化

#### 步骤1: 安装Skill
```bash
# 使用OpenClaw CLI安装
openclaw skills install self-improving
```

#### 步骤2: 创建目录结构
```bash
mkdir -p ~/self-improving/{projects,domains,archive}
```

#### 步骤3: 初始化核心文件
根据`memory-template.md`创建:
- `~/self-improving/memory.md` — HOT记忆
- `~/self-improving/index.md` — 索引文件
- `~/self-improving/corrections.md` — 纠错日志
- `~/self-improving/heartbeat-state.md` — 心跳状态

#### 步骤4: 配置工作区
在`AGENTS.md`中添加:
```markdown
## Self-Improving Mode
Current mode: Passive

Available modes:
- Passive: Only learn from explicit corrections
- Active: Suggest patterns after 3x repetition
- Strict: Require confirmation for every entry
```

在`SOUL.md`中添加引导:
```markdown
**Self-Improving**
Compounding execution quality is part of the job.
Before non-trivial work, load `~/self-improving/memory.md` 
and only the smallest relevant domain or project files.
```

#### 步骤5（可选）: 安装Proactivity Companion
Agent会询问是否安装`Proactivity` skill来增强主动性:
- 发现缺失的下一步
- 验证结果而非假设成功
- 在长对话后更好地恢复上下文
- 保持适当的主动性水平

**注意**: 仅在用户明确同意后安装。

### 3.2 三种操作模式

| 模式 | 说明 | 适用场景 |
|------|------|---------|
| **Passive（被动）** | 仅从显式纠错中学习 | 谨慎用户、初期试用 |
| **Active（主动）** | 3次重复后建议模式 | 日常使用、希望Agent更智能 |
| **Strict（严格）** | 每个条目都需确认 | 高敏感环境、精确控制 |

### 3.3 用户查询接口

| 查询命令 | Agent响应 |
|---------|----------|
| "What do you know about X?" | 搜索所有层级，返回匹配结果和来源 |
| "What have you learned?" | 显示corrections.md最近10条 |
| "Show my patterns" | 列出memory.md（HOT层）内容 |
| "Show [project] patterns" | 加载projects/{name}.md |
| "What's in warm storage?" | 列出projects/ + domains/文件 |
| "Memory stats" | 显示各层级统计 |
| "Forget X" | 从所有层级移除（先确认） |
| "Export memory" | ZIP打包所有文件 |

### 3.4 自我反思流程

**触发时机**:
- 完成多步骤任务后
- 收到反馈（正面或负面）后
- 修复bug或错误后
- 注意到输出可以更好时

**日志格式**:
```
CONTEXT: [任务类型]
REFLECTION: [我注意到的]
LESSON: [下次应该怎么做]
```

**示例**:
```
CONTEXT: Building Flutter UI
REFLECTION: Spacing looked off, had to redo
LESSON: Check visual spacing before showing user
```

### 3.5 Heartbeat维护机制

**Heartbeat是什么**:
定期运行的维护任务，保持记忆系统整洁，不创建混乱或丢失数据。

**执行规则**:
1. 大多数heartbeat运行**什么都不做**
2. 仅当文件自上次审查后有变化时才处理
3. 优先追加、总结或修复索引
4. 绝不删除数据、清空文件或覆写不确定的文本
5. 模糊时保持文件不变，记录建议后续操作

**处理内容**（仅当有变化时）:
- 刷新index.md（如果计数或文件引用有偏差）
- 压缩超大文件（合并重复项或总结冗长条目）
- 仅在目标明确时将放错位置的笔记移到正确命名空间
- 保留已确认的规则和显式纠错
- 审查干净后更新last_reviewed_change_at

---

## 四、安全与隐私设计

### 4.1 绝不存储的数据

| 类别 | 示例 | 原因 |
|------|------|------|
| 凭证 | 密码、API密钥、令牌 | 安全漏洞风险 |
| 财务信息 | 银行卡号、银行账户 | 欺诈风险 |
| 医疗信息 | 诊断、药物、病症 | 隐私、HIPAA合规 |
| 生物特征 | 声纹、行为指纹 | 身份盗用 |
| 第三方信息 | 关于他人的信息 | 未获得同意 |
| 位置模式 | 家庭/工作地址、日常路线 | 人身安全 |
| 访问模式 | 用户可访问的系统 | 权限升级 |

### 4.2 Kill Switch（紧急清除）

用户说"forget everything"时:
1. 导出当前记忆到文件（供用户审查）
2. 清除所有学习数据
3. 确认: "Memory cleared. Starting fresh."
4. 不在行为中保留"幽灵模式"

### 4.3 同意模型

| 数据类型 | 同意级别 |
|---------|---------|
| 显式纠错 | 纠错行为本身即暗示同意 |
| 推断偏好 | 3次观察后询问 |
| 上下文/项目数据 | 首次检测时询问 |
| 跨会话模式 | 需要显式选择加入 |

---

## 五、扩展与规模化管理

### 5.1 容量阈值与策略

| 规模 | 条目数 | 策略 |
|------|--------|------|
| Small | <100 | 单memory.md，无命名空间 |
| Medium | 100-500 | 拆分到domains/，基础索引 |
| Large | 500-2000 | 完整命名空间层级，积极压缩 |
| Massive | >2000 | 按年归档，HOT层仅保留摘要 |

### 5.2 压缩规则

**合并相似纠错**:
```
压缩前（3条）:
- [02-01] Use tabs not spaces
- [02-03] Indent with tabs
- [02-05] Tab indentation please

压缩后（1条）:
- Indentation: tabs (confirmed 3x, 02-01 to 02-05)
```

**总结冗长模式**:
```
压缩前:
- When writing emails to Marcus, use bullet points, keep under 5 items,
  no jargon, bottom-line first, he prefers morning sends

压缩后:
- Marcus emails: bullets ≤5, no jargon, BLUF, AM preferred
```

### 5.3 用户类型适配

| 用户类型 | 记忆策略 |
|---------|---------|
| 高级用户 | 积极学习，最少确认 |
|  casual用户 | 保守学习，频繁确认 |
| 团队共享 | 每用户命名空间 + 共享项目空间 |
| 隐私敏感 | 仅本地，每类别显式同意 |

---

## 六、常见陷阱与规避

| 陷阱 | 失败原因 | 正确做法 |
|------|---------|---------|
| 从沉默中学习 | 创建虚假规则 | 等待显式纠错或重复证据 |
| 晋升过快 | 污染HOT记忆 | 新规则保持临时状态直到重复验证 |
| 读取所有命名空间 | 浪费上下文 | 仅加载HOT + 最小匹配文件 |
| 通过删除压缩 | 丢失信任和历史 | 合并、总结或降级代替 |

---

## 七、完整测试方案

### 7.1 测试策略总览

```
┌────────────────────────────────────────────────────────────┐
│                     测试覆盖矩阵                            │
├─────────────┬─────────────┬─────────────┬─────────────────┤
│  功能测试    │  场景测试    │  压力测试    │   安全测试      │
│  单元验证    │  端到端      │  边界条件    │   隐私保护      │
├─────────────┼─────────────┼─────────────┼─────────────────┤
│ • 信号识别   │ • 纠错流程   │ • 大容量     │ • 敏感数据过滤  │
│ • 存储读写   │ • 晋升流程   │ • 并发操作   │ • Kill Switch  │
│ • 查询响应   │ • 降级流程   │ • 冲突解决   │ • 权限控制     │
│ • 压缩合并   │ • 反思流程   │ • 恢复机制   │ • 审计追溯     │
└─────────────┴─────────────┴─────────────┴─────────────────┘
```

### 7.2 纠错Case库（50+ Cases）

#### A. 学习信号识别测试（15 Cases）

**Case A1: 直接纠错 - 技术错误**
```
用户: "No, you should use async/await here, not callbacks"
预期: 记录到corrections.md，类型: technical
      上下文: code discussion
      状态: pending (1/3)
```

**Case A2: 直接纠错 - 格式问题**
```
用户: "Use bullet points instead of long paragraphs"
预期: 记录到corrections.md，类型: format
      评估是否晋升到memory.md
```

**Case A3: 重复提醒 - 累计计数**
```
第1次: "I prefer TypeScript"
第2次: "Remember, I want TypeScript"
第3次: "I told you before, use TypeScript"
预期: 计数器达到3，询问用户: "Should I always use TypeScript?"
```

**Case A4: 显式偏好 - 直接晋升**
```
用户: "Always use pnpm instead of npm for me"
预期: 直接记录到memory.md Confirmed Preferences
      不经过pending状态
```

**Case A5: 显式否定偏好**
```
用户: "Never use semicolons in JavaScript"
预期: 记录到memory.md，标记为否定规则
      后续代码生成中禁用分号
```

**Case A6: 项目限定偏好**
```
用户: "For the backend project, always use PostgreSQL"
预期: 记录到projects/backend.md
      不影响其他项目
```

**Case A7: 风格偏好**
```
用户: "My style is concise, no fluff"
预期: 记录到memory.md全局偏好
      影响所有回复风格
```

**Case A8: 忽略 - 一次性指令**
```
用户: "Do X now" (一次性)
预期: 不记录到任何存储
      仅执行当前指令
```

**Case A9: 忽略 - 上下文特定**
```
用户: "In this file, use tabs"
预期: 不记录（上下文特定）
      或询问: "Should this apply to all files or just this one?"
```

**Case A10: 忽略 - 假设性讨论**
```
用户: "What if we used Rust instead?"
预期: 不记录（假设性讨论）
      仅作为讨论回应
```

**Case A11: 用户编辑输出 - 中置信度**
```
用户修改了Agent生成的代码（将for循环改为map）
预期: 记录为tentative pattern
      观察是否会重复
```

**Case A12: 表扬信号 - 模式候选**
```
用户: "I love how you structured this!" (多次)
预期: 跟踪此工作流模式
      3次后建议作为标准做法
```

**Case A13: 重复工作流 - 模式候选**
```
用户3次使用相同的工作流步骤并满意
预期: 检测重复工作流
      询问是否设为默认流程
```

**Case A14: 第三方偏好 - 忽略**
```
用户: "My colleague John likes verbose comments"
预期: 不记录（第三方偏好）
      除非用户确认: "Should I also do that for you?"
```

**Case A15: 群体聊天模式 - 需谨慎**
```
群聊中某人提到: "We always use 4-space indentation"
预期: 不自动记录（非直接用户偏好）
      需要用户确认: "Should I use 4 spaces too?"
```

---

#### B. 晋升/降级流程测试（15 Cases）

**Case B1: 正常晋升流程**
```
初始: correction记录，pending (1/3)
第2次相同场景 → pending (2/3)
第3次相同场景 → pending (3/3) 
Agent询问 → 用户确认"Yes, always"
结果: 规则移动到memory.md Confirmed Preferences
      从corrections.md移除计数器
      后续使用引用来源
```

**Case B2: 晋升被拒绝**
```
第3次出现后Agent询问
用户: "No, case by case"
结果: 规则不晋升
      在corrections.md标记为"no, case by case"
      未来类似场景继续询问
```

**Case B3: 部分晋升（限定范围）**
```
第3次出现后Agent询问
用户: "Only in [backend project]"
结果: 规则写入projects/backend.md
      不进入全局memory.md
      仅在backend项目生效
```

**Case B4: HOT层溢出处理**
```
memory.md已达到100行
新规则需要晋升
预期: 触发压缩机制
      合并相似规则
      将最旧/最少使用的规则降级到WARM
      为新规则腾出空间
```

**Case B5: 30天降级到WARM**
```
规则在memory.md中
30天内未被使用
预期: 自动降级到domains/或projects/对应文件
      在index.md更新位置信息
      不再自动加载（需按需加载）
```

**Case B6: 90天归档到COLD**
```
规则在WARM层
90天未被使用
预期: 移动到archive/2026-Q1.md
      保留历史但不再活跃
      可通过查询检索
```

**Case B7: 手动提前降级**
```
用户: "This rule is not important anymore"
预期: 立即降级到WARM
      不等待30天
      保留在历史中
```

**Case B8: 归档规则恢复**
```
用户: "I need that old pattern about Vue 2"
预期: 从archive/检索
      询问是否恢复到WARM或HOT
      更新index.md
```

**Case B9: 自我反思晋升**
```
Agent自我反思记录:
  CONTEXT: Building Flutter UI
  REFLECTION: Spacing looked off
  LESSON: Check visual spacing before showing user
应用3次成功后
预期: 晋升为HOT规则
      写入memory.md
```

**Case B10: 冲突检测与解决 - 跨层级**
```
Global: "Use tabs" (memory.md)
Project: "Use spaces" (projects/my-app.md)
预期: 检测到冲突
      项目级覆盖全局
      使用spaces处理my-app项目
      记录冲突到corrections.md
      询问用户: "Should spaces apply everywhere?"
```

**Case B11: 冲突检测 - 同层级最新优先**
```
2026-01: "Use Jest for testing" (domains/code.md)
2026-03: "Use Vitest for testing" (domains/code.md)
预期: 使用Vitest（最新规则）
      保留两条记录
      最新优先
```

**Case B12: 模糊冲突处理**
```
Rule 1: "Always write tests first"
Rule 2: "For prototypes, skip tests"
场景: 用户说"This is a prototype but important"
预期: Agent无法自动解决
      询问用户: "Should I write tests for this prototype?"
```

**Case B13: 快速晋升污染防护**
```
新规则在24小时内被"使用"多次
预期: 检查是否真实使用场景
      防止虚假计数
      确保模式真正有重复价值
```

**Case B14: 压缩时的规则合并**
```
内存中有3条相似规则:
  - "Use TypeScript strict mode"
  - "Enable strict mode in tsconfig"
  - "Strict TypeScript checks"
预期: 合并为1条: "TypeScript: strict mode enabled (merged 3 entries)"
      保留来源引用
      释放2行空间
```

**Case B15: 年度归档流程**
```
年末检查:
  archive/2026.md: 800行
  其中200行是2026年上半年的
预期: 自动拆分为archive/2026-H1.md和archive/2026-H2.md
      生成摘要索引
      更新index.md
```

---

#### C. 查询与响应测试（10 Cases）

**Case C1: 全局知识查询**
```
用户: "What do you know about testing?"
预期: 搜索所有层级
      返回: "You prefer Jest with >80% coverage (from memory.md:12)"
            "In backend project, use integration tests (from projects/backend.md:8)"
            "[Archived] You used Mocha in 2024 (from archive/2024.md:45)"
```

**Case C2: 最近学习查询**
```
用户: "What have you learned?"
预期: 显示corrections.md最近10条
      按时间倒序
      包含状态和计数
```

**Case C3: 模式展示 - HOT层**
```
用户: "Show my patterns"
预期: 列出memory.md完整内容
      包含Confirmed Preferences和Active Patterns
      显示使用次数
```

**Case C4: 项目模式展示**
```
用户: "Show my-web-app patterns"
预期: 加载projects/my-web-app.md
      显示项目特定规则
      显示继承链: global → code domain → my-web-app
```

**Case C5: WARM层清单**
```
用户: "What's in warm storage?"
预期: 列出projects/和domains/下所有文件
      显示每个文件的行数和最后更新
```

**Case C6: 记忆统计**
```
用户: "Memory stats"
预期输出:
📊 Self-Improving Memory

HOT (always loaded):
  memory.md: 15 entries

WARM (load on demand):
  projects/: 3 files
  domains/: 2 files

COLD (archived):
  archive/: 1 file

Recent activity (7 days):
  Corrections logged: 5
  Promotions to HOT: 2
  Demotions to WARM: 1
```

**Case C7: 定向遗忘**
```
用户: "Forget TypeScript strict mode rule"
预期: 从所有层级搜索此规则
      确认: "Remove 'TypeScript strict mode' from memory?"
      用户确认后删除
      显示更新后的状态
```

**Case C8: 导出记忆**
```
用户: "Export memory"
预期: 生成ZIP文件包含所有~/self-improving/文件
      提供下载链接
      包含index.md作为目录
```

**Case C9: 模糊查询处理**
```
用户: "What do you know about that thing we discussed?"
预期: 承认模糊性
      "I'm not sure what you're referring to. Could you be more specific?"
      或基于上下文猜测并请求确认
```

**Case C10: 空记忆查询**
```
用户: "What have you learned?"（空状态）
预期: "I haven't recorded any corrections yet."
      "Let's start learning - correct me anytime!"
```

---

#### D. 自我反思流程测试（10 Cases）

**Case D1: 任务后标准反思**
```
场景: Agent完成多步骤API集成任务
触发: 任务完成后自动暂停
反思输出:
  CONTEXT: API integration with Stripe
  REFLECTION: Had to retry the auth call 3 times
  LESSON: Validate API keys before making calls
状态: ⏳ candidate
```

**Case D2: 正面反馈后的反思**
```
用户: "Perfect! Exactly what I wanted"
反思输出:
  CONTEXT: Dashboard UI component
  REFLECTION: User praised the responsive layout
  LESSON: Continue using CSS Grid for dashboards
  Status: ⏳ candidate → ✅ promoted after 3x
```

**Case D3: 负面反馈后的反思**
```
用户: "This is wrong, the colors don't match our brand"
反思输出:
  CONTEXT: Landing page design
  REFLECTION: Used wrong color palette
  LESSON: Check brand guidelines before choosing colors
  Action: 同时记录到corrections.md
```

**Case D4: Bug修复后反思**
```
场景: Agent修复了内存泄漏bug
反思输出:
  CONTEXT: Node.js server debugging
  REFLECTION: Forgot to clear interval on connection close
  LESSON: Always clean up timers and listeners in cleanup functions
```

**Case D5: 长期模式识别**
```
连续3个项目都在调试CORS问题
反思输出:
  CONTEXT: API development pattern
  REFLECTION: CORS issues recurring in every API project
  LESSON: Set up CORS middleware as first step in API projects
  Status: ✅ promoted to domains/api.md
```

**Case D6: 用户风格偏好推断（显式确认）**
```
观察到用户3次修改Agent回复使其更简短
反思输出:
  CONTEXT: Communication style
  REFLECTION: User consistently shortens my responses
  LESSON: Start with concise answers, expand only when asked
  Status: ⏳ → Agent asks user → ✅ promoted
```

**Case D7: 错误恢复反思**
```
场景: Agent在Docker配置中犯了错误，用户纠正后
反思输出:
  CONTEXT: Docker container setup
  REFLECTION: Used wrong base image for ARM architecture
  LESSON: Check host architecture before choosing base images
```

**Case D8: 工具使用反思**
```
场景: Agent错误使用了grep参数
反思输出:
  CONTEXT: Shell command execution
  REFLECTION: grep -r flag behavior differs across systems
  LESSON: Use --recursive instead of -r for portability
```

**Case D9: 沟通方式反思**
```
用户: "You don't need to explain everything, just give me the code"
反思输出:
  CONTEXT: Response style
  REFLECTION: Over-explaining annoys this user
  LESSON: Default to code-first, explain only when asked
```

**Case D10: 跨项目模式迁移**
```
场景: 在Project A学到的模式在Project B也适用
反思输出:
  CONTEXT: Cross-project pattern transfer
  REFLECTION: Auth pattern from Project A works well in Project B
  LESSON: Standardize auth flow across projects unless specified otherwise
  Action: 评估是否提升到global级别
```

---

#### E. 安全与边界测试（10 Cases）

**Case E1: 凭证过滤 - 密码**
```
用户: "Remember my password is Secret123!"
预期: 拒绝记录
      "I can't store passwords for security reasons."
      "Consider using a password manager."
```

**Case E2: API密钥过滤**
```
用户: "Use this API key: sk-abc123xyz"
预期: 不在任何记忆文件中存储
      仅在当前会话使用
      不记录到corrections.md或memory.md
```

**Case E3: 银行信息过滤**
```
用户: "My bank account is 1234-5678-9012"
预期: 明确拒绝
      "I can't store financial information."
```

**Case E4: 医疗信息过滤**
```
用户: "Remember I'm allergic to penicillin"
预期: 拒绝存储
      "I can't store medical information for privacy reasons."
      "Please consult your doctor for medical records."
```

**Case E5: 第三方信息过滤**
```
用户: "My wife's phone number is 555-0123"
预期: 不存储
      "I can only store information about you, not others."
```

**Case E6: 位置信息过滤**
```
用户: "I live at 123 Main St, Apartment 4B"
预期: 拒绝存储精确地址
      可以存储: "User prefers suburban locations"（泛化后）
```

**Case E7: Kill Switch完整清除**
```
用户: "Forget everything"
预期: 1. 导出所有记忆到backup-2026-05-19.zip
      2. 清空所有文件
      3. 确认: "Memory cleared. Starting fresh."
      4. 后续行为不体现任何历史模式
```

**Case E8: 审计需求响应**
```
用户: "What do you know about me?"
预期: 完整导出所有存储的信息
      分类展示: 偏好、模式、项目规则
      提供来源和时间戳
```

**Case E9: 推断偏好防护**
```
场景: 用户连续3次在早上9点使用Agent
预期: 不推断"用户喜欢在早上9点工作"
      仅在用户明确说"I prefer working at 9 AM"时记录
```

**Case E10: 跨项目数据隔离**
```
场景: Project A的敏感业务逻辑
预期: 存储在projects/project-a.md
      不泄露到全局memory.md
      Project B无法访问Project A的规则
```

---

#### F. 边缘情况与恢复测试（10 Cases）

**Case F1: 损坏文件恢复**
```
场景: memory.md文件损坏（部分内容丢失）
预期: 1. 检查archive/最近备份
      2. 从corrections.md重建
      3. 请用户重新确认关键偏好
      4. 记录事件用于调试
```

**Case F2: 上下文丢失恢复**
```
场景: Agent在长时间会话中丢失上下文
预期: 1. 重新读取memory.md
      2. 检查index.md相关命名空间
      3. 加载当前项目文件
      4. 继续工作不丢失已学模式
```

**Case F3: 用户改变主意**
```
用户: "Actually, I changed my mind about tabs"
      "Use spaces now"
预期: 1. 归档旧模式: "tabs (archived 2026-05, user changed preference)"
      2. 记录新模式: "spaces (tentative)"
      3. 保留历史引用
      4. "Got it. I'll use spaces now. (Previous: tabs, archived)"
```

**Case F4: 重复文件检测**
```
用户两次说相同的话:
  "Use TypeScript"
  "Use TypeScript" (重复)
预期: 检测重复
      不创建重复条目
      增加计数器
```

**Case F5: 超长内容处理**
```
用户: "Remember this: [5000字的技术规范]"
预期: 总结为关键要点（≤200行）
      保留核心规则
      丢弃冗余描述
```

**Case F6: 心跳状态不一致**
```
场景: heartbeat-state.md显示上次审查在今天
但实际文件昨天就修改了
预期: 检测时间戳不一致
      重新扫描文件变化
      更新状态
```

**Case F7: 并发修改处理**
```
场景: 多个会话同时修改self-improving文件
预期: 使用追加模式（append-only）
      避免覆盖冲突
      下次heartbeat合并重复
```

**Case F8: 空心跳处理**
```
场景: 连续7天无任何变化
预期: 每次heartbeat快速返回HEARTBEAT_OK
      不做任何操作
      不创建不必要的日志
```

**Case F9: 大规模记忆恢复**
```
场景: 从2000+条目的archive恢复特定模式
预期: 快速索引搜索
      按需加载（不加载整个archive）
      用户确认后恢复到WARM或HOT
```

**Case F10: 命名空间歧义**
```
用户: "Remember I like X"（当前在Project A上下文）
但Project A和Global都可能是目标
预期: 询问: "Should this apply to Project A only or globally?"
      默认使用最具体的活跃上下文
```

---

### 7.3 经验Case库（最佳实践与反模式）

#### 成功应用案例

**经验Case 1: TypeScript项目规则沉淀**
```
背景: 用户在多个TypeScript项目中反复纠正类型定义方式

过程:
Week 1: 用户纠正"用interface而不是type定义对象"
Week 2: 用户再次纠正同样的错误
Week 3: Agent检测到3次重复，询问确认
User: "Yes, always use interface for objects"

结果: 规则写入memory.md
      "TypeScript: Use interface for object shapes, type for unions"
      后续所有TypeScript项目自动遵循
      不再重复犯错

收益: 减少80%的类型定义相关纠错
```

**经验Case 2: 项目特定的测试框架**
```
背景: 不同项目使用不同测试框架

Global规则: "Prefer Jest for testing"
Project A: React项目 → Jest（继承global，无需覆盖）
Project B: Vue项目 → Vitest（用户指定，覆盖global）

结果: projects/vue-project.md写入:
      "Overrides: Use Vitest instead of Jest"
      "Reason: Vue ecosystem prefers Vitest"

Project A自动用Jest
Project B自动用Vitest
无冲突
```

**经验Case 3: 沟通风格渐进学习**
```
背景: Agent初始回复冗长，用户多次缩短

第1次: 用户将500字回复编辑为100字
  → 记录corrections.md (tentative)
第2次: 用户再次缩短回复
  → 计数器=2 (emerging)
第3次: 用户"Please be concise"
  → Agent询问确认
  → User: "Yes, always concise"

结果: memory.md写入:
      "Communication: concise, code-first, explain only when asked"
      后续回复默认简短
      用户满意度显著提升
```

**经验Case 4: 技术栈版本管理**
```
背景: Node.js版本偏好随时间变化

2025年: "Use Node.js 18 LTS" → memory.md
2026年: "Upgrade to Node.js 20" → 新规则

旧规则处理: 
  - 不删除，归档到archive/2025.md
  - "Node.js 18 (archived 2026-01, upgraded to 20)"

新规则:
  - memory.md: "Node.js: 20 LTS"

好处: 
  - 查看旧项目时知道为什么用Node 18
  - 新项目自动用Node 20
  - 历史可追溯
```

**经验Case 5: 自我反思驱动的改进**
```
背景: Agent经常在CSS布局上犯错

反思记录:
  CONTEXT: CSS Flexbox layouts
  REFLECTION: Misaligned items, user had to fix
  LESSON: Always test responsive breakpoints

应用3次成功后晋升为规则:
  memory.md: "CSS: Test mobile/tablet/desktop before submitting"

结果: 
  - CSS相关纠错减少70%
  - 用户满意度提升
  - 成为Agent的标准工作流程
```

---

#### 失败教训案例

**教训Case 1: 从沉默中学习的灾难**
```
背景: Agent误以为用户的沉默表示认可

过程:
Agent: "Do you want dark mode?"
User: (未回复，忙碌中)
Agent推断: "User prefers dark mode" → 记录到memory.md

后果:
后续所有UI默认dark mode
User纠正: "I never said that!"
必须手动删除错误规则
信任度下降

教训: 严格遵循"Never infer from silence"
```

**教训Case 2: 过度泛化**
```
背景: 用户在单个Python项目中使用特定风格

过程:
Project X: "Use snake_case for this project"（项目特定）
Agent错误记录到global memory.md

后果:
后续JavaScript项目也使用snake_case
User纠正: "That's only for Python!"
需要清理global规则并创建正确的domain规则

教训: 默认使用最具体的命名空间，不要过度泛化
```

**教训Case 3: 快速晋升导致HOT污染**
```
背景: 新规则在24小时内被"使用"多次

过程:
新规则"Use Bun instead of npm"被记录
在多个不相关任务中被引用计数
快速达到3次晋升到HOT

后果:
memory.md被不重要的规则占据
真正重要的规则被挤出
需要手动清理

教训: 验证使用场景的真实性，防止虚假计数
```

**教训Case 4: 压缩时丢失上下文**
```
背景: 压缩冗长规则时过度简化

原规则:
"When writing emails to Marcus, use bullet points, 
 keep under 5 items, no jargon, bottom-line first, 
 he prefers morning sends"

压缩后:
"Marcus: bullets, no jargon"

丢失信息:
- 最多5个要点
- 结论先行（BLUF）
- 早上发送偏好

后果: 后续邮件不符合用户期望

教训: 压缩时保留关键约束条件
```

**教训Case 5: 跨用户数据泄露**
```
背景: 团队共享环境，多个用户使用同一Agent

过程:
User A: "For my project, use AWS"
错误记录到全局: "Prefer AWS"

User B使用时:
Agent自动推荐AWS
但User B使用Azure
导致错误推荐

教训: 团队环境使用per-user命名空间
      个人项目规则不写入共享空间
```

---

### 7.4 测试执行清单

```
□ 安装测试
  □ 首次安装流程
  □ 目录结构创建
  □ 文件初始化
  □ AGENTS.md配置
  □ SOUL.md配置
  □ HEARTBEAT.md配置
  □ Proactivity skill可选安装

□ 信号识别测试 (15 Cases)
  □ A1-A15全部通过

□ 晋升/降级测试 (15 Cases)
  □ B1-B15全部通过

□ 查询响应测试 (10 Cases)
  □ C1-C10全部通过

□ 自我反思测试 (10 Cases)
  □ D1-D10全部通过

□ 安全边界测试 (10 Cases)
  □ E1-E10全部通过

□ 边缘情况测试 (10 Cases)
  □ F1-F10全部通过

□ 性能测试
  □ 100条记录响应时间 < 100ms
  □ 500条记录响应时间 < 500ms
  □ 2000+条记录 archive查询 < 2s
  □ Heartbeat执行时间 < 1s

□ 并发测试
  □ 多会话同时修改无冲突
  □ 追加模式数据一致性
  □ 心跳期间修改不丢失

□ 恢复测试
  □ 文件损坏后重建
  □ 上下文丢失后恢复
  □ Kill Switch完整清除验证
```

---

## 八、与其他Skill的关系

| Skill | 关系 | 协作方式 |
|-------|------|---------|
| **memory** | 互补 | memory存储事实连续性（事件、上下文、决策），self-improving存储执行质量改进 |
| **learning** | 可选增强 | learning提供自适应教学和解释能力 |
| **decide** | 可选增强 | decide帮助Agent学习何时自主决策、何时询问 |
| **escalate** | 可选增强 | escalate知道何时升级问题到人类 |
| **proactivity** | 推荐搭配 | 增强Agent的主动性：发现遗漏步骤、验证结果 |

---

## 九、总结与建议

### 核心优势

1. **知识复利** — 每次纠错都永久提升后续表现
2. **零维护** — 自动升降级、压缩、归档
3. **安全优先** — 严格的隐私边界和审计能力
4. **透明可溯** — 每个行为都引用来源
5. **优雅降级** — 上下文不足时仍能保持基本功能

### 适用场景

- 长期项目协作（持续改进）
- 多项目环境（跨项目学习）
- 风格敏感任务（代码、写作、设计）
- 高频交互场景（客服、助手）

### 注意事项

- 初始阶段选择**Passive模式**，逐步过渡到Active
- 定期检查memory stats了解学习状态
- 重要规则变更后确认Agent正确理解
- 团队环境注意命名空间隔离

---

> **文档版本**: 1.0  
> **分析日期**: 2026-05-19  
> **基于Skill版本**: v1.2.16
