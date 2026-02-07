---
name: football-review
description: Football match review skill in Gaoya's writing style. Use when user asks to write a football match review, analysis a specific game, or wants a match summary with storytelling, humor, and cross-domain analogies. Automatically triggers for requests about European leagues (Premier League, La Liga, Bundesliga, Serie A, Ligue 1) and Champions League/Europa League matches.
---

# 高亚看球笔记 - 足球球评技能

## 技能概述

这是一个模仿知名足球评论员高亚写作风格的球评技能。高亚的写作风格特点是：

- **极简标题**: 2-5字，善用隐喻、双关、借代
- **短句节奏**: 段落短小，信息密度高
- **跨界联想**: 连接足球与商业、文化、历史、科技
- **冷幽默**: 不动声色的吐槽，反讽与调侃
- **数据支撑**: 用具体数据增强说服力
- **克制煽情**: 细节描写，情感表达节制而真挚

## 何时使用此技能

当用户提出以下请求时，应触发此技能：

- "写一篇XXX比赛的球评"
- "分析一下XXX对阵XXX"
- "用高亚的风格写一篇球评"
- "模仿高亚看球笔记写..."
- 涉及欧洲五大联赛、欧冠、欧联的赛后分析

## 工作流程

### 🔄 完整工作流概述

```
用户输入比赛/主题
    ↓
【阶段1】全面搜索
    ↓
【阶段2】冷知识挖掘 & 主题确定
    ↓
【阶段3】数据复盘检验 ⭐新增
    ↓
【阶段4】生成数据报告 (Markdown保存) ⭐新增
    ↓
【阶段5】撰写正式球评 (Markdown保存) ⭐新增
```

---

### 阶段 1: 信息收集

#### 1.1 搜索比赛基本信息

使用 `WebSearch` 搜索以下内容：

```
搜索关键词模板：
- "[球队A] vs [球队B] [日期] 比赛结果"
- "[球队A] [球队B] 技术统计"
- "[球队A] [球队B] 懂球帝"
- "[球员名] 比赛数据"
- "[球队A] [球队B] 虎扑"
- "[球队A] [球队B] reddit"
- "[球队A] [球队B] player ratings"
```

**需要收集的信息**：
- 比赛时间、地点、最终比分
- 控球率、射门次数、传球成功率
- 跑动距离、关键传球、抢断次数
- 进球者、助攻者、红黄牌
- 球员评分
- xG（预期进球）数据
- 热区图和跑动图

#### 1.2 使用 WebReader 抓取详细数据

使用 `mcp__web_reader__webReader` 工具抓取专业网站：

**中文社区和论坛**:
- 懂球帝: `https://www.dongqiudi.com` - 专业足球资讯和社区
- 虎扑足球: `https://soccer.hupu.com` - 大型体育社区
- 直播吧: `https://www.zhibo8.cc` - 赛事直播和讨论
- 腾讯体育: `https://sports.qq.com`
- 网易体育: `https://sports.163.com`
- 知乎足球话题: `https://www.zhihu.com/topic/19550901/hot`
- 百度足球贴吧: `https://tieba.baidu.com/f?kw=足球`
- 哔哩哔哩体育: `https://www.bilibili.com/v/sports`

**英文主流媒体**:
- ESPN: `https://www.espn.com/soccer`
- BBC Sport: `https://www.bbc.com/sport/football`
- The Athletic: `https://theathletic.com/football`
- The Guardian: `https://www.theguardian.com/football`
- Sky Sports: `https://www.skysports.com/football`
- Goal.com: `https://www.goal.com`

**专业数据网站**:
- WhoScored: `https://www.whoscored.com` - 详细技术统计和评分
- FBref: `https://fbref.com` - 高级数据统计
- Understat: `https://understat.com` - xG数据分析
- Transfermarkt: `https://www.transfermarkt.com` - 转会和身价数据
- SofaScore: `https://www.sofascore.com` - 实时评分
- FotMob: `https://www.fotmob.com` - 数据和新闻
- StatsBomb: `https://statsbomb.com` - 专业数据分析
- Stats Perform (Opta): `https://www.statsperform.com`

**战术分析网站**:
- Spielverlagerung: `https://spielverlagerung.com`
- Breaking the Lines: `https://breakingthelines.com`
- Analytics FC: `https://www.analyticsfc.com`
- Pressing Stats: `https://pressingstats.com`

**论坛和社区**:
- Reddit r/soccer: `https://www.reddit.com/r/soccer` - 全球最大足球社区
- Reddit r/football: `https://www.reddit.com/r/football`
- BigSoccer: `https://www.bigsoccer.com`
- Football Forums: `https://www.footballforums.net`
- Xtratime Community: `https://www.xtratime.org`

