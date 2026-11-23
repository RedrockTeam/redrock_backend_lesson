# Linux、WSL2 与 Shell 计算机基础学习导论

前四节课我们已经完成了 Go 基础语法、集合与接口、协程与并发同步的学习。接下来从计算机网络、Web 框架到数据库与缓存，我们的开发、调试、测试和部署都会越来越多地回到 **Linux 与命令行（Shell）** 环境中进行。

这份文档不打算写成一本命令大全，而是整理一份**经过筛选的学习路线与权威资料导航**。不需要一次性把所有命令背下来，建议先搭好环境、跟完核心公开课的前几讲，把命令行变成你日常写代码和查问题的顺手工具。

---

## 一、先把环境搭起来

### Windows 同学：推荐直接使用 WSL2

在 Windows 上学习后端和 Linux 基础，最省心的方式是安装 **WSL2（Windows Subsystem for Linux 2）**，它可以在 Windows 内直接运行完整的 Linux 内核和 Ubuntu 环境，比传统虚拟机轻量得多。

- **官方安装教程（中文）**：[Microsoft Learn — 如何使用 WSL 在 Windows 上安装 Linux](https://learn.microsoft.com/zh-cn/windows/wsl/install)
  - 现代 Windows 10/11 通常只需在管理员 PowerShell 中运行 `wsl --install` 即可完成默认安装（默认发行版为 Ubuntu）。
- **开发环境配置建议**：[Microsoft Learn — Set up a WSL development environment](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)
- **配合 VS Code 使用**：[VS Code 官方文档 — Developing in WSL](https://code.visualstudio.com/docs/remote/wsl)

> **新手避坑提示**：在 WSL2 中写代码时，请把项目目录放在 Linux 自己的主目录下（例如 `~/projects`），**不要**放在 Windows 挂载盘（`/mnt/c/...`）里，否则跨文件系统读写和 `go test` 编译会明显变慢，还容易遇到文件权限异常。

### macOS 同学

macOS 本身就是类 Unix 系统，系统自带的终端（默认 Shell 为 `zsh`）与 Linux 命令行在日常操作上高度一致，无需安装 WSL2，直接打开终端跟随下面资料练习即可。

---

## 二、核心公开课（强烈推荐）

### MIT《计算机教育中缺失的一课》（The Missing Semester of Your CS Education）

这是 MIT 专门为计算机专业学生开设的经典工具课，专门补齐学校课程很少系统讲、但工程师每天都在用的底层工具能力。

- **英文原版官网**：[The Missing Semester of Your CS Education (MIT)](https://missing.csail.mit.edu/)
- **简体中文翻译版**：[计算机教育中缺失的一课（中文版）](https://missing-semester-cn.github.io/)
- **中译组开源仓库**：[CN-missemi/CN_missemi (GitHub)](https://github.com/CN-missemi/CN_missemi)

**建议优先精读与动手跟练的章节：**

1. **课程概览与 Shell**：理解路径、环境变量（`PATH`）、输入输出重定向（`>`、`>>`）与管道（`|`）。
2. **Shell 工具和脚本**：变量、条件判断、通配符、`find` / `grep` 等高频查找工具。
3. **编辑器（Vim）**：不用一开始就追求配置成完整 IDE，先掌握模式切换、基本移动、搜索替换和保存退出（`:wq` / `:q!`），以后连服务器改配置文件会非常顺手。
4. **数据整理（Data Wrangling）**：体会如何用管道把 `grep`、`sed`、`awk`、`sort`、`uniq` 组合起来处理日志和文本。
5. **命令行环境**：任务控制（`Ctrl+C`、`Ctrl+Z`、`bg`/`fg`）、终端复用器（`tmux`）、别名与配置文件（`~/.bashrc` / `~/.zshrc`）、SSH 基础。
6. **版本控制（Git）**：从底层对象模型理解 Git，而不仅仅是背几条命令。

---

## 三、Linux 与 Shell 系统入门资料

如果想在公开课之外，系统补齐 Linux 文件系统、权限、进程和 Shell 脚本基础，可以从下面任选 1–2 份作为手边参考：

- **《The Linux Command Line (TLCL)》**：[LinuxCommand.org 官方免费电子书页面](https://linuxcommand.org/tlcl.php)
  - William Shotts 编写的经典入门书，从零开始讲命令行、文件系统、重定向、权限、进程一直到写 Shell 脚本，语言通俗、非常适合初学者通读前两篇。
- **网道（阮一峰）《Bash 脚本教程》**：[wangdoc.com/bash/](https://wangdoc.com/bash/)（[GitHub 源码](https://github.com/wangdoc/bash-tutorial)）
  - 结构清晰、篇幅精炼的中文文档，写日常自动化脚本或查 Bash 语法细节时非常方便。
- **Linux Journey**：[LabEx 维护的 Linux Journey 官方站](https://labex.io/linuxjourney)
  - 模块化、轻量级的 Linux 入门站点，把命令行、文本处理、用户与权限、进程、网络拆成一个个短小章节，适合碎片时间刷一遍。
- **《鸟哥的 Linux 私房菜——基础学习篇》**：[鸟哥私房菜官方站](https://linux.vbird.org/linux_basic/)
  - 内容非常详尽，不建议从头到尾硬啃，建议当作中文工具书，在遇到**文件权限（`chmod`/`chown`）、文件系统结构、进程管理、压缩打包**等具体问题时按章节查阅。

---

## 四、Git 专项补充资料

第 1 课我们已经体验过基本的 `fork -> pull -> push`，但多人协作和做项目时，分支管理、冲突解决和回退是绕不开的基本功：

- **可视化闯关练习**：[Learn Git Branching](https://learngitbranching.js.org/)
  - 强烈推荐花 1–2 小时把“基础篇”和“远程仓库篇”通关，对 `branch`、`merge`、`rebase`、`HEAD` 会立刻有直观感受。
- **官方权威书籍**：[Pro Git（第二版中文在线阅读）](https://git-scm.com/book/zh/v2)
  - 遇到任何 Git 概念模糊的地方，直接查这本书对应的章节是最稳妥的做法。

---

## 五、动手闯关与日常速查工具

看十遍教程不如亲手在终端里敲一遍，下面几个网站非常适合边玩边查：

- **Linux 命令行闯关游戏**：[OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
  - 通过真实 `ssh` 连上远程靶机，一关一关寻找下一关的密码。非常适合练手隐藏文件、特殊文件名、管道、`find`、`grep`、`base64`、权限和 SSH，**建议至少打通 Level 0 到 Level 15**。
- **命令行语法拆解器**：[ExplainShell](https://explainshell.com/)
  - 在网上看到一条很长、带一堆 `-xyz` 参数的命令不敢随便跑？粘贴进去，它会自动对应 `man` 手册把每个参数的含义可视化拆出来。
- **精简版命令示例手册**：[tldr-pages (GitHub)](https://github.com/tldr-pages/tldr)
  - 系统自带的 `man` 手册很全但太长，`tldr` 只给你列出某个命令最常用的 5–8 个实际例子。
- **Shell 脚本静态检查**：[ShellCheck](https://www.shellcheck.net/)
  - 写 `.sh` 脚本时把代码贴进去检查，它能帮你揪出引号漏写、变量展开错误等常见坑，并解释为什么这样改。

---

## 六、阶段自检清单

学完上面这些资料的入门部分后，如果下面这几件事你都能在终端里独立完成，说明你的 Linux / Shell 基础已经足以支撑后续课程和实战项目了：

- [ ] 能在 WSL2 或 macOS 终端中流畅完成目录切换、文件增删改查、搜索文件内容（`ls`、`cd`、`cp`、`mv`、`rm`、`cat`、`less`、`find`、`grep`）。
- [ ] 理解标准输入/输出/错误输出，会用 `>`、`>>`、`|` 组合命令。
- [ ] 知道如何查看和修改文件权限（`ls -l`、`chmod`），理解环境变量 `PATH` 的作用。
- [ ] 能在终端中独立使用 `go run`、`go build`、`go test -v -race ./...` 运行和测试 Go 项目。
- [ ] 能使用 Git 完成分支创建、提交、查看历史、解决简单冲突并推送到 GitHub。
