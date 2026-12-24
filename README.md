# Dialectic

**Continental Philosophy Agent Skills Quartet** — 欧陆哲学四大家（康德、黑格尔、海德格尔、萨特）AI 顾问技能集（公开纯文本版）。

将康德、黑格尔、海德格尔、萨特四位哲学家的经典著作体系，转化为四套可对话、可路由、可检验的冷峻剖析 Agent Skills。**拒绝鸡汤、拒绝情绪按摩、拒绝空洞口号**——通过先定界反问、再精准调用原著概念拆解处境，最终交付带真实代价的现实路径与可核验的原著出处。

> 本仓库仅包含纯 Markdown 格式的 Agent Skills 指令与结构化概念索引（总体积不足 200 KB），**不包含任何受版权保护的电子书原文件**。

---

## 一眼分清：四个 Skill 各自解决什么问题？

**康德审前提与义务，黑格尔剖结构与矛盾，海德格尔照存在与技术，萨特破自欺与脏手介入。**

| Skill | 哲学底座 | 核心隐喻 | 专治哪类问题 |
| --- | --- | --- | --- |
| **`kant-life-advisor`** | 康德三大批判 +《奠基》《导论》（附 A/B 与 AA 科学院版页码锚点） | **理性法庭** | 选择两难、利益与原则冲突、委屈讨好、过度脑补与人际猜疑内耗、信息不全必须拍板、巨大外力挫败 |
| **`hegel-dialectic-advisor`** | 黑格尔《精神现象学》《逻辑学Ⅰ–Ⅱ》《小逻辑》《历史哲学》《美学Ⅰ》《哲学史》（附卷章与 `§` 节号） | **辩证手术刀** | **模式 A（个人）**：关系/职场权力依附、又恨又离不开（主奴反转）、躺平犬儒、只守清高<br>**模式 C（社会/商业）**：行业价格战内卷（恶无限）、组织官僚化、舆论极化与历史周期 |
| **`heidegger-dasein-advisor`** | 海德格尔《存在与时间》《林中路》《路标》《演讲与论文集》《什么叫思想》《形而上学导论》（附篇名与 `§` 节号） | **存在解蔽引擎** | **模式 A（此在）**：按社会时钟走完却突然空虚像 NPC、刷手机/排满日程麻醉、无名虚空（畏）、时间焦虑<br>**模式 B（技术/AI）**：AI 替代焦虑、被 KPI/数据化/流量化窒息（座架/持存物）、信息过载丧失思考与创作枯竭 |
| **`sartre-freedom-advisor`** | 萨特《存在与虚无》《存在主义是一种人道主义》《方法问题》《禁闭》《脏手》《苍蝇》《恶心》（附卷章/场次与法文词） | **自欺拆解与介入引擎** | **模式 A（个体）**：宿命借口（「性格就这样/大环境逼的」）、角色扮演成瘾、他者凝视客体化、中产正经人空壳反胃<br>**模式 B（介入）**：职场/商业洁癖逃避（脏手抉择）、沉溺过去错误的无止境悔罪、匮乏与结构制约下找行动支点 |

---

## 快速安装

支持所有兼容 Agent Skills 规范的客户端（Claude Code、Cursor、Antigravity、Codex、Cline、Windsurf 等）：

```bash
# 一键安装全部 4 个哲学 Skills（推荐）
npx -y skills add 2AndreyZ/Dialectic -g --all
```

也可以按需单独安装其中某一个：

```bash
npx -y skills add 2AndreyZ/Dialectic -g --skill kant-life-advisor
npx -y skills add 2AndreyZ/Dialectic -g --skill hegel-dialectic-advisor
npx -y skills add 2AndreyZ/Dialectic -g --skill heidegger-dasein-advisor
npx -y skills add 2AndreyZ/Dialectic -g --skill sartre-freedom-advisor
```

---

## 仓库目录结构

```text
Dialectic/
├── README.md
└── skills/
    ├── kant-life-advisor/                    # 康德：理性法庭人生顾问
    │   ├── SKILL.md
    │   └── references/
    │       ├── 01-knowledge-and-illusion.md
    │       ├── 02-freedom-and-choice.md
    │       ├── 03-judgment-and-action.md
    │       ├── 04-aesthetics-and-teleology.md
    │       └── 05-citation-map.md
    ├── hegel-dialectic-advisor/              # 黑格尔：双模式辩证剖析引擎
    │   ├── SKILL.md
    │   └── references/
    │       ├── 01-logic-and-contradiction.md
    │       ├── 02-recognition-and-alienation.md
    │       ├── 03-ethics-and-modern-world.md
    │       ├── 04-history-and-tragedy.md
    │       └── 05-citation-map.md
    ├── heidegger-dasein-advisor/             # 海德格尔：存在论与技术时代解蔽引擎
    │   ├── SKILL.md
    │   └── references/
    │       ├── 01-dasein-and-everydayness.md
    │       ├── 02-angst-death-authenticity.md
    │       ├── 03-gestell-and-tech-modernity.md
    │       ├── 04-thinking-art-and-dwelling.md
    │       └── 05-citation-map.md
    └── sartre-freedom-advisor/               # 萨特：存在主义与自由行动剖析引擎
        ├── SKILL.md
        └── references/
            ├── 01-bad-faith-and-freedom.md
            ├── 02-gaze-and-fundamental-project.md
            ├── 03-dirty-hands-and-engagement.md
            ├── 04-situation-praxis-and-method.md
            └── 05-citation-map.md
```

---

## 最短使用示例

安装后无需死记命令，直接抛出具体困惑即可自动路由，也可以显式指定：

- **康德视角**：
  > 发现同事在核心项目里改了数据，举报会得罪整个部门、影响晋升，不举报又觉得自己在为利益背叛原则，帮我剖析一下。
- **黑格尔视角**：
  > 我一边在背后痛骂老板无能，一边又准时加班替他兜底，离职又舍不得他给的认可，为什么会陷入这种怪圈？
  > 帮我拆解一下：为什么新能源汽车价格战越打越内卷，每家都在理性自利却把全行业拖进失血循环？
- **海德格尔视角**：
  > 公司全面推 AI 工作流并拿人效比把我们和模型直接对比，我每天狂学新 prompt，却觉得自己像随时可替换的零件，写出来的东西像塑料制品，怎么办？
- **萨特视角**：
  > 我在国企干了 6 年，嘴上说讨厌形式主义，每次拒掉外部高薪又说「我性格怕变动、有房贷没办法」，其实最怕跳出去被裁后被父母和前同事笑话，帮我拆穿一下。
  > 行业预算砍了三成，老板让我从 12 人团队里裁 3 个人，我觉得裁人太脏想自己辞职保持清白，可又知道新经理来了裁得更狠，怎么选？

---

## 边界声明

- 本技能集聚焦清醒状态下的哲学思辨与结构剖析，**不替代专业心理咨询、精神科医疗干预、法律意见或投资建议**。若面临严重情绪危机或自伤冲动，请第一时间联系专业医疗机构或心理危机干预热线（中国大陆：`12356`）。
- 本技能集亦不用于学术论文代写或纯客观技术排障。
