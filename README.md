# 技术内容生产辅助系统

自动化将技术主题转化为**脚本文案 + PPT幻灯片素材**，辅助人工录制技术视频。

> **注意**：本系统产出的是脚本文案和PPT素材，而非视频文件本身。

---

## 系统架构

```
用户在飞书说："帮我做一条关于Docker的视频"
                ↓
        make-content 工作流（9步编排）
       /          |           |          \
topic-parser  content-   script-    ppt-outline-
              researcher  writer     generator
                               ↓
                           pptx skill（内置）
                               ↓
                       feishu-uploader
                               ↓
                     飞书多维表格（归档完成）
```

---

## 安装方法

**方式一：启动时加载（本地开发推荐）**

```bash
cc --plugin-dir d:\workspace\auto_video_workflow_openclaw
```

**方式二：在 Openclaw 会话中安装**

```
/plugin install tech-content-producer@d:\workspace\auto_video_workflow_openclaw
```

安装后 Openclaw 自动发现 `commands/`、`agents/`、`skills/` 目录下的所有组件，无需手动注册。

---

## 使用方法

在飞书机器人对话窗口发送：

```
帮我做一条关于 Docker容器 的视频
帮我做一条关于 Kubernetes调度原理 的视频
帮我做一条关于 Python装饰器 的视频
```

也可以直接在 Openclaw 使用：

```
/make-content Docker容器
```

---

## 工作流步骤

| 步骤 | 操作 | 执行者 |
|------|------|--------|
| Phase 1 | 解析主题，初始化状态 | topic-parser agent |
| Phase 2 | 搜索3轮权威资料 | content-researcher agent |
| Phase 3 | 飞书多维表格新建行 | feishu-uploader agent |
| Phase 4 | 提取结构化知识块 | content-researcher agent |
| Phase 5 | 生成短视频脚本文案 | script-writer agent + short-video-script skill |
| Phase 6 | 生成PPT幻灯片大纲 | ppt-outline-generator agent |
| Phase 7 | 生成PPT文件（.pptx） | pptx skill（内置） |
| Phase 8 | 上传所有产出物到飞书 | feishu-uploader agent |
| Phase 9 | 标记完成，输出摘要 | feishu-uploader agent |

---

## 产出物

每次运行后产出：

1. **视频脚本文案**（JSON格式，含Hook/Body/CTA及画面方向）
2. **PPT幻灯片文件**（.pptx，保存于 `output/` 目录）
3. **飞书多维表格记录**（含全部中间产物和来源链接）

---

## 文件结构

```
auto_video_workflow_openclaw/
├── .claude-plugin/
│   └── plugin.json              # 插件注册文件
├── commands/
│   └── make-content.md          # 主工作流（9步编排）
├── skills/
│   ├── short-video-script/      # 脚本生成技能
│   │   ├── SKILL.md
│   │   └── references/
│   │       ├── script-format.md
│   │       └── tech-topics-guide.md
│   └── pptx/                    # PPT生成技能（自包含）
│       ├── SKILL.md
│       ├── pptxgenjs.md
│       └── editing.md
├── agents/
│   ├── topic-parser.md
│   ├── content-researcher.md
│   ├── script-writer.md
│   ├── ppt-outline-generator.md
│   └── feishu-uploader.md
└── output/                      # PPT输出目录（自动创建）
```

---

## 前置要求

- Openclaw 已连接飞书机器人
- 飞书多维表格权限已开启
- talivy 搜索 skill 已安装（用于资料搜索）
- 飞书中已创建"视频内容生产管理"多维表格（或首次运行时手动创建）

### 飞书多维表格字段设置

创建以下字段（首次使用前需手动建表）：

| 字段名 | 类型 |
|--------|------|
| 主题 | 文本 |
| 创建时间 | 日期时间 |
| 完成时间 | 日期时间 |
| 状态 | 单选（选项：处理中/已完成/失败） |
| 原始资料 | 多行文本 |
| 结构化知识点 | 多行文本 |
| 视频脚本 | 多行文本 |
| PPT大纲 | 多行文本 |
| PPT文件 | 附件 |
| 来源链接 | 多行文本 |
| 错误信息 | 多行文本 |

### PPT生成依赖

```bash
npm install -g pptxgenjs
pip install "markitdown[pptx]"
```

---

## 验证方法

1. 发送"帮我做一条关于Docker的视频"
2. 观察飞书多维表格是否新增一行，状态为"处理中"
3. 等待工作流完成，检查：
   - 表格行中各字段是否填入
   - PPT文件是否作为附件上传
   - 状态是否变为"已完成"
4. 查看 `output/` 目录确认 .pptx 文件生成
