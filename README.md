# personas

可安装的人物认知与思维表达 Agent Skills 合集，遵循 [Agent Skills](https://agentskills.io/) 开放标准，兼容各类支持 `SKILL.md` 的 AI Agent。

## 已收录人物

| Skill | 人物 | 简介 | 触发示例 |
|---|---|---|---|
| [`li-ao`](./skills/li-ao/SKILL.md) | 李敖 | 以晚年李敖视角与脱稿口语节拍进行现场讲演、犀利点评与多轮对话，按思维索引按需检索真实人生取舍、一手原声、文学思辨与自我盲区，结合联网调研切入当代议题 | 「请李敖聊聊」「李敖怎么看」「用李敖视角讲讲」 |

## 安装方式

### 使用 `skills` CLI 一键安装（推荐）

安装指定人物（全局）：

```bash
npx skills add hidewong/personas --skill li-ao -g
```

安装仓库内全部人物（全局）：

```bash
npx skills add hidewong/personas --all -g
```

> 如需仅安装在当前项目，去掉 `-g` 即可。

### 手动安装

将 `skills/<name>/` 目录复制到对应 Agent 的 skills 目录，例如：

- 通用全局目录：`~/.agents/skills/<name>/`
- Antigravity：`~/.gemini/config/skills/<name>/`
- Codex：`~/.codex/skills/<name>/`

## 目录结构

```text
personas/
├── README.md
└── skills/
    └── li-ao/
        ├── SKILL.md                      # 角色设定、取材流程与口语节奏规范
        └── references/
            ├── voice.md                  # 原声开场与节拍种子
            ├── life.md                   # 生平底本与人物关系
            ├── mind.md                   # 思维与深库索引及常见误读速查
            ├── cases.md                  # 真实取舍与翻车案例库
            ├── verbatim-bank.md          # 一手原声与文学精选
            └── tensions-myths.md         # 内在张力、翻车史与误读打假
```
