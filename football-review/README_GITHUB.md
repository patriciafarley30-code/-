# Football Review Skill for Claude Code

模仿高亚看球笔记写作风格的足球球评技能，自动生成具有幽默、跨界联想、数据支撑的球评文章。

## ✨ 功能特性

- ✅ **智能信息收集** - 自动从懂球帝、虎扑、Reddit、ESPN等国内外40+网站抓取比赛数据
- ✅ **专业数据源** - 集成WhoScored、FBref、Understat、Opta、StatsBomb等顶级数据平台
- ✅ **战术分析** - 支持从Spielverlagerung等战术网站获取深度分析
- ✅ **冷知识挖掘** - 自动提取球员昵称、趣闻、历史数据、德比故事
- ✅ **高亚风格写作** - 短句、跨界类比、冷幽默、克制煽情
- ✅ **自动学习系统** - 每日自动抓取热门球评，更新知识库
- ✅ **跨语言支持** - 支持中英文球评网站和社区
- ✅ **社区互动** - 整合Reddit、虎扑、懂球帝等社区讨论
- ✅ **转会追踪** - 覆盖Fabrizio Romano、Di Marzio等权威转会记者

## 📦 安装方法

### Claude Code 用户

1. 克隆或下载此仓库
2. 将 `football-review` 文件夹复制到您的 Claude skills 目录：

**Windows:**
```
%USERPROFILE%\.claude\skills\football-review\
```

**macOS/Linux:**
```
~/.claude/skills/football-review/
```

3. 重启 Claude Code

### 验证安装

在 Claude Code 中输入：
```
写一篇关于昨晚皇马vs巴萨比赛的球评
```

如果技能正确安装，将会自动触发并生成球评。

## 🚀 使用方法

### 方式1: 直接触发

直接向 Claude 提出球评请求：

```
"写一篇皇马vs巴萨的比赛球评"
"分析一下曼联昨晚的比赛"
"用高亚的风格写一篇曼城vs利物浦的球评"
```

### 方式2: 自动追踪

技能会自动追踪欧洲五大联赛和欧冠/欧联的比赛，每日自动生成球评。

## 📂 项目结构

```
football-review/
├── SKILL.md                    # 技能定义文件
├── README.md                   # 本文件
├── LICENSE                     # MIT许可证
├── references/                 # 参考文档
│   ├── gaoya-style-guide.md   # 高亚写作风格指南
│   └── football-terms.md       # 足球术语词典
├── scripts/                    # 自动学习脚本
│   ├── learn.py                # 学习脚本
│   └── config.json             # 配置文件
└── knowledge/                  # 知识库
    ├── players.json            # 球员冷知识
    ├── teams.json              # 球队信息
    ├── history.json            # 历史数据
    └── trivia.json             # 足球冷知识
```

## 📊 数据源

### 中文社区和媒体
- 懂球帝、虎扑足球、直播吧、腾讯体育、网易体育
- 知乎足球话题、百度足球贴吧、哔哩哔哩体育

### 英文主流媒体
- ESPN、BBC Sport、The Athletic、The Guardian、Sky Sports

### 专业数据网站
- WhoScored、FBref、Understat、Transfermarkt、SofaScore
- StatsBomb、Stats Perform/Opta、Analytics FC

### 战术分析网站
- Spielverlagerung、Breaking the Lines、Pressing Stats

### 论坛和社区
- Reddit r/soccer、BigSoccer、Football Forums、Xtratime

### 转会新闻源
- Fabrizio Romano、David Ornstein、Gianluca Di Marzio

## 🎯 高亚写作风格

- **极简标题**: 2-5字，善用隐喻、双关、借代
- **短句节奏**: 段落短小，信息密度高
- **跨界联想**: 连接足球与商业、文化、历史、科技
- **冷幽默**: 不动声色的吐槽，反讽与调侃
- **数据支撑**: 用具体数据增强说服力
- **克制煽情**: 细节描写，情感表达节制而真挚

## 🤝 贡献

欢迎补充知识库内容：

1. 编辑 `knowledge/` 下的 JSON 文件
2. 添加新的球员冷知识
3. 添加新的球队信息
4. 添加新的足球梗

## 📝 更新日志

### v2.0.0 (2025-02-08)

**重大更新 - 专业级扩充**

数据源扩充：
- 新增30+国内外专业网站和社区
- 集成WhoScored、FBref、Understat、Opta、StatsBomb等顶级数据平台
- 新增Reddit r/soccer、虎扑、懂球帝等热门社区
- 新增战术分析网站（Spielverlagerung、Analytics FC等）
- 新增转会记者追踪（Fabrizio Romano、Di Marzio等）
- 新增各国权威媒体（MARCA、AS、Kicker等）

知识库扩充：
- 球员昵称从10个扩充到30+个
- 新增30+网络梗和经典时刻
- 新增7大战术风格详解
- 新增6大教练语录库
- 新增8大球场信息
- 新增7大德比介绍
- 新增8项历史纪录
- 新增跨界联想分类（娱乐、科技、美食、音乐、历史、文学、科学）
- 赞助商信息扩充（新增Kappa、Umbro、New Balance等品牌）

功能增强：
- 支持xG（预期进球）数据收集
- 支持战术深度分析
- 支持社交媒体讨论热点追踪
- 支持YouTube频道和Podcast内容参考

### v1.0.0 (2024-02-08)

- 初始版本发布
- 预置60+球员信息
- 预置15+球队信息
- 包含高亚风格指南
- 包含足球术语词典
- 自动学习脚本框架

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- 感谢高亚老师的写作风格启发
- 感谢所有数据源网站提供的API和服务
- 感谢Claude Code团队提供的技能框架

## 📮 联系方式

- Issues: 请在GitHub Issues中提出
- Discussions: 欢迎在GitHub Discussions中交流

---

**注意**: 本技能主要用于娱乐和学习，球评内容仅供参考。
