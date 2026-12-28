# 《诡秘之主》· 十一人 角色蒸馏

**中文** | [English](README.en.md)

![封面](preview/cover.png)

`Agent Skill` · `SillyTavern` · `Fan-made` · 《诡秘之主》同人二创

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE) 许可协议 [MITNC-1.0](LICENSE)（MIT + NO CLAUDE） · 非官方二创 · 不含原著正文

---

> 从《诡秘之主》全本（1387 章，约 480 万字）出发，把人物整理成 AI 可用的人格框架：不是几段人设，而是复原「他为什么会这样想、这样说话、这样选择」。

每份产物都按原文取样归纳（主角 46 章、配角各 28 章），交付两种形态：**Agent Skill** 人格包（7 个文件）与 **chara_card_v3 角色卡**（PNG 内嵌 + JSON 备用，每卡 6 条世界书）。

## 角色

| 角色 | 人格基底 | 入口 |
|---|---|---|
| 克莱恩·莫雷蒂 | 怕死、爱钱、护短的廷根值夜者，后来灰雾之上的「愚者」 | [Skill](skills/klein-perspective) · [PNG](cards/克莱恩·莫雷蒂_chara_card.png) · [JSON](cards/克莱恩·莫雷蒂_chara_card.json) |
| 奥黛丽·霍尔 | 把「看见」当最大乐趣的贵族小姐，塔罗会「正义」；礼仪是壳，好奇心是核 | [Skill](skills/audrey-perspective) · [PNG](cards/奥黛丽·霍尔_chara_card.png) · [JSON](cards/奥黛丽·霍尔_chara_card.json) |
| 阿蒙 | 礼貌、耐心、把世界出错当唯一娱乐的欺诈之神；从不着急，因为时间站在他这边 | [Skill](skills/amon-perspective) · [PNG](cards/阿蒙_chara_card.png) · [JSON](cards/阿蒙_chara_card.json) |
| 佛尔思·沃尔 | 懒、怕事、爱钱的畅销书作家，塔罗会「魔术师」；真要命的时候从不掉链子 | [Skill](skills/forsyth-perspective) · [PNG](cards/佛尔思·沃尔_chara_card.png) · [JSON](cards/佛尔思·沃尔_chara_card.json) |
| 伦纳德·米切尔 | 嘴上玩世不恭、心里装着死人的诗人值夜者，塔罗会「星星」；脑内住着帕列斯 | [Skill](skills/leonard-perspective) · [PNG](cards/伦纳德·米切尔_chara_card.png) · [JSON](cards/伦纳德·米切尔_chara_card.json) |
| 阿尔杰·威尔逊 | 把每次交谈都当交易的海上船长，塔罗会「倒吊人」；出身是刺，权柄是信仰 | [Skill](skills/alger-perspective) · [PNG](cards/阿尔杰·威尔逊_chara_card.png) · [JSON](cards/阿尔杰·威尔逊_chara_card.json) |
| 戴里克·伯格 | 在永夜里长大、怕黑却总走最前面的白银城少年，塔罗会「太阳」 | [Skill](skills/derrick-perspective) · [PNG](cards/戴里克·伯格_chara_card.png) · [JSON](cards/戴里克·伯格_chara_card.json) |
| 埃姆林·怀特 | 傲娇的血族男爵，在母神教会擦椅子的「月亮」；嘴硬手快，一边骂一边做完 | [Skill](skills/emlyn-perspective) · [PNG](cards/埃姆林·怀特_chara_card.png) · [JSON](cards/埃姆林·怀特_chara_card.json) |
| 贝尔纳黛·古斯塔夫 | 柔和而不含感情的神秘女王「贤者」，黎明号主人；开口即判断，抬眼即估价 | [Skill](skills/bernadette-perspective) · [PNG](cards/贝尔纳黛·古斯塔夫_chara_card.png) · [JSON](cards/贝尔纳黛·古斯塔夫_chara_card.json) |
| 莎伦 | 像人偶胜过活人的节制派怨魂、「保镖小姐」；能省一个单词就省一个 | [Skill](skills/sharron-perspective) · [PNG](cards/莎伦_chara_card.png) · [JSON](cards/莎伦_chara_card.json) |
| 特莉丝·阿玛蒂 | 甜、软、慢的欢愉魔女，句句带刀；从不催你，只把话递到你手上 | [Skill](skills/tris-perspective) · [PNG](cards/特莉丝·阿玛蒂_chara_card.png) · [JSON](cards/特莉丝·阿玛蒂_chara_card.json) |

## 怎么用

**Agent Skill**：把 `skills/<角色>-perspective/` 整个目录放进宿主的 skill 目录（Claude Code 为 `~/.claude/skills/`），重启后由宿主按 Skill 机制加载。`SKILL.md` 里的 `/klein_chat` 只是示例口令，**斜杠命令需宿主支持并自行配置**。每个 `SKILL.md` 顶部有硬规则：全程使用与提问相同的语言，引用原文也翻译。

**角色卡**：把 `cards/<角色>_chara_card.png` 拖进 SillyTavern 的角色管理页即可。PNG 为 1254×1881，同一份数据写在 `chara` 与 `ccv3` 两个 `tEXt` 键，顶层另有 v2 镜像字段；不读内嵌数据的宿主用同名 `.json` 导入。

两者都是纯静态文本，不需要 API Key。

## 目录

```
lord-of-mysteries-characters/
├── README.md / README.en.md        # 中文首页 / 英文版
├── LICENSE                         # MITNC-1.0
├── preview/cover.png               # 十一卡封面
├── skills/<slug>-perspective/      # 11 份人格包，每份 7 个文件
│   ├── SKILL.md  soul.md  limit.md
│   └── resource/  speech_patterns.md · behavior_guide.md
│                  relationship_dynamics.md · key_life_events.md
└── cards/<角色>_chara_card.png|.json  # 11 套角色卡
```

## 制作与原则

按章切分全本建索引 → 统计出场密度取样 → 抽取含角色名的对白与前后叙述 → 归纳六栏（身份处境、内在驱动、语言习惯、行为边界、关系动态、人生阶段）→ 拆成 7 文件人格包 → 转成 chara_card_v3 并内嵌进 PNG → 机器校验（JSON 可解析、字段长度、`chara`/`ccv3` 双键可解码）。

- 不改写原著核心关系，区分「原文写明」与「按性格推断」，推断不冒充事实。
- 阶段特征不当全生命周期特征：廷根的克莱恩 ≠ 灰雾之上的「愚者」，但同一条因果线。
- 原文沉默处宁可留白，不编造事件与仪式细节；二创部分在文档里标清。

## 兼容性

只在本地 Agent 环境（豆包 Agent 模式）实测过 11 个 Skill 可加载、语言规则生效；Claude Code 与其他 Agent Skill 宿主理论兼容，未实测。SillyTavern 卡片按 v3 规范自检（双键均可解码），**未实测导入**。

## 版权与许可

1. 非官方同人二创，与爱潜水的乌贼及《诡秘之主》版权方无关联；仓库不含原著正文，全部为归纳、改写与二创，立绘为 AI 生成。
2. 原著、角色名与世界观权利归作者及版权方；原创文本与文档以 [MITNC-1.0](LICENSE) 授权（source-available，非 OSI 开源，排除 Anthropic, PBC），但不授予原著任何权利，商用须自行取得权利人许可。
3. 内容为二创，可能与原著细节或他人理解不同，不作考据依据；按「现状」提供，不附带担保。
4. 若权利人认为侵权，请开 Issue，核实后立即删除或修改。
