# 嘉立创 EDA 原理图可读性技能

`easyeda-schematic-style` 帮你用 Codex、Claude Code 或智谱 ZCode 评审、整理和绘制嘉立创 EDA 专业版原理图。它让同一功能块里的器件就近连线，让读者顺着导线看清供电、信号和反馈的走向。你可以用一张截图开始，也可以在已连接的 EDA 工程中整理指定页面。

![同一个降压电源的两种画法。左图用连续导线把反馈分压中点接回 U1，右图将同一网络拆成三个 FB 标签。](references/power-stage-comparison.png)

试着从输出 `VOUT` 找到芯片的 `FB` 脚。左图沿 R1 和分压中点就能走到 U1。右图的电气连接相同，读者却要在 U1、R1 和 R2 之间查找三个同名标签。[查看两幅图的引脚对照表](references/power-stage.md)

对于芯片和连接器两侧成排的信号端口，从引脚沿导线向外看，先遇到端口尖端，最后读到网名。器件右侧的网名排在端口右边，器件左侧的网名排在左边。[查看两侧端口的正反图例](references/interface-port-style.png)

横杠形电源符号的网名与横杠居中对齐，中间留约 0.6 个大写字高。换字号后，按可见字形复核这段留白。[查看电源标签间距对照](references/power-name-gap.png)

## 安装到你的 Agent

三个 Agent 共用仓库根目录的 `SKILL.md`。安装时将技能文件夹命名为 `easyeda-schematic-style`，并保留其中的 `references/` 目录。其他能加载 Agent Skills 的工具也可按各自的目录约定使用这份文件。[查看技能正文](SKILL.md)

下表中的 `~` 表示用户主目录，项目技能目录从你的项目根目录算起。

| Agent | 个人技能目录（所有项目可用） | 项目技能目录 | 在对话框中调用 |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `~/.agents/skills/` | `.agents/skills/` | `$easyeda-schematic-style` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` | `/easyeda-schematic-style` |
| [智谱 ZCode](https://zcode.z.ai/cn/docs/skill) | `~/.zcode/skills/` | `.zcode/skills/` | `$easyeda-schematic-style` |

**用 Git 安装到个人目录。** 在 PowerShell、Bash 或 zsh 中，运行与你使用的 Agent 对应的命令。

```sh
# Codex
git clone https://github.com/CaryLover/schematic-style.git "$HOME/.agents/skills/easyeda-schematic-style"

# Claude Code
git clone https://github.com/CaryLover/schematic-style.git "$HOME/.claude/skills/easyeda-schematic-style"

# ZCode
git clone https://github.com/CaryLover/schematic-style.git "$HOME/.zcode/skills/easyeda-schematic-style"
```

以后更新时，进入克隆的技能文件夹，运行 `git pull --ff-only`。

**用 ZIP 安装。** 解压后，将直接包含 `SKILL.md` 的文件夹改名为 `easyeda-schematic-style`，放入表中的个人或项目技能目录。例如，在单个 Claude Code 项目里，安装后应能打开 `.claude/skills/easyeda-schematic-style/SKILL.md`。[下载仓库 ZIP](https://github.com/CaryLover/schematic-style/archive/refs/heads/main.zip)

安装后打开新会话。Codex CLI 可输入 `/skills` 查看技能列表，Claude Code 可输入 `/easyeda` 查找命令补全，ZCode 可在「设置 → 技能」刷新并启用。同一项目同时使用 Codex 和 ZCode 时，两者可以共用 `.agents/skills/` 下的一份技能。[ZCode 技能目录说明](https://zcode.z.ai/cn/docs/skill)

## 先用一张图试用

在支持读图的会话中附上你的原理图截图，或使用上面的电源图例。在对话框里输入表中的技能调用名，再接上这段请求。

> 只读评审这张图。从 VOUT 开始，指出反馈分压中点接到 U1 的哪个脚。哪些地方需要靠同名标签才能追下去？请用位号说明怎么重画。

对仓库图例，评审应能指出左图 R1、R2 的中点直接连到 U1 的 FB 脚，并在右图找出同一节点的三处标签。对自己的截图，若接点模糊或对端在另一页，技能会标出需要回到工程核对的位置。

## 在嘉立创 EDA 专业版中整理或新画

截图评审只需本技能。要让 Agent 实际读取、修改和保存工程，还需按配套项目的说明安装 `easyeda-agent` 技能、`easyeda` CLI 和 EDA 连接器。打开目标工程与原理图页，运行 `easyeda health`，确认连接器能识别目标后，再在对话框中调用本技能。[easyeda-agent 安装与连接说明](https://github.com/zhoushoujianwork/easyeda-agent)

| 想做的事 | 可以这样提问 |
| --- | --- |
| 整理已有页面 | 只整理「电源」页。将反馈分压电阻移到芯片旁，保留器件数值和电气连接。保存并重载后，列出 FB 网改前和改后连接的实际引脚。 |
| 绘制新页面 | 根据我提供的器件清单和连接表，新建「传感器接口」页。把每路输入滤波画在对应接口旁，并在跨页端口标出对端模块。 |

本项目采用 [MIT 许可证](LICENSE)。
