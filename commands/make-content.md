---
description: "技术内容生产辅助工作流。当用户说'帮我做一条关于XX的视频'、'做一个XX的脚本'、'生成XX的内容素材'时触发。自动完成：资料搜索 → 知识提取 → 脚本生成 → PPT生成 → 飞书多维表格归档，产出脚本文案和PPT幻灯片素材。"
argument-hint: "技术主题，如：Docker容器、Kubernetes、Python装饰器"
allowed-tools: Read, Write, Bash, TodoWrite, Task
---

# 技术内容生产辅助工作流

**产出物**：脚本文案（口播稿）+ PPT幻灯片文件（.pptx），用于辅助人工录制技术视频。

## 工作流概览

```
用户输入主题
    ↓
Phase 1: 解析主题 + 初始化状态
    ↓
Phase 2: 搜索权威资料（talivy搜索skill）
    ↓
Phase 3: 飞书多维表格新建行
    ↓
Phase 4: 提取结构化知识块
    ↓
Phase 5: 生成短视频脚本文案
    ↓
Phase 6: 生成PPT幻灯片大纲
    ↓
Phase 7: 生成PPT文件（.pptx）
    ↓
Phase 8: 上传所有产出物到飞书多维表格
    ↓
Phase 9: 标记完成 + 输出摘要
```

---

## Phase 1：解析主题 + 初始化状态

**目标**：提取主题，建立状态文件。

**步骤**：

1. 调用 `topic-parser` agent 解析 $ARGUMENTS
   - 若 $ARGUMENTS 为空，从用户消息中提取
   - 输出：`extracted_topic`、`search_terms`、`category`

2. 创建 TodoWrite 任务列表（9个步骤）

3. 创建状态文件 `.local.md`：

```
---
workflow: tech-content-producer
status: in_progress
created_at: [当前时间]
topic: [提取的主题]
---

## 工作流状态

- **主题**：[topic]
- **当前阶段**：Phase 1 - 已初始化
- **记录ID**：[待填入]
- **PPT文件**：[待填入]

## 中间产物

- search_results: [待填入]
- knowledge_blocks: [待填入]
- video_script: [待填入]
- ppt_outline: [待填入]
- ppt_file_path: [待填入]
- source_urls: [待填入]
```

4. 确认主题提取正确，向用户说明：
   > "已解析主题：**[topic]**，开始自动化内容生产流程，预计需要几分钟。"

---

## Phase 2：搜索权威资料

**目标**：获取3轮搜索结果，整合原始资料。

**步骤**：

1. 更新状态：当前阶段 = Phase 2

2. 调用 `content-researcher` agent，`operation: "search"`：
   - 传入：`topic`、`search_terms`、`category`
   - 执行三轮搜索（官方源 / 教程实践 / 避坑反例）

3. 将搜索结果写入 `.local.md`：
   - `search_results`: 搜索结果列表
   - `source_urls`: 所有来源链接

4. 向用户报告：
   > "资料搜索完成，获取到 N 条参考资料。"

---

## Phase 3：飞书多维表格新建行

**目标**：在"视频内容生产管理"表中创建记录，获取 record_id。

**步骤**：

1. 更新状态：当前阶段 = Phase 3

2. 调用 `feishu-uploader` agent，`operation: "create_row"`：
   - 传入：`topic`、`raw_data`（搜索结果）

3. 将 `record_id` 写入 `.local.md`

4. 错误处理：若创建失败，继续执行（后续补传），记录错误到状态文件

---

## Phase 4：提取结构化知识块

**目标**：从原始资料中提取5类知识块（What/Why/How/陷阱/案例）。

**步骤**：

1. 更新状态：当前阶段 = Phase 4

2. 调用 `content-researcher` agent，`operation: "extract"`：
   - 传入：`raw_content`（来自Phase 2的搜索内容）、`topic`

3. 验证知识块覆盖5种类型（concept/principle/step/warning/example）
   - 若缺失某类型，补充生成

4. 将知识块写入 `.local.md`

5. 调用 `feishu-uploader` agent，`operation: "update_fields"`：
   - 更新"结构化知识点"字段

---

## Phase 5：生成短视频脚本文案

**目标**：将知识块转化为口播脚本（Hook + Body + CTA）。

