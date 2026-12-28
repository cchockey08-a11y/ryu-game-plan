# 一页游戏设计 · ryu-game-plan

有个游戏点子，却不知道第一句该怎么跟 AI 说？这个 Codex Skill 每次问你一个问题，最后把答案整理成一页设计稿，再写出一段可以直接交给开发 AI 的需求。

## Windows 安装

**[下载 Windows 安装程序（.exe）](https://github.com/cchockey08-a11y/ryu-game-plan/releases/download/v1.0.0/ryu-game-plan-Setup.exe)** · [查看 v1.0.0 源码和校验值](https://github.com/cchockey08-a11y/ryu-game-plan/releases/tag/v1.0.0)

1. 双击下载的 `ryu-game-plan-Setup.exe`，点击「安装」。默认对当前用户的所有 Codex 项目生效。只想装到一个项目时，点击「选择文件夹」，选中游戏项目的根目录。
2. 显示「安装完成」后，点击「复制试用提示词」，在 Codex 新对话里粘贴并发送。

下载后无需解压。安装时无需联网或管理员权限。此版本未做代码签名。如果不想运行 EXE，可以使用下方的手动安装方式。

<details>
<summary>用 ChatGPT？直接上传技能 ZIP</summary>

[下载纯技能包](https://github.com/cchockey08-a11y/ryu-game-plan/releases/download/v1.0.0/ryu-game-plan.zip)，不用解压。打开 [ChatGPT 技能页](https://chatgpt.com/skills)，点击「添加技能」→「从电脑上传」，选择刚下载的 ZIP。安装完成后，输入 `@`，搜索 `ryu-game-plan` 并选中它。

</details>

<details>
<summary>其他系统或手动安装到 Codex</summary>

**用 Codex 安装**　打开游戏项目，把下面一行发到对话框。需要能够访问 GitHub 并写入项目目录。

```text
$skill-installer --repo cchockey08-a11y/ryu-game-plan --path . --name ryu-game-plan --dest .agents/skills
```

**手动安装**　[下载纯技能包](https://github.com/cchockey08-a11y/ryu-game-plan/releases/download/v1.0.0/ryu-game-plan.zip) 并解压。把里面的 `ryu-game-plan` 文件夹放进项目根目录下的 `.agents/skills/`，确保能找到 `.agents/skills/ryu-game-plan/SKILL.md`。

**用终端安装**　如果已安装 Node.js 22.20 或更高版本，也可以在项目根目录运行以下命令。

```bash
npx skills add cchockey08-a11y/ryu-game-plan -a codex
```

</details>

<details>
<summary>安装位置、重复安装与卸载</summary>

- 选择「当前用户的所有项目」时，技能装在 `%USERPROFILE%\.agents\skills\ryu-game-plan`。
- 选择「仅指定项目」时，技能装在该项目根目录下的 `.agents\skills\ryu-game-plan`。
- 同一个项目只需选一种安装方式。安装器遇到相同版本会提示已安装，遇到不同内容会停止并保留原文件。
- 如果 Codex 暂时找不到技能，请重新打开 Codex。要卸载或更换版本，先把对应的 `ryu-game-plan` 文件夹移到技能目录外备份。保留其他技能文件夹。

</details>

## 试试这一句

```text
$ryu-game-plan 我想做一款下班后能玩五分钟的钓鱼游戏。希望玩家钓到大鱼时特别有成就感。先问我一个问题。
```

它可能会问「你希望玩家在哪一刻最有成就感？是攒够钱换上新竿，还是跟大鱼拉扯了好一阵，终于把它钓上来？」

这两个答案会改变第一版的做法。想验证攒钱换竿的乐趣，就保留卖鱼和升级。想验证收线的手感，就让玩家拿着合适的鱼竿，直接和大鱼较劲。

## 聊完会得到什么

| 设计稿 | 要想清楚的事 |
| --- | --- |
| 游戏愿景 | 谁会玩？最想让他记住哪个瞬间？ |
| 核心玩法循环 | 玩家做什么、得到什么，为什么还想继续？ |
| 游戏系统框架 | 上一步的结果，如何改变下一次选择？ |
| 最小可玩原型 | 第一版做哪些内容？试玩时观察什么？ |

设计稿末尾会附上**能直接发给开发 AI 的第一条需求**，写清要做的动作、反馈和验收方式。

想先看草稿，随时告诉它「先按已有信息出一版，没确定的地方标上暂定」。
