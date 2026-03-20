# 技术内容生产辅助系统 — 需求文档

> **产出物说明**：本系统产出的是**脚本文案 + PPT幻灯片素材**，用于辅助人工录制技术视频，而非直接生成视频文件。

---

## 一、系统触发方式

Openclaw 安装后，在飞书机器人对话窗口，用户直接下达指令：

> "帮我做一条关于 **XX主题** 的视频"

系统自动识别意图，启动预设的 `make-content` 自动化工作流。

---

## 二、工作流程（按顺序执行，共9步）

1. **主题解析与初始化**
   - 调用 `topic-parser` 子智能体，从用户消息中提取技术主题词
   - 生成搜索关键词变体（中英文）
   - 初始化工作流状态文件（`.local.md`），支持中断后恢复

2. **资料搜索**
   - 调用 `content-researcher` 子智能体，执行三轮搜索：
     - 第1轮：官方文档/GitHub 权威源
     - 第2轮：教程与最佳实践
     - 第3轮：常见错误与避坑
   - 使用已安装的 talivy 搜索 skill

3. **飞书多维表格新建行**
   - 调用 `feishu-uploader` 子智能体，在"视频内容生产管理"表中新建记录
   - 写入主题、创建时间、状态="处理中"、原始资料

4. **知识点结构化提取**
   - 调用 `content-researcher` 子智能体，从原始资料提取结构化知识块
   - 必须覆盖5类：概念（What）/ 原理（Why）/ 步骤（How）/ 常见陷阱 / 真实案例
   - 输出标准化 JSON 格式（每块含：类型、标题、内容、要点、类比、视觉建议、来源）

5. **生成短视频脚本文案**
   - 调用 `script-writer` 子智能体 + `short-video-script` skill
   - 输出 Hook / Body（3-4段）/ CTA 结构的口播脚本
   - 每段含画面方向和屏幕字幕建议
   - 目标时长：60-90秒

6. **生成PPT幻灯片大纲**
   - 调用 `ppt-outline-generator` 子智能体
   - 根据脚本生成 5-8 张幻灯片的结构大纲
   - 每张幻灯片对应脚本段落，含布局类型和视觉描述

7. **生成PPT文件**
   - 调用本系统内置的 `pptx` skill（自包含副本，随插件安装，不依赖外部路径）
   - 使用 PptxGenJS 从大纲生成完整 .pptx 文件
   - 执行内容QA（markitdown验证）和视觉QA（subagent检查布局）
   - 输出至 `output/` 目录

8. **保存所有产出物到飞书多维表格**
   - 调用 `feishu-uploader` 子智能体，将以下内容写入对应条目：
     - 结构化知识点（JSON）
     - 视频脚本文案（JSON）
     - PPT幻灯片大纲（JSON）
     - PPT文件（作为附件上传）
     - 来源链接列表

9. **标记任务完成**
   - 调用 `feishu-uploader` 子智能体，将状态改为"**已完成**"，写入完成时间
   - 向用户输出完成摘要（主题、飞书链接、PPT路径、脚本预览）

---

## 三、系统设计要求

- 整个系统设计为 **可被 Openclaw 直接安装执行的 workflow**
- 不是单个 skill，而是**完整的多步骤工作流**，由 `make-content` 命令统一调度
- 包含：触发命令、主工作流、子智能体、内置技能、状态管理
- **不修改**主智能体（main）的现有设置，由二级子智能体执行所有具体任务
- 支持**中断恢复**：通过 `.local.md` 状态文件记录进度，重新触发时从中断处继续

---

## 四、系统文件结构

```
auto_video_workflow_openclaw/
├── .claude-plugin/
│   └── plugin.json                      # 插件注册（声明skills和command）
├── commands/
│   └── make-content.md                  # 主工作流（9步编排+错误处理）
├── skills/
│   ├── short-video-script/              # 脚本生成技能（新建）
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── script-format.md         # 完整脚本示例
│   │       └── tech-topics-guide.md     # Hook词库+类比词库
│   └── pptx/                            # PPT生成技能（自包含副本）
│       ├── SKILL.md                     # 针对技术内容场景适配
│       ├── pptxgenjs.md                 # PptxGenJS完整API参考
│       └── editing.md                   # 模板编辑工作流
├── agents/
│   ├── topic-parser.md                  # 主题解析子智能体
│   ├── content-researcher.md            # 资料搜索+知识提取子智能体
│   ├── script-writer.md                 # 脚本生成子智能体
│   ├── ppt-outline-generator.md         # PPT大纲生成子智能体
│   └── feishu-uploader.md               # 飞书多维表格操作子智能体
└── output/                              # PPT文件输出目录（运行时自动创建）
```

---

## 五、飞书多维表格字段设计

表名：**视频内容生产管理**（需手动创建）

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 主题 | 文本 | 内容主题词 |
| 创建时间 | 日期时间 | 工作流启动时间 |
| 完成时间 | 日期时间 | 工作流结束时间 |
| 状态 | 单选 | 处理中 / 已完成 / 失败 |
| 原始资料 | 多行文本 | 搜索结果JSON |
| 结构化知识点 | 多行文本 | 知识块JSON |
| 视频脚本 | 多行文本 | 脚本JSON |
| PPT大纲 | 多行文本 | 大纲JSON |
| PPT文件 | 附件 | 上传的.pptx文件 |
| 来源链接 | 多行文本 | 参考资料URL列表 |
| 错误信息 | 多行文本 | 失败时的错误详情 |

---

## 六、已完成的准备

- Openclaw 已安装并连通飞书机器人
- 已为 Openclaw 开启飞书多维表格权限
- 已为 Openclaw 安装 talivy 搜索 skill
- 由 Openclaw 二级子智能体执行具体任务，不修改主智能体（main）现有设置

---

## 七、依赖环境

```bash
npm install -g pptxgenjs          # PPT生成（必须）
pip install "markitdown[pptx]"    # PPT内容验证（必须）
```

---

## 八、安装与使用

### 安装插件

**本地直接加载（推荐）**：

在 Openclaw 启动时指定插件目录：
```bash
cc --plugin-dir d:\workspace\auto_video_workflow_openclaw
```

或在 Openclaw 会话中运行：
```
/plugin install tech-content-producer@d:\workspace\auto_video_workflow_openclaw
```

安装后 Openclaw 会自动发现 `commands/`、`agents/`、`skills/` 目录下的所有组件，无需手动注册。

### 触发工作流

安装后，在飞书机器人对话窗口直接发送：

```
帮我做一条关于 Docker容器 的视频
帮我做一条关于 Kubernetes调度原理 的视频
```

或在 Openclaw 中直接调用命令：

```
/make-content Docker容器
```

### 首次使用前置步骤

1. 安装依赖环境（见第七节）
2. 在飞书中手动创建"视频内容生产管理"多维表格（按第五节字段列表建好列）
3. 将多维表格的 `app_token` 和 `table_id` 配置到 Openclaw 的飞书集成设置中

### requirement.md 是否需要包含在插件中

不需要。本文件是设计文档，不影响插件功能。Openclaw 只识别 `.claude-plugin/`、`commands/`、`agents/`、`skills/` 目录，其余文件（如本文件、`output/`）会被忽略。保留在项目根目录供开发参考即可。
