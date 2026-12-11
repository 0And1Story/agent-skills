# agent-skills

存放自己编写的日常 skills。仓库根目录下，每个文件夹对应一个 skill：

```text
agent-skills/
├── install.sh
├── install.ps1
├── README.md
├── my-skill/
│   └── SKILL.md
└── another-skill/
    ├── SKILL.md
    └── scripts/
```

## Skills

- [paper-sharing](paper-sharing/SKILL.md)：输入单篇论文，默认按 A–G 框架生成纯文本中文分享文案，支持详细解释模式，以及不设节标题、用通常 2–4 段讲重点创新的精简模式。
- [research-weekly-report](research-weekly-report/SKILL.md)：按上周计划、本周完成情况、下周计划整理中文科研周报，附可独立使用的 one-shot 提示词。
- [project-bootstrap](project-bootstrap/SKILL.md)：显式调用的项目初始化与任务线迁移。默认建立单任务线规则与本地 Git；支持英文、中文规则模板，只有明确要求时才分离任务线。项目日常工作不隐式启用，也不需要反复调用。

## 安装

脚本默认将每个 skill 文件夹链接到安装目录，修改仓库中的内容会直接生效。加上 `--copy` 则直接复制为真实目录，不提供后续更新或同步功能。新增 skill 后再运行一次即可。

| 参数 | 安装目录 |
| --- | --- |
| `codex`（默认） | `~/.codex/skills` |
| `claude` | `~/.claude/skills` |
| `antigravity` | `~/.gemini/config/skills` |
| `all` | `~/.agents/skills`（共享目录） |

`all` 表示安装到 `.agents` 共享目录。自定义安装目录时直接使用 `--path` / `-p`，无需指定 agent；若同时指定，以自定义路径为准。

### Linux

```bash
# 默认安装到 Codex
bash install.sh
bash install.sh codex

# 安装到 Claude Code
bash install.sh claude

# 安装到 Antigravity
bash install.sh antigravity

# 使用复制模式，绕过 Antigravity 的链接发现问题
bash install.sh antigravity --copy

# 安装到 .agents 共享目录
bash install.sh all

# 自定义安装目录；-p 与 --path 等效
bash install.sh -p "/custom/skills"

# 查看帮助
bash install.sh --help
```

### Windows

```powershell
# 默认安装到 Codex
.\install.ps1
.\install.ps1 codex

# 安装到 Claude Code
.\install.ps1 claude

# 安装到 Antigravity
.\install.ps1 antigravity

# PowerShell 支持 --copy 和 -Copy
.\install.ps1 antigravity --copy

# 安装到 .agents 共享目录
.\install.ps1 all

# PowerShell 支持 -Path、--path 和 -p
.\install.ps1 -p 'D:\My Agent\skills'

# 查看帮助
.\install.ps1 -Help
```
