# 脚本格式完整示例

## 示例主题：Docker 容器

### 输入：知识块JSON

```json
{
  "topic": "Docker容器",
  "knowledge_blocks": [
    {
      "id": "kb-001",
      "type": "concept",
      "title": "什么是Docker",
      "content": "Docker是一个容器化平台，将应用和依赖打包成标准容器",
      "key_points": ["轻量级", "可移植", "环境一致"],
      "analogy": "软件界的集装箱",
      "visual_suggestion": "集装箱装船动画"
    },
    {
      "id": "kb-002",
      "type": "principle",
      "title": "容器vs虚拟机",
      "content": "容器共享宿主机内核，比虚拟机轻量100倍",
      "key_points": ["秒级启动", "MB级占用", "无需完整OS"],
      "visual_suggestion": "VM vs Docker架构对比图"
    },
    {
      "id": "kb-003",
      "type": "step",
      "title": "基础用法",
      "content": "docker run -d -p 80:80 nginx",
      "key_points": ["一行命令启动", "端口映射", "后台运行"],
      "visual_suggestion": "终端录屏"
    },
    {
      "id": "kb-004",
      "type": "warning",
      "title": "数据持久化陷阱",
      "content": "容器删除后数据丢失，必须用数据卷挂载",
      "key_points": ["不要存数据在容器内", "用-v挂载数据卷"],
      "visual_suggestion": "数据消失动画+正确做法对比"
    }
  ],
  "target_duration_sec": 75,
  "platform": "抖音"
}
```

### 输出：视频脚本JSON

```json
{
  "metadata": {
    "topic": "Docker容器",
    "duration_estimate": "75s",
    "platform": "抖音",
    "audience": "初级开发者"
  },
  "hook": {
    "duration": "3s",
    "text": "代码在你电脑跑，到别人那就崩？[停顿] 用Docker，这个问题永远消失！",
    "visual": "开发者抓狂表情特写 → Docker鲸鱼logo放大出现",
    "audio": "紧张音效3秒 → 轻快转场音"
  },
  "body": [
    {
      "segment": 1,
      "duration": "15s",
      "text": "Docker就像**软件界的集装箱**。[停顿] 把你的代码和所有依赖，打包成一个标准盒子。[停顿] 在哪里都能跑，完全一样。",
      "visual": "集装箱装船动画 → 代码打包进箱子 → 在多种系统运行",
      "on_screen_text": "一次构建，到处运行"
    },
    {
      "segment": 2,
      "duration": "18s",
      "text": "传统虚拟机要装整个操作系统，几个GB。[停顿] Docker直接共享主机内核，[停顿] 启动只要**几秒**，占用只要**几十MB**。[停顿] 效率直接翻10倍。",
      "visual": "VM架构图（厚重感） → Docker架构图（轻量感） → 性能数字放大显示",
      "on_screen_text": "VM: 几GB | Docker: 几十MB"
    },
    {
      "segment": 3,
      "duration": "20s",
      "text": "用起来也超简单。[停顿] 一行命令启动一个nginx服务器：[停顿] docker run -d -p 80:80 nginx [停顿] 就这样，你的网站跑起来了。",
      "visual": "终端录屏 → 输入命令高亮 → 浏览器打开localhost显示页面",
      "on_screen_text": "$ docker run -d -p 80:80 nginx"
    },
    {
      "segment": 4,
      "duration": "14s",
      "text": "新手最常犯的错误：[停顿] 把数据存在容器里！[停顿] 容器一删，数据全没。[停顿] 记住：**用 -v 挂载数据卷**，数据才是安全的。",
      "visual": "容器删除 → 数据消失动画（红色警告）→ -v命令正确示范（绿色）",
      "on_screen_text": "⚠️ 数据要用 -v 挂载！"
    }
  ],
  "cta": {
    "duration": "5s",
    "text": "想要Docker完整速查表？[停顿] 评论区扣**1**！关注我，每天一个技术干货。",
    "visual": "速查表封面展示 → 关注按钮脉冲高亮",
    "audio": "积极上扬的结束音乐"
  },
  "ppt_suggestions": [
    {
      "slide": 1,
      "layout": "title-center",
      "title": "Docker容器技术",
      "key_visual": "Docker鲸鱼logo + 蓝绿色背景",
      "script_ref": "hook"
    },
    {
      "slide": 2,
      "layout": "content-right-visual-left",
      "title": "什么是Docker？",
      "key_visual": "集装箱图标 + 3个要点",
      "script_ref": "body-1"
    },
    {
      "slide": 3,
      "layout": "comparison",
      "title": "容器 vs 虚拟机",
      "key_visual": "左VM架构/右Docker架构对比",
      "script_ref": "body-2"
    },
    {
      "slide": 4,
      "layout": "full-code",
      "title": "一行命令启动",
      "key_visual": "终端代码块：docker run -d -p 80:80 nginx",
      "script_ref": "body-3"
    },
    {
      "slide": 5,
      "layout": "comparison",
      "title": "⚠️ 数据持久化",
      "key_visual": "左：错误做法（红色）右：正确做法（绿色）",
      "script_ref": "body-4"
    }
  ]
}
```

---

## 文案格式说明

- `[停顿]`：提示讲述者换气或加强语气
- `**粗体**`：屏幕字幕中需要加粗/高亮的关键词
- `visual`：摄影/剪辑师的画面指令
- `on_screen_text`：屏幕上叠加的字幕/图形文字
- `audio`：音效或背景音乐建议
