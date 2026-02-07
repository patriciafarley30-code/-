# 足球球评技能 (Football Review)

模仿高亚看球笔记写作风格的足球球评技能，自动生成具有幽默、跨界联想、数据支撑的球评文章。

---

## 功能特性

- ✅ **智能信息收集** - 自动从懂球帝、虎扑、Reddit、ESPN等国内外40+网站抓取比赛数据
- ✅ **专业数据源** - 集成WhoScored、FBref、Understat、Opta、StatsBomb等顶级数据平台
- ✅ **战术分析** - 支持从Spielverlagerung等战术网站获取深度分析
- ✅ **冷知识挖掘** - 自动提取球员昵称、趣闻、历史数据、德比故事
- ✅ **高亚风格写作** - 短句、跨界类比、冷幽默、克制煽情
- ✅ **自动学习系统** - 每日自动抓取热门球评，更新知识库
- ✅ **跨语言支持** - 支持中英文球评网站和社区
- ✅ **社区互动** - 整合Reddit、虎扑、懂球帝等社区讨论
- ✅ **转会追踪** - 覆盖Fabrizio Romano、Di Marzio等权威转会记者

---

## 使用方法

### 方式1: 用户主动触发

直接向 Claude 提出球评请求：

```
"写一篇皇马vs巴萨的比赛球评"
"分析一下曼联昨晚的比赛"
"用高亚的风格写一篇曼城vs利物浦的球评"
```

### 方式2: 自动追踪

技能会自动追踪欧洲五大联赛和欧冠/欧联的比赛，每日自动生成球评。

---

## 技能结构

```
~/.claude/skills/football-review/
├── SKILL.md                    # 技能定义文件
├── README.md                   # 本文件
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

---

## 知识库说明

### players.json

存储球员信息，包括：

- 昵称（如：丁丁、水爷、布欧）
- 赞助商
- 冷知识
- 职业生涯亮点
- 趣闻

### teams.json

存储球队信息，包括：

- 球队全名
- 所属联赛
- 赞助商
- 宿敌
- 主场
- 风格特点

### history.json

存储历史数据，包括：

- 球队交锋记录
- 个人纪录
- 趣味数据

### trivia.json

存储冷知识，包括：

- 昵称由来
- 有趣语录
- 网络梗
- 赞助商趣闻
- 跨界联想

---

## 自动学习系统

### 手动运行学习脚本

```bash
cd ~/.claude/skills/football-review/scripts
python learn.py
```

### 设置定时任务（每日自动运行）

#### Windows 任务计划程序

1. 打开"任务计划程序"
2. 创建基本任务
3. 设置每日凌晨2点运行
4. 操作：启动程序 `python.exe`
5. 参数：`~/.claude/skills/football-review/scripts/learn.py`

#### Linux/macron Cron

```bash
# 编辑 crontab
crontab -e

# 添加每日任务
0 2 * * * cd ~/.claude/skills/football-review/scripts && python learn.py >> learn.log 2>&1
```

---

## 高亚写作风格要点

### 标题风格

- 2-5字，简洁有力
- 使用隐喻、双关、借代
- 示例：情敌、敢死队、清扬联盟

### 语言特点

- **短句为主**: 一句话一个意思
- **排比递进**: 三个"居然"层层递进
- **跨界类比**: 连接商业、文化、历史
- **冷幽默**: 不动声色的调侃

### 情感表达

- **克制煽情**: 用细节代替形容词
- **数据支撑**: 用具体数字增强说服力

### 知识运用

- **跨界联想**: 足球之外的领域知识
- **冷知识插入**: 球员趣闻、赞助商梗

---

## 示例输出

### 标题
```
# 高亚看球笔记·第19夜

## 情敌
```

### 正文片段
```
114分钟，阿根廷进攻受阻，瑞士反击。

梅西疯狂回追10几米，从瑞士队长因勒脚下铲断。

114分钟啊，他居然还在跑，他居然在回防，他居然还铲球！

10702米跑动。7次抢断6次成功，13次传威胁球10次成功。

终于，会跑的梅西回来了。
```

---

## 数据源

### 中文社区和媒体
- **懂球帝** (dongqiudi.com) - 专业足球资讯和社区
- **虎扑足球** (hupu.com) - 大型体育社区
- **直播吧** (zhibo8.cc) - 赛事直播和讨论
- **腾讯体育** (sports.qq.com)
- **网易体育** (sports.163.com)
- **知乎足球话题** (zhihu.com)
- **百度足球贴吧** (tieba.baidu.com)
- **哔哩哔哩体育** (bilibili.com)

### 英文主流媒体
- **ESPN** (espn.com)
- **BBC Sport** (bbc.com)
- **The Athletic** (theathletic.com)
- **The Guardian** (theguardian.com)
- **Sky Sports** (skysports.com)
- **Goal.com** (goal.com)
- **FourFourTwo** (fourfourtwo.com)
- **Telegraph Football** (telegraph.co.uk)

### 专业数据网站
- **WhoScored** (whoscored.com) - 详细技术统计和评分
- **FBref** (fbref.com) - 高级数据统计
- **Understat** (understat.com) - xG数据分析
- **Transfermarkt** (transfermarkt.com) - 转会和身价数据
- **SofaScore** (sofascore.com) - 实时评分
- **FotMob** (fotmob.com) - 数据和新闻
- **StatsBomb** (statsbomb.com) - 专业数据分析
- **Stats Perform/Opta** (statsperform.com) - 官方数据提供商
- **Analytics FC** (analyticsfc.com)
- **SkillCorner** (skillcorner.com)

### 战术分析网站
- **Spielverlagerung** (spielverlagerung.com)
- **Breaking the Lines** (breakingthelines.com)
- **Pressing Stats** (pressingstats.com)
- **Pass Mobility** (passmobility.com)

### 论坛和社区
- **Reddit r/soccer** - 全球最大足球社区 (120万+成员)
- **Reddit r/football**
- **BigSoccer** (bigsoccer.com)
- **Football Forums** (footballforums.net)
- **Xtratime Community** (xtratime.org)

### 转会新闻源
- **Fabrizio Romano** (Twitter) - 官方转会消息
- **David Ornstein** - 阿森纳和英超转会
- **Gianluca Di Marzio** (dimarzio.com) - 意大利转会
- **BBC Transfer Gossip**
- **Sky Sports Transfer Centre**

### 各国权威媒体
- **MARCA** (marca.com) - 西班牙
- **AS** (as.com) - 西班牙
- **La Gazzetta dello Sport** (gazzetta.it) - 意大利
- **Kicker** (kicker.de) - 德国
- **L'Equipe** (lequipe.fr) - 法国

### Podcast和视频
- **The Totally Football Show**
- **The Guardian Football Weekly**
- **Football Ramble**
- **懂球帝广播、西甲之声、虎扑足球**

---

## 配置说明

编辑 `scripts/config.json` 可自定义：

- 数据源网站
- 关注的联赛
- 学习时间
- 翻译设置

---

## 故障排除

### 技能无法触发

检查 SKILL.md 文件是否在正确位置：
```
~/.claude/skills/football-review/SKILL.md
```

### 知识库文件损坏

删除对应 JSON 文件，脚本会自动创建默认版本。

### 学习脚本无法运行

检查 Python 是否安装：
```bash
python --version
```

---

## 更新日志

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

---

## 贡献

欢迎补充知识库内容：

1. 编辑 `knowledge/` 下的 JSON 文件
2. 添加新的球员冷知识
3. 添加新的球队信息
4. 添加新的足球梗

---

## 许可

MIT License

---

**注意**: 本技能主要用于娱乐和学习，球评内容仅供参考。