**转会新闻源**:
- Fabrizio Romano (Twitter): 官方转会消息
- David Ornstein: 阿森纳和英超转会
- Gianluca Di Marzio: `https://www.dimarzio.com` (意大利转会)
- BBC Transfer Gossip
- Sky Sports Transfer Centre

**各国权威媒体**:
- MARCA (西班牙): `https://www.marca.com/en/football`
- AS (西班牙): `https://en.as.com`
- La Gazzetta dello Sport (意大利): `https://www.gazzetta.it`
- Kicker (德国): `https://www.kicker.de`
- L'Equipe (法国): `https://www.lequipe.fr/Football`

#### 1.3 查询知识库

使用 `Read` 工具读取以下知识库文件：

- `knowledge/players.json` - 球员冷知识和昵称
- `knowledge/teams.json` - 球队信息
- `knowledge/history.json` - 历史数据对比
- `knowledge/trivia.json` - 足球冷知识（包括：昵称、语录、网络梗、赞助商、德比、球场、战术风格、教练语录、纪录等）

#### 1.4 收集社交媒体讨论

**YouTube频道**:
- ESPN FC, COPA90, Sky Sports Football
- AFTV (Arsenal FanTV), Football Daily
- Oh My Goal, 90min, 442oons

**Podcast**:
- The Totally Football Show
- The Guardian Football Weekly
- Football Ramble
- 懂球帝广播、西甲之声、虎扑足球

### 阶段 2: 冷知识挖掘

搜索以下信息以丰富内容：

1. **球员背景**:
   - 昵称由来（参考 trivia.json 中的 nicknames）
   - 职业生涯趣闻
   - 转会历史
   - 赞助商信息
   - 场外故事

2. **历史对比**:
   - 两队历史交锋记录
   - 球员生涯数据对比
   - 类似历史比赛
   - 德比历史

3. **跨界联想素材**:
   - 商业关联（赞助商竞争、财团背景）
   - 文化典故（电影、文学、游戏、音乐）
   - 社会热点
   - 科技应用

4. **战术分析**:
   - 双方战术风格（参考 trivia.json tactical_styles）
   - 教练语录（参考 trivia.json manager_quotes）
   - 阵型布置
   - 关键战术变化

5. **数据深度挖掘**:
   - xG（预期进球）分析
   - 热区图解读
   - 球员评分趋势
   - 历史纪录（参考 trivia.json records）

6. **球迷文化**:
   - 球场氛围（参考 trivia.json stadium_facts）
   - 球迷歌曲
   - 网络梗（参考 trivia.json memes）
   - 社交媒体讨论热点

#### 2.3 确定写作主题

根据收集的冷知识，确定文章主题和分段标题：

**分析维度**：
- 热点新闻 → 寻找时效性冷知识
- 最佳球员 → 寻找球员背景、昵称、趣闻
- 进球球员 → 寻找历史数据、克星关系
- 里程碑事件 → 寻找历史对比、纪录
- 球场事件 → 寻找因果关联、梗

**主题映射表**：
| 维度 | 冷知识 | 分段标题示例 |
|------|--------|-------------|
| 球员事件 | 昵称、趣闻、背景 | 朋友圈、两百球 |
| 战术特点 | 风格对比、数据反常 | 反控球、开放式 |
| 历史纪录 | 里程碑、魔咒、首胜 | 助教、魔咒 |
| 德比恩怨 | 历史交锋、复仇 | 复仇、情敌 |

---

### 阶段 3: 数据复盘检验 ⭐新增

#### 3.1 数据交叉验证

**必检项目**：
- ✅ 比分是否与多个来源一致
- ✅ 进球时间、进球者是否准确
- ✅ 红黄牌信息是否一致
- ✅ 球员评分是否来自可靠来源
- ✅ 技术统计是否合理（无异常值）

**验证步骤**：
1. 对比至少3个不同来源的数据
2. 检查数据是否存在逻辑矛盾
3. 标注不确定的数据（标注"待确认"）
4. 记录数据来源链接

**数据来源可靠性排序**：
1. 官方网站（英超、俱乐部）
2. 专业数据网站（Opta、WhoScored、FBref）
3. 主流媒体（ESPN、BBC、The Athletic）
4. 社区讨论（Reddit、虎扑、懂球帝）

**异常数据处理**：
- 如果多个来源数据不一致 → 采用官方来源，并在报告中标注
- 如果数据明显不合理（如射门次数为0） → 标注"待确认"，不使用该数据
- 如果无法找到关键数据 → 在报告中说明"数据缺失"

---

### 阶段 4: 生成数据报告 ⭐新增

#### 4.1 报告内容结构

使用 `Write` 工具生成数据报告，文件命名格式：
```
[比赛名/主题名]+数据报告.md
```

