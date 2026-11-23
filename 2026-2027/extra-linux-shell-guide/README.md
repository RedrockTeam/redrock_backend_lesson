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

## 相关资料（该部分添加自己学习过的资料） 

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
6. **版本控制（Git）**：从底层对象模型理解 Git，而不仅仅是背几条命令
---
