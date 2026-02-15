# 第1章：Git 简介与安装

## 1.1 什么是 Git？

Git 是一个分布式版本控制系统，用于跟踪文件的变化，协调多人协作开发。

### 版本控制系统

版本控制系统（VCS）可以记录文件的所有修改历史，让你能够：
- 查看文件的历史版本
- 恢复到之前的任何版本
- 比较不同版本之间的差异
- 多人协作开发同一项目

### Git 的特点

1. **分布式**：每个开发者都有完整的代码仓库
2. **快速**：大部分操作在本地完成
3. **强大的分支管理**：创建、合并分支非常容易
4. **数据完整性**：使用 SHA-1 哈希保证数据完整
5. **开源免费**：完全免费，社区活跃

## 1.2 为什么使用 Git？

### 没有 Git 的困境

```
项目文件夹/
├── index.html
├── index_备份.html
├── index_最终版.html
├── index_最终版2.html
├── index_真的是最终版.html
└── index_这次真的是最终版.html
```

这种方式的问题：
- 文件名混乱，难以管理
- 不知道每个版本改了什么
- 多人协作时容易冲突
- 占用大量存储空间

### 使用 Git 的优势

```bash
# 清晰的版本历史
commit 3a8f9c2 - 添加用户登录功能
commit 7b2e1d4 - 修复导航栏样式问题
commit 9c4a6f8 - 初始化项目
```

- 清晰的版本记录
- 可以随时回退
- 方便多人协作
- 节省存储空间

## 1.3 Git 的工作原理

### 三个区域

```
工作区              暂存区              版本库
(Working)          (Staging)          (Repository)
   |                  |                    |
   |   git add        |    git commit      |
   |----------------->|------------------->|
   |                  |                    |
修改文件           准备提交的文件        已提交的版本
```

- **工作区**：你实际编辑文件的地方
- **暂存区**：临时存放即将提交的修改
- **版本库**：Git 保存项目历史的地方

### 文件状态

```
未跟踪 -----> 已跟踪 -----> 已修改 -----> 已暂存 -----> 已提交
(Untracked)  (Tracked)   (Modified)   (Staged)   (Committed)
```

## 1.4 安装 Git

### Windows 系统

**方法1：官方安装包**

1. 访问 [https://git-scm.com/download/win](https://git-scm.com/download/win)
2. 下载安装包
3. 运行安装程序，建议使用默认设置
4. 安装完成后，右键菜单会出现 "Git Bash Here"

**方法2：使用包管理器**

```bash
# 使用 Chocolatey
choco install git

# 使用 Scoop
scoop install git
```

### macOS 系统

**方法1：Homebrew（推荐）**

```bash
brew install git
```

**方法2：Xcode Command Line Tools**

```bash
xcode-select --install
```

**方法3：官方安装包**

访问 [https://git-scm.com/download/mac](https://git-scm.com/download/mac) 下载安装。

### Linux 系统

**Debian/Ubuntu**

```bash
sudo apt update
sudo apt install git
```

**Fedora**

```bash
sudo dnf install git
```

**CentOS/RHEL**

```bash
sudo yum install git
```

**Arch Linux**

```bash
sudo pacman -S git
```

## 1.5 验证安装

安装完成后，打开终端（Windows 使用 Git Bash），输入：

```bash
git --version
```

如果显示版本号，说明安装成功：

```
git version 2.43.0
```

## 1.6 Git 图形界面工具

虽然本教程主要讲解命令行操作，但你也可以使用图形界面工具：

### GitHub Desktop
- 官网：[https://desktop.github.com/](https://desktop.github.com/)
- 特点：简单易用，适合初学者
- 平台：Windows、macOS

### SourceTree
- 官网：[https://www.sourcetreeapp.com/](https://www.sourcetreeapp.com/)
- 特点：功能强大，免费
- 平台：Windows、macOS

### GitKraken
- 官网：[https://www.gitkraken.com/](https://www.gitkraken.com/)
- 特点：界面美观，跨平台
- 平台：Windows、macOS、Linux

### VS Code
- 内置 Git 支持
- 安装 GitLens 插件增强功能

## 1.7 第一次使用 Git

安装完成后，需要进行基本配置（下一章详细讲解）：

```bash
# 设置用户名
git config --global user.name "你的名字"

# 设置邮箱
git config --global user.email "your.email@example.com"
```

## 1.8 获取帮助

Git 有完善的帮助系统：

```bash
# 查看所有命令
git help

# 查看特定命令的帮助
git help <command>
git help commit

# 简短帮助
git <command> -h
git commit -h
```

## 1.9 小结

- Git 是分布式版本控制系统
- Git 有工作区、暂存区、版本库三个区域
- 根据操作系统选择合适的安装方式
- 使用 `git --version` 验证安装
- 可以选择命令行或图形界面工具

下一章我们将学习 Git 的基础配置。