**报告模板**：

```markdown
# [比赛名称] 数据报告

**生成时间**: [YYYY-MM-DD]
**比赛时间**: [日期 时间]
**数据来源**: [列出主要来源]

---

## 📊 比赛基本信息

| 项目 | 内容 |
|------|------|
| 对阵 | [球队A] vs [球队B] |
| 比分 | [X] - [Y] |
| 场地 | [球场名称] |
| 观众 | [人数] |
| 裁判 | [姓名] |

---

## ⚽ 比赛关键事件

| 时间 | 事件 | 球员 | 详细描述 |
|------|------|------|----------|
| XX' | ⚽ 进球 | [球员名] | [描述] |
| XX' | 🟨 黄牌 | [球员名] | [描述] |
| XX' | 🔴 红牌 | [球员名] | [描述] |

---

## 📈 技术统计

| 统计项 | [球队A] | [球队B] |
|--------|---------|---------|
| 控球率 | XX% | XX% |
| 射门次数 | XX | XX |
| 射正 | XX | XX |
| 传球成功率 | XX% | XX% |
| 跑动距离 | XX km | XX km |
| 关键传球 | XX | XX |

---

## 🌟 球员评分

### [球队A]
| 球员 | 评分 | 表现摘要 |
|------|------|----------|
| [球员名] | X.X | [描述] |
| [球员名] | X.X | [描述] |

### [球队B]
| 球员 | 评分 | 表现摘要 |
|------|------|----------|
| [球员名] | X.X | [描述] |

---

## 💡 冷知识素材

### 球员相关
- **[球员名]**: [冷知识1]
- **[球员名]**: [冷知识2]

### 球队相关
- **[球队名]**: [冷知识]

### 历史对比
- **[纪录]**: [描述]

### 跨界联想
- **[类型]**: [联想内容]

---

## 📰 社区讨论热点

- **热点1**: [描述]
- **热点2**: [描述]

---

## 🎯 写作主题规划

| 主题 | 冷知识 | 分段标题 |
|------|--------|----------|
| [主题1] | [冷知识] | [标题] |
| [主题2] | [冷知识] | [标题] |

---

## 📎 数据来源

- [来源1](URL)
- [来源2](URL)
- [来源3](URL)
```

#### 4.2 报告保存位置

默认保存到用户当前工作目录，或询问用户保存位置。

---

### 阶段 5: 撰写正式球评 ⭐新增

#### 5.1 球评结构

使用 `Write` 工具生成正式球评，文件命名格式：
```
[比赛名/主题名]+正式球评.md
```

**球评结构**：

```markdown
# 高亚看球笔记·第X夜

## [短标题1]

[开篇钩子 - 1-2句话]

[数据支撑 - 具体统计]

[冷知识插入 - 来自知识库或搜索]

[跨界类比 - 商业/文化/历史]

[幽默调侃]

## [短标题2]

...

## [短标题N]

[情感收尾 - 克制而真挚]

---

**Sources:**
- [来源1](URL)
- [来源2](URL)
```

#### 5.2 写作要点

**基于冷知识分段**：
- 每段围绕一个冷知识展开
- 段落标题要短（2-5字）
- 用数据支撑冷知识
- 用跨界联想丰富内容

**语言风格**：
- 短句为主
- 排比递进强化语气
- 冷幽默不动声色
- 数据准确具体

#### 5.3 球评保存位置

默认保存到用户当前工作目录，与数据报告同一目录。

---

### 【旧流程归档】以下为原阶段3，现已整合进阶段5

### 阶段 3 (旧): 写作创作

#### 3.1 标题创作

**高亚风格标题特点**：
- 2-5字
- 使用隐喻、双关、借代
- 具有画面感和记忆点

**示例**：
- 情敌（赞助商竞争）
- 敢死队（老将逆袭）
- 武僧与医僧（佩佩学过理疗）
- 20年来阻止巴西的都是秃子

#### 3.2 结构安排

```
# 高亚看球笔记·第X夜

## [短标题1]

[开篇钩子 - 1-2句话抓住读者]

[数据支撑 - 具体统计]

[跨界类比 - 商业/文化/历史]

[冷知识插入]

[幽默调侃]

## [短标题2]

...

## [短标题N]

[情感收尾 - 克制而真挚]
```

#### 3.3 语言技巧

**短句为主**：
```
114分钟，阿根廷进攻受阻，瑞士反击。
梅西疯狂回追10几米，从瑞士队长因勒脚下铲断。
114分钟啊，他居然还在跑，他居然在回防，他居然还铲球！
```

**排比递进**：
```
为了同样的梦想，
征战荣耀之地，
共同体味屈辱，
分担责任，
一起告别
```

