# 一页游戏设计 · ryu-game-plan

有个游戏点子，却不知道第一句该怎么跟 AI 说？这个 Codex Skill 每次问你一个问题，最后把答案整理成一页设计稿，再写出一段可以直接交给开发 AI 的需求。

## 安装到 Codex

在 Codex 里打开游戏项目，**复制下面这一行，发到对话框**。如果出现安装提示，按提示确认即可。

```text
$skill-installer --repo cchockey08-a11y/ryu-game-plan --path . --name ryu-game-plan --dest .agents/skills
```

装好后，在这个项目里输入 `$ryu-game-plan`，试试下方的钓鱼游戏。

<details>
<summary>用 ChatGPT？直接上传 ZIP</summary>

[下载技能 ZIP](https://github.com/cchockey08-a11y/ryu-game-plan/archive/refs/heads/main.zip)，不用解压。打开 [ChatGPT 技能页](https://chatgpt.com/skills)，点击「添加技能」→「从电脑上传」，选择刚下载的 ZIP。安装完成后，在对话框输入 `@`，搜索 `ryu-game-plan` 并选中它。

</details>

<details>
<summary>Codex 提示没有写入权限？试试终端或手动安装</summary>

如果已安装 Node.js 22.20 或更高版本，在游戏项目根目录打开终端，运行下面这条命令。

```bash
npx skills add cchockey08-a11y/ryu-game-plan -a codex
```

按提示完成安装。没有 Node.js 也可以[下载 ZIP](https://github.com/cchockey08-a11y/ryu-game-plan/archive/refs/heads/main.zip) 并解压，将包含 `SKILL.md` 的文件夹改名为 `ryu-game-plan`，放到项目的 `.agents/skills/` 下。

安装后应能找到 `.agents/skills/ryu-game-plan/SKILL.md`。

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
