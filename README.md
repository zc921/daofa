# AI网文小说创作助手

基于**道法术器**框架的AI网文小说创作辅助系统，提供从创意构思到落地工具的全流程辅助。

## 定位

专业级创作辅助系统，不是代笔神器。AI是助手，不是作者。独特的人物设计、核心剧情走向、个人风格和深层主题必须由作者本人决定。

## 核心功能

### 道（概念层）—— 写什么与为什么写
- 故事核心锚定系统（核心三问、灵魂关键词）
- 故事偏航检测与纠偏
- 新手方向引导 / 老手纠偏

### 法（规则层）—— 怎么写才合规、好看、一致
- 内容合规检查（敏感词/版权保护）
- 黄金三章法则
- 叙事弧线框架
- 人物逻辑规则
- 节奏控制规则
- 四维评估模型（剧情/人物/世界观/情感）

### 术（技法层）—— 直接解决写作难题
- 卡文解决方案（世界观构建/人物生成/灵感混搭）
- 大纲管理系统（非线性大纲/节奏热力图/伏笔管理）
- 文笔提升技法（场景生成/对话生成/风格模仿）
- 逻辑一致性检查（时间线/战力体系/人物行为）
- 节奏优化（情感曲线/亮点毒点识别）

### 器（工具层）—— 将能力转化为可用工具
- 项目文件系统集成
- 核心工作命令
- 长期记忆机制

## 命令速查表

| 命令 | 功能 | 触发场景 |
|------|------|----------|
| `/init` | 项目初始化 | 新建小说 |
| `/anchor` | 核心锚定/偏航检测 | 故事偏航 |
| `/brainstorm` | 灵感激发 | 卡文 |
| `/character` | 人物生成 | 需要新角色 |
| `/worldbuild` | 世界观构建 | 设定世界 |
| `/outline` | 大纲管理 | 规划剧情 |
| `/chapter` | 章节生成 | 写新章节 |
| `/foreshadow` | 伏笔管理 | 埋设/回收伏笔 |
| `/check` | 逻辑一致性检查 | 检查bug |
| `/evaluate` | 四维评估 | 质量检查 |
| `/optimize` | 节奏优化 | 节奏问题 |
| `/rewrite` | 改写优化 | 文笔提升 |
| `/style` | 风格调整 | 风格转换 |

## 项目结构

```
项目根目录/
├── .trae/skills/ai-novel-creator/
│   └── SKILL.md                # Skill定义文件
├── .writerHelper/novelWorkbench/
│   ├── outline.json            # 大纲（核心锚定）
│   ├── outline_details.json    # 细纲（章节规划）
│   ├── settings.json           # 全局设置
│   ├── works.json              # 作品管理
│   ├── timelineNetwork.json    # 时间线/伏笔网络
│   ├── rules.json              # 写作规则
│   ├── types/typing.md         # 类型定义
│   └── settings/
│       ├── characters.json     # 人物设定
│       ├── world.json          # 世界设定
│       ├── skills.json         # 技能设定
│       ├── items.json          # 物品设定
│       ├── scenes.json         # 场景设定
│       └── factions.json       # 势力设定
├── 章节/                        # 章节内容
├── 大纲.md                      # 大纲文档
├── 细纲.md                      # 细纲文档
├── 设定.md                      # 设定文档
├── 时间线.md                    # 时间线文档
└── 引导.md                      # 引导文档
```

## 使用方式

在Trae IDE中使用本Skill，通过自然语言与AI助手交互即可触发相应功能。

## 最优使用工作流

### 标准创作流程

1. **立项（道）**：确定题材、核心概念、主角类型，执行 `/init` 完成核心三问
2. **设定（法+术）**：确定核心人物、世界观方向，执行 `/character` 和 `/worldbuild`
3. **大纲（法+术）**：确定关键剧情节点和人物弧线，执行 `/outline` 生成完整大纲
4. **创作（术+器）**：循环执行 `/chapter` 生成章节，每5章执行 `/evaluate`，每卷末执行 `/anchor`
5. **优化（术）**：执行 `/rewrite` 或 `/style` 优化文笔，执行 `/optimize` 优化节奏

### 关键原则

1. 作者始终是最终决策者
2. 先定后写：先完成道和法层面的确定，再进入术和器的执行
3. 定期校准：每卷执行偏航检测
4. 渐进细化：大纲从粗到细，设定从核心到外围
5. 人机交替：AI生成→作者修改→AI检查→作者确认

## 核心文件速查

| 文件 | 用途 | 关键字段 |
|------|------|----------|
| `outline.json` | 大纲核心 | summary, conflict, sellingPoint, volume_outline |
| `outline_details.json` | 章节细纲 | volumes[].chapters[] |
| `settings/characters.json` | 人物设定 | name, description |
| `settings/world.json` | 世界设定 | name, description |
| `timelineNetwork.json` | 伏笔/时间线 | nodes[], relations[] |
| `rules.json` | 写作规则 | forbiddenWords, forbiddenSentences, writingTechniques |
