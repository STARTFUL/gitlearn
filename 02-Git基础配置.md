# 第2章：Git 基础配置

在开始使用 Git 之前，需要进行一些基本配置。这些配置会影响 Git 的行为和提交信息。

## 2.1 配置级别

Git 有三个配置级别：

### 1. 系统级别（--system）

对所有用户生效，配置文件位置：
- Linux/Mac: `/etc/gitconfig`
- Windows: `Git安装目录/etc/gitconfig`

```bash
git config --system <key> <value>
```

### 2. 全局级别（--global）

对当前用户的所有仓库生效，配置文件位置：
- Linux/Mac: `~/.gitconfig` 或 `~/.config/git/config`
- Windows: `C:\Users\用户名\.gitconfig`

```bash
git config --global <key> <value>
```

### 3. 仓库级别（--local）

只对当前仓库生效，配置文件位置：
- `.git/config`（仓库目录下）

```bash
git config --local <key> <value>
```

### 优先级

```
仓库级别 > 全局级别 > 系统级别
```

## 2.2 必需配置

### 配置用户名和邮箱

这是使用 Git 前必须配置的信息，会出现在每次提交中。

```bash
# 配置用户名
git config --global user.name "张三"

# 配置邮箱
git config --global user.email "zhangsan@example.com"
```

**注意**：
- 如果使用 GitHub/GitLab，邮箱应与账号邮箱一致
- 用户名可以使用中文，但建议使用英文
- 这些信息会公开显示在提交记录中

## 2.3 查看配置

### 查看所有配置

```bash
# 查看所有配置
git config --list

# 查看所有配置及其来源
git config --list --show-origin
```

### 查看特定配置

```bash
# 查看用户名
git config user.name

# 查看邮箱
git config user.email

# 查看全局配置
git config --global --list

# 查看仓库配置
git config --local --list
```

## 2.4 常用配置项

### 1. 默认分支名称

Git 2.28+ 版本可以配置默认分支名：

```bash
# 设置默认分支名为 main
git config --global init.defaultBranch main
```

### 2. 文本编辑器

设置 Git 使用的默认编辑器：

```bash
# 使用 VS Code
git config --global core.editor "code --wait"

# 使用 Vim
git config --global core.editor vim

# 使用 Nano
git config --global core.editor nano

# 使用 Notepad++（Windows）
git config --global core.editor "'C:/Program Files/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin"
```

### 3. 差异比较工具

```bash
# 使用 VS Code 作为 diff 工具
git config --global diff.tool vscode
git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
```

### 4. 合并工具

```bash
# 使用 VS Code 作为 merge 工具
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

### 5. 颜色输出

```bash
# 启用颜色输出（通常默认开启）
git config --global color.ui auto
```

### 6. 换行符处理

**Windows 系统**：

```bash
# 提交时转换为 LF，检出时转换为 CRLF
git config --global core.autocrlf true
```

**Mac/Linux 系统**：

```bash
# 提交时转换为 LF，检出时不转换
git config --global core.autocrlf input
```

### 7. 别名配置

为常用命令设置简短别名：

```bash
# 状态
git config --global alias.st status

# 提交
git config --global alias.ci commit

# 检出
git config --global alias.co checkout

# 分支
git config --global alias.br branch

# 日志（美化）
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# 撤销上次提交
git config --global alias.undo "reset --soft HEAD^"

# 查看最后一次提交
git config --global alias.last "log -1 HEAD"
```

使用别名：

```bash
git st          # 等同于 git status
git ci -m "msg" # 等同于 git commit -m "msg"
git lg          # 美化的日志输出
```

### 8. 凭证存储

避免每次都输入用户名密码：

```bash
# 永久存储（不推荐，不安全）
git config --global credential.helper store

# 缓存15分钟（默认）
git config --global credential.helper cache

# 缓存1小时
git config --global credential.helper 'cache --timeout=3600'

# Windows 使用凭证管理器
git config --global credential.helper manager

# Mac 使用钥匙串
git config --global credential.helper osxkeychain
```

### 9. 忽略文件权限变化

```bash
# 忽略文件权限变化（Linux/Mac）
git config --global core.filemode false
```

### 10. 推送行为

```bash
# 只推送当前分支
git config --global push.default simple

# 推送所有匹配的分支
git config --global push.default matching
```

## 2.5 配置文件示例

一个完整的 `.gitconfig` 文件示例：

```ini
[user]
    name = 张三
    email = zhangsan@example.com

[core]
    editor = code --wait
    autocrlf = true
    filemode = false

[init]
    defaultBranch = main

[color]
    ui = auto

[alias]
    st = status
    ci = commit
    co = checkout
    br = branch
    lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
    undo = reset --soft HEAD^
    last = log -1 HEAD

[credential]
    helper = manager

[push]
    default = simple

[pull]
    rebase = false
```

## 2.6 修改和删除配置

### 修改配置

```bash
# 直接重新设置即可
git config --global user.name "新名字"
```

### 删除配置

```bash
# 删除特定配置
git config --global --unset user.name

# 删除整个配置节
git config --global --remove-section alias
```

### 编辑配置文件

```bash
# 直接编辑全局配置文件
git config --global --edit

# 编辑仓库配置文件
git config --local --edit
```

## 2.7 SSH 密钥配置

使用 SSH 协议连接远程仓库更安全便捷。

### 1. 检查是否已有 SSH 密钥

```bash
ls -al ~/.ssh
```

查找 `id_rsa.pub` 或 `id_ed25519.pub` 文件。

### 2. 生成 SSH 密钥

```bash
# 使用 ED25519 算法（推荐）
ssh-keygen -t ed25519 -C "your.email@example.com"

# 如果系统不支持 ED25519，使用 RSA
ssh-keygen -t rsa -b 4096 -C "your.email@example.com"
```

按提示操作：
- 按 Enter 使用默认文件位置
- 输入密码（可选，建议设置）
- 再次输入密码确认

### 3. 添加 SSH 密钥到 ssh-agent

```bash
# 启动 ssh-agent
eval "$(ssh-agent -s)"

# 添加私钥
ssh-add ~/.ssh/id_ed25519
```

### 4. 复制公钥

```bash
# Linux/Mac
cat ~/.ssh/id_ed25519.pub

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# 或者直接查看文件内容
```

### 5. 添加到 GitHub/GitLab

- GitHub: Settings → SSH and GPG keys → New SSH key
- GitLab: Preferences → SSH Keys

粘贴公钥内容，保存。

### 6. 测试连接

```bash
# 测试 GitHub
ssh -T git@github.com

# 测试 GitLab
ssh -T git@gitlab.com
```

成功会显示：
```
Hi username! You've successfully authenticated...
```

## 2.8 小结

- Git 有三个配置级别：系统、全局、仓库
- 必须配置用户名和邮箱
- 使用别名提高效率
- 配置 SSH 密钥实现免密登录
- 使用 `git config --list` 查看所有配置

下一章我们将学习 Git 的基本操作。
