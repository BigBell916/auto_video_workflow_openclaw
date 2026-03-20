---
name: short-video-script
description: "将结构化知识点块转化为短视频脚本文案。在技术内容生产工作流中，当需要把提炼好的技术知识点改造成短视频口播稿时触发。输出包含：开场钩子（Hook）、正文分段（Body）、行动引导（CTA）以及对应的PPT幻灯片建议。触发关键词：生成脚本、写脚本、create script、video script。"
---

# 短视频脚本技能

将技术知识点结构体转化为适合抖音/B站/视频号的短视频脚本文案。

## 适用场景

- 将知识块JSON转化为口播脚本
- 为技术教程生成短视频内容
- 将官方文档改造成易懂的短视频形式

## 输入格式

接受结构化知识点块（JSON）：

```json
{
  "topic": "主题名称",
  "knowledge_blocks": [
    {
      "id": "kb-001",
      "type": "concept|principle|step|warning|example|comparison",
      "title": "知识点标题",
      "content": "详细内容",
      "key_points": ["要点1", "要点2"],
      "analogy": "类比说明（可选）",
      "visual_suggestion": "建议展示的画面"
    }
  ],
  "target_duration_sec": 75,
  "platform": "抖音|B站|视频号"
}
```

## 输出格式

```json
{
  "metadata": {
    "topic": "主题",
    "duration_estimate": "75s",
    "platform": "抖音",
    "audience": "初级开发者"
  },
  "hook": {
    "duration": "3s",
    "text": "开场钩子文案",
    "visual": "画面方向",
    "audio": "音效/音乐建议"
  },
  "body": [
    {
      "segment": 1,
      "duration": "15s",
      "text": "口播文案，每句不超过15字",
      "visual": "画面方向",
      "on_screen_text": "屏幕字幕建议"
    }
  ],
  "cta": {
    "duration": "5s",
    "text": "行动引导文案",
    "visual": "画面方向"
  },
  "ppt_suggestions": [
    {
      "slide": 1,
      "layout": "布局类型",
      "title": "幻灯片标题",
      "key_visual": "主视觉建议",
      "script_ref": "hook|body-1|body-2|cta"
    }
  ]
}
```

## 脚本写作规则

详见：[script-format.md](references/script-format.md)

### 核心原则

**Hook（前3秒）**—— 唯一目的：让观众不划走
- 选择以下5种模式之一：
  1. **反常识**："90%的人用Docker都用错了……"
  2. **痛点**："代码在你电脑跑，到别人那就崩，解决了吗？"
  3. **数字冲击**："用这一行命令，部署时间从3天缩到3分钟"
  4. **好奇缺口**："为什么大厂都不直接用虚拟机？"
  5. **直接挑战**："你能在60秒内解释清楚Docker吗？"
- 禁止以"今天给大家分享"、"在这个视频里"开头

**Body（正文）**—— 每段15-20秒，共3-4段
- 第1段：What（定义+类比）
- 第2段：Why（解决什么问题）
- 第3段：How（基本用法/核心步骤）
- 第4段：Pro Tip（避坑/进阶技巧）
- 每句不超过15字，可朗读，加`[停顿]`提示换气

**CTA（最后3-5秒）**—— 单一清晰的行动
- "想要完整教程？评论区扣1"
- "关注我，每天一个技术干货"
- "保存这条视频，下次用得着"

### 文案风格
- 用"你"直接对话观众
- 技术术语出现即解释（首次出现用括号加白话解释）
- 用类比替代专业描述（Docker = 集装箱）
- 加强调词：**粗体**标注关键词，全大写标注重点名词

## 各平台差异

| 平台 | 时长 | 风格 | 特点 |
|------|------|------|------|
| 抖音 | 60-90s | 轻快娱乐 | 节奏快，钩子强，音效强调 |
| B站 | 60-180s | 技术深度 | 可更技术，代码演示受欢迎 |
| 视频号 | 60-90s | 专业干货 | 偏职场，强调实用价值 |

## 参考资料

- 完整格式示例：[script-format.md](references/script-format.md)
- 技术内容写作指南：[tech-topics-guide.md](references/tech-topics-guide.md)