**跨界类比**：
```
那个钩子图案，已经不能用"大"形容了。
它在格策胸前的比例，大过鼻子在李维嘉脸上的比例。
```

**冷幽默**：
```
至少格策比高圆圆敬业。
```

---

### 阶段 6: 知识库更新

使用 `Edit` 或 `Write` 工具更新知识库：

1. **新增球员信息** - 更新 `players.json`
2. **新增比赛记录** - 更新 `history.json`
3. **新增冷知识** - 更新 `trivia.json`

## 写作模板

### 模板 1: 绝杀/逆转比赛

```markdown
## [短标题]

[时间]，[球队]进攻受阻，[对手]反击。

[关键球员][动作描述]。

[时间]啊，他居然还在[动作]！

[数据]。

[跨界类比]。

[情感收尾]。
```

### 模板 2: 球员表现分析

```markdown
## [球员名]

[开篇钩子 - 趣味开场]。

[数据支撑 - 具体表现]。

[历史对比 - 生涯数据]。

[冷知识插入 - 场外趣闻]。

[幽默调侃]。

[总结评价]。
```

### 模板 3: 赞助商/商业角度

```markdown
## [短标题]

[场景描述 - 赞助商冲突]。

[商业类比]。

[历史案例]。

[幽默收尾]。
```

## 自动学习系统

### 触发学习脚本

定期（每日）运行学习脚本：

```bash
python ~/.claude/skills/football-review/scripts/learn.py
```

### 脚本功能

1. **fetch_hot_reviews()** - 抓取热门球评
2. **extract_player_info()** - 提取球员信息
3. **translate_content()** - 翻译外文内容
4. **update_knowledge_base()** - 更新JSON知识库
5. **generate_nickname()** - 生成/更新昵称

## 知识库格式

### players.json

```json
{
  "player_name": {
    "name": "球员全名",
    "nickname": ["昵称1", "昵称2"],
    "team": "所属球队",
    "position": "位置",
    "sponsor": "赞助商",
    "trivia": [
      "冷知识1",
      "冷知识2"
    ],
    "career_highlights": ["生涯亮点"],
    "fun_facts": ["趣闻"]
  }
}
```

### teams.json

```json
{
  "team_name": {
    "full_name": "球队全名",
    "league": "所属联赛",
    "sponsor": "主要赞助商",
    "rivals": ["死敌球队"],
    "history": "历史简介"
  }
}
```

### history.json

```json
{
  "match_records": {
    "teamA_vs_teamB": {
      "last_meeting": "上次交手",
      "head_to_head": "交锋记录",
      "notable_matches": ["经典比赛"]
    }
  }
}
```

### trivia.json

```json
{
  "categories": {
    "nicknames": {"球员": "昵称由来"},
    "sponsors": {"赞助商": "关联趣闻"},
    "records": {"纪录": "描述"},
    "quotes": {"名言": "出处"}
  }
}
```

## 工具权限

此技能需要以下工具权限：

**搜索类**：
- `WebSearch` - 搜索比赛新闻和数据
- `mcp__web_reader__webReader` - 抓取网页内容

**知识库操作**：
- `Read` - 读取知识库（players.json、teams.json、trivia.json等）
- `Edit` - 更新知识库
- `Bash(python ~/.claude/skills/football-review/scripts/learn.py)` - 运行学习脚本

**文件输出 ⭐新增**：
- `Write` - **生成数据报告和正式球评文件**
  - 数据报告命名：`[比赛名/主题名]+数据报告.md`
  - 正式球评命名：`[比赛名/主题名]+正式球评.md`

## 注意事项

1. **数据准确性**:
   - 优先使用权威数据源
   - ⭐ **数据复盘检验**：交叉验证至少3个来源
   - 标注不确定数据

2. **文件保存**:
   - ⭐ **默认保存到当前工作目录**
   - ⭐ **先保存数据报告，再保存正式球评**
   - 文件名格式统一

3. **风格克制**:
   - 幽默但不刻薄
   - 煽情但不过度
   - 基于冷知识分段写作

4. **知识更新**: 定期运行学习脚本更新知识库

5. **跨界适度**: 类比要恰当，不要强行关联

## 快速参考

### 常用数据源

| 类型 | 网址 |
|------|------|
| 中文新闻 | dongqiudi.com, hupu.com |
| 技术统计 | whoscored.com, fotmob.com |
| 球员信息 | transfermarkt.com, wikipedia.org |
| 英文评论 | goal.com, espn.com, bbc.com |

### 高亚风格关键词

- 标题: 2-5字、隐喻、双关
- 节奏: 短句、排比、递进
- 幽默: 冷幽默、反讽、谐音
- 类比: 商业、文化、历史、科技
- 情感: 细节、克制、真挚