**步骤**：

1. 更新状态：当前阶段 = Phase 5

2. 加载 `short-video-script` skill

3. 调用 `script-writer` agent：
   - 传入：`knowledge_blocks`、`topic`、`platform: "抖音"`、`target_duration_sec: 75`

4. 验证脚本：
   - Hook 前3秒有钩子
   - Body 3-4段，每段15-20秒
   - 总时长60-90秒（约180-270字）
   - CTA 单一行动

5. 将脚本写入 `.local.md`

6. 调用 `feishu-uploader` agent 更新"视频脚本"字段

---

## Phase 6：生成PPT幻灯片大纲

**目标**：根据脚本生成5-8张幻灯片的结构大纲。

**步骤**：

1. 更新状态：当前阶段 = Phase 6

2. 调用 `ppt-outline-generator` agent：
   - 传入：`video_script`（来自Phase 5）、`knowledge_blocks`

3. 验证大纲：
   - 幻灯片数量 5-8 张
   - 每张幻灯片有 `script_ref` 对应
   - 有 `visual_description`

4. 将大纲写入 `.local.md`

5. 调用 `feishu-uploader` agent 更新"PPT大纲"字段

---

## Phase 7：生成PPT文件

**目标**：根据大纲使用 PptxGenJS 生成 .pptx 文件。

**步骤**：

1. 更新状态：当前阶段 = Phase 7

2. 加载 `pptx` skill（本系统内置版本）

3. 根据大纲JSON生成 PptxGenJS 脚本：
   - 使用大纲中指定的主题配色
   - 逐张生成幻灯片
   - 代码幻灯片使用深色代码块
   - 对比幻灯片使用左右分栏

4. 输出路径：
   ```
   d:\workspace\auto_video_workflow_openclaw\output\{topic}_{YYYYMMDD_HHmmss}.pptx
   ```
   （若 output 目录不存在，先创建）

5. 内容QA：
   ```bash
   python -m markitdown output.pptx
   ```
   检查内容完整，无占位符残留

6. 视觉QA（使用 subagent）：
   - 转为图片后检查布局、对比度、溢出等问题
   - 发现问题则修复后重新验证

7. 将文件路径写入 `.local.md`

---

## Phase 8：上传所有产出物

**目标**：将脚本、大纲、PPT文件、来源链接全部同步到飞书多维表格。

**步骤**：

1. 更新状态：当前阶段 = Phase 8

2. 调用 `feishu-uploader` agent，`operation: "update_fields"`：
   - 更新字段：视频脚本、PPT大纲、来源链接

3. 调用 `feishu-uploader` agent，`operation: "upload_ppt"`：
   - 上传 .pptx 文件作为附件

4. 错误处理：若上传失败，在来源链接字段记录本地文件路径

---

## Phase 9：标记完成 + 输出摘要

**目标**：将记录状态改为"已完成"，向用户报告产出物。

**步骤**：

1. 调用 `feishu-uploader` agent，`operation: "complete"`：
   - 状态改为"已完成"
   - 记录完成时间

2. 更新 `.local.md`：
   - `status: completed`
   - `completed_at: [当前时间]`

3. 向用户输出完成摘要：

```
✅ 内容生产完成！

**主题**：[topic]
**飞书多维表格**：[bitable_url]
**PPT文件**：[本地路径]

**脚本摘要**：
- 时长预估：[duration]
- Hook：[hook文案前20字]...
- 正文：[N]段
- CTA：[cta文案]

**PPT摘要**：
- 共 [N] 张幻灯片
- 主题配色：[theme]

接下来可以：录制视频、调整PPT样式、修改脚本文案。
```

---

## 错误处理规则

任意阶段发生不可恢复的错误时：

1. 将错误信息写入 `.local.md`
2. 若 `record_id` 已存在，调用 `feishu-uploader` agent `operation: "fail"` 更新状态
3. 向用户报告：
   - 哪个阶段失败
   - 错误原因
   - 建议解决方案

## 中断恢复

若工作流中途中断，重新触发时：

1. 读取 `.local.md` 检查状态
2. 若 `status: in_progress` 且 `record_id` 已存在，从上次中断的阶段继续
3. 不重新创建多维表格行
