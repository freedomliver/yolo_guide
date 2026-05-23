# 模块 09：用 Git 管理你的代码

> **学习目标**：掌握版本控制基础，学会用 Git 跟踪代码变化，学会将代码推送到 Gitee（在线代码托管平台），养成良好的代码管理习惯。
>
> **预计时长**：1 小时
>
> **前置要求**：完成模块 08

---

## 1. 为什么需要版本控制

想象一下，你在写一篇长文章。写到一半时，你突然想尝试一个新的想法，于是把文件另存为 `文章_v2.docx`。改了半天后，发现新想法不行，想回到之前的版本。你打开 `文章_v1.docx`，继续编辑，又保存成 `文章_v1_修改版.docx`...

最后，你的文件夹里堆满了：`文章_v1`、`文章_v2`、`文章_v3`、`文章_最终版`、`文章_最终最终版`、`文章_真的是最终版`...

**写代码时也会遇到同样的问题。** 这就是为什么我们需要**版本控制**。

### 版本控制能做什么

- **保存历史**：记录代码的每一次重要变化
- **查看变化**：清楚地看到"这次改动改了哪些地方"
- **恢复旧版本**：一条命令就能回到任何以前的版本
- **团队协作**：多个人可以同时修改代码，版本控制帮你整合这些改动
- **追踪责任**：每次改动都记录是谁改的，改的是什么

### 没有版本控制的痛苦

不用版本控制的后果：

```
我的项目/
├── yolo_face_detection.py          # 不知道这是哪个版本
├── yolo_face_detection_v2.py       # 比 v1 多了什么功能？
├── yolo_face_detection_最终版.py   # 这个才是最新的吗？
├── yolo_face_detection_老版本.py   # 以防万一保留
├── yolo_face_detection_backup.py   # 另一个备份
└── yolo_face_detection_20250523.py # 用日期标记的版本
```

**而用 Git 后：** 只有一个文件 `yolo_face_detection.py`，所有版本历史都被 Git 记录在一个隐藏的 `.git` 文件夹里。

<!-- 补充区开始 -->
<!-- 讲师补充：可以找到或绘制一个对比图示，展示有/无版本控制的两种文件管理方式 -->
<!-- 补充区结束 -->

---

## 2. Git 是什么

**Git** 是世界上最流行的版本控制工具，被数百万开发者使用。

### 基本概念

#### 仓库（Repository）

简称"仓库"或"Repo"，就是一个被 Git 跟踪的项目文件夹。Git 会在这个文件夹中的隐藏目录 `.git` 中存放所有的版本历史。

你可以把仓库想象成一个"保险箱"，把你的代码存进去，Git 会帮你记录里面发生的每一个变化。

#### 提交（Commit）

一次**提交**就是一次"存档"操作。每当你完成了一个功能、修复了一个 bug，或者改进了某些代码，你就可以进行一次提交，把这些改变保存到 Git 的历史记录中。

**一个好的提交应该包含：**

- 一些相关的代码改动（比如"实现了人脸检测功能"或"修复了加载模型的 bug"）
- 一条简明的说明信息，解释这次改动是为了做什么

#### 分支（Branch）

分支就像游戏中的"存档分线"。主分支通常叫 `main` 或 `master`。你可以创建新分支来尝试新想法，不会影响主分支。这次课程中，我们主要在 `main` 分支上工作，不需要深入分支的细节。

### 提交的类比

提交就像拍照：

```
❌ 不好的做法：
  提交：yolo_face_detection.py（你不知道改了什么）
  提交：yolo_face_detection.py（还是不知道改了什么）

✓ 好的做法：
  提交："添加摄像头实时检测功能"
  提交："修复人脸框显示位置的计算错误"
  提交："优化模型加载速度"
```

每条信息都很清楚，看历史记录时一目了然。

<!-- 补充区开始 -->
<!-- 讲师补充：Git 的更多核心概念解释，可以用更多类比和图示 -->
<!-- 补充区结束 -->

---

## 3. 安装 Git

### 检查是否已安装

首先检查 Mac 上是否已经安装了 Git：

```bash
git --version
```

如果看到类似的输出，说明 Git 已经安装：

```
git version 2.45.1
```

如果没有安装，你会看到错误信息。

### 安装 Git

#### 方式一：使用 Homebrew（推荐）

如果你按照模块 02 的步骤安装了 Homebrew，可以用它来安装 Git：

```bash
brew install git
```

#### 方式二：下载安装程序

1. 访问 [https://git-scm.com/download/mac](https://git-scm.com/download/mac)
2. 下载适合你 Mac 的版本（Intel 芯片或 Apple Silicon）
3. 按照安装向导完成安装

安装完成后，重启终端，再次运行 `git --version` 确认。

---

## 4. Git 首次配置

在使用 Git 之前，你需要告诉 Git "你是谁"。这样，Git 在记录提交时就能知道每次改动是由谁做的。

### 配置用户名和邮箱

运行以下两条命令（把引号里的内容替换成你的信息）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

**例子：**

```bash
git config --global user.name "张三"
git config --global user.email "zhangsan@example.com"
```

### 验证配置

运行以下命令，检查配置是否成功：

```bash
git config --global user.name
git config --global user.email
```

你应该看到刚才设置的名字和邮箱。

### `--global` 是什么意思

`--global` 表示这个配置是**全局的**，对你电脑上的所有 Git 仓库都适用。如果你不加 `--global`，只会对当前项目有效。

<!-- 补充区开始 -->
<!-- 讲师补充：Git 配置的更多选项（如编辑器设置、缩写配置等） -->
<!-- 补充区结束 -->

---

## 5. Git 基本操作流程

下面是使用 Git 的典型工作流程。我们会在后面的动手练习中实际操作。

### 5.1 初始化仓库：`git init`

在你的项目文件夹中，运行这条命令来创建一个新的 Git 仓库：

```bash
git init
```

输出示例：

```
已初始化空的 Git 仓库于 /Users/yourname/yolo-face-detection/.git/
```

这条命令会在当前目录创建一个隐藏的 `.git` 文件夹，Git 会在这里存放所有的版本历史。

### 5.2 查看状态：`git status`

运行这条命令，你可以看到：

- 哪些文件被修改了
- 哪些新文件还没被 Git 跟踪
- 哪些文件已经准备好提交

```bash
git status
```

输出示例（第一次运行）：

```
在分支 main

尚无提交

未跟踪的文件:
  (使用 "git add <文件>..." 包含要提交的内容)
        app.py
        requirements.txt

没有添加到提交的变化
```

### 5.3 选择要提交的文件：`git add`

`git add` 用来选择你想要在这次提交中包含哪些文件的改动。这个步骤叫做**暂存**（staging）。

#### 添加一个特定文件

```bash
git add app.py
```

#### 添加所有改动的文件

```bash
git add .
```

`.` 代表当前目录，所以 `git add .` 会添加当前目录及其子目录中的所有新文件和修改。

### 5.4 提交：`git commit`

当你已经用 `git add` 选择好了要提交的文件，就可以提交了：

```bash
git commit -m "你的提交信息"
```

**例子：**

```bash
git commit -m "完成人脸识别基础功能"
```

输出示例：

```
[main (root-commit) 1a2b3c4] 完成人脸识别基础功能
 2 files changed, 50 insertions(+)
 create mode 100644 app.py
 create mode 100644 requirements.txt
```

### 5.5 查看历史：`git log`

查看所有提交历史：

```bash
git log
```

输出示例：

```
commit 1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t
Author: 张三 <zhangsan@example.com>
Date:   Fri May 23 15:30:45 2025 +0800

    完成人脸识别基础功能

commit 2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q8r9s0t1
Author: 张三 <zhangsan@example.com>
Date:   Fri May 23 14:20:30 2025 +0800

    修复模型加载的路径问题
```

**有用的变体：**

```bash
# 显示简洁版本（每个提交一行）
git log --oneline

# 显示最后 5 个提交
git log -5

# 显示每个提交改动的文件
git log --name-only
```

### 典型的工作流程

完整的工作流程是这样的：

```bash
# 1. 创建项目文件夹
mkdir yolo-project
cd yolo-project

# 2. 初始化 Git 仓库
git init

# 3. 创建或修改文件（用你的编辑器）
# ... 你在这里编辑代码 ...

# 4. 查看状态
git status

# 5. 添加文件
git add .

# 6. 提交
git commit -m "添加项目的初始代码"

# 7. 再次修改文件
# ... 你在这里继续编辑代码 ...

# 8. 重复步骤 4-6
git status
git add .
git commit -m "修复了某个 bug"

# 9. 查看历史
git log
```

<!-- 补充区开始 -->
<!-- 讲师补充：Git 命令的更多用法、如何撤销改动、如何比较版本差异等 -->
<!-- 补充区结束 -->

---

## 6. .gitignore 文件

有些文件不应该被提交到仓库里，比如：

- **虚拟环境文件夹** (`venv/`)：太大了，别人可以用 `requirements.txt` 重新生成
- **模型文件** (`.pt` 文件)：YOLOv8 模型文件特别大，不适合上传
- **Mac 系统文件** (`.DS_Store`)：Mac 自动生成的文件，没有用
- **缓存文件** (`__pycache__/`, `.pyc`)：Python 生成的临时文件
- **环境变量文件** (`.env`)：可能包含密码或 API 密钥，绝对不能上传

### 创建 .gitignore

在项目根目录创建一个名叫 `.gitignore` 的文件（注意，文件名前面有一个点）。

```bash
touch .gitignore
```

### 为人脸识别项目配置 .gitignore

用编辑器打开 `.gitignore` 文件，添加以下内容：

```
# 虚拟环境
venv/
env/
ENV/

# Python 缓存
__pycache__/
*.py[cod]
*$py.class
*.so

# 模型文件（太大了）
*.pt
*.pth
*.onnx

# IDE 和编辑器配置
.vscode/
.idea/
*.swp
*.swo

# Mac 系统文件
.DS_Store

# 环境变量
.env
.env.local

# 本地测试输出
*.log
temp/
tmp/
```

### 验证 .gitignore 的效果

创建一个 `.gitignore` 后，被它列出的文件就不会被 `git add .` 添加。你可以验证：

```bash
git status
```

你应该看不到被忽略的文件。

<!-- 补充区开始 -->
<!-- 讲师补充：.gitignore 的高级用法、不同项目类型的推荐配置 -->
<!-- 补充区结束 -->

---

## 7. 推送到 Gitee

现在，你已经用 Git 管理了本地的代码。接下来，我们要把代码上传到一个在线的代码托管平台，这样：

- 你的代码会被备份在云端
- 你可以在不同的电脑上访问你的代码
- 可以与朋友或团队成员分享你的代码
- 将来可以展示你的项目给潜在的雇主

### 什么是 Gitee

**Gitee** 是中国版的 GitHub，一个在线代码托管平台。类似的平台还有 GitHub、GitLab 等，但 Gitee 在国内的网络环境下速度更快，而且是中文界面。

### 第一步：注册 Gitee 账号

1. 访问 [https://gitee.com](https://gitee.com)
2. 点击页面右上角的"注册"按钮
3. 填写"邮箱"、"密码"等信息
4. 点击"创建账户"
5. 按提示验证邮箱

注册完成后，记住你的用户名，后面会用到。

<!-- 补充区开始 -->
<!-- 讲师补充：注册过程的详细截图 -->
<!-- 补充区结束 -->

### 第二步：在 Gitee 上创建仓库

1. 登录 Gitee 后，点击页面右上角的"+"按钮
2. 选择"新建仓库"
3. 填写仓库信息：
   - **仓库名称**：比如 `yolo-face-detection`（用英文和连字符）
   - **仓库描述**（可选）：比如 "Mac 零基础 YOLO 人脸识别项目"
   - **私有/公开**：选择"公开"（这样别人也能看到你的代码）
   - **初始化此仓库**：**不要勾选**（因为我们已经有本地的仓库了）
4. 点击"创建"按钮

创建完成后，你会看到一个仓库页面。记住页面上显示的仓库链接，类似这样：

```
https://gitee.com/你的用户名/yolo-face-detection.git
```

<!-- 补充区开始 -->
<!-- 讲师补充：创建仓库过程的详细截图 -->
<!-- 补充区结束 -->

### 第三步：关联本地仓库和远程仓库

现在，你需要告诉你的本地 Git，"远程仓库"在哪里。运行以下命令（把链接替换成你的仓库链接）：

```bash
git remote add origin https://gitee.com/你的用户名/yolo-face-detection.git
```

**例子：**

```bash
git remote add origin https://gitee.com/zhangsan/yolo-face-detection.git
```

这条命令把远程仓库昵称为 `origin`（这是一个惯例）。

#### 验证关联

运行以下命令，检查关联是否成功：

```bash
git remote -v
```

你应该看到类似的输出：

```
origin  https://gitee.com/zhangsan/yolo-face-detection.git (fetch)
origin  https://gitee.com/zhangsan/yolo-face-detection.git (push)
```

### 第四步：推送代码

现在，把你的本地代码推送到 Gitee：

```bash
git push -u origin main
```

第一次推送时需要加 `-u` 参数，这样 Git 会记住你的推送目标。之后你可以直接用 `git push`。

Gitee 会要求你输入邮箱和密码（或 Gitee 的访问令牌）：

```
Username for 'https://gitee.com': 你的邮箱
Password for 'https://你的邮箱@gitee.com': 你的密码
```

输入正确的信息后，按回车。

输出示例：

```
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 8 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (10/10), 2.34 KiB | 2.34 MiB/s, done.
Total 10 (delta 0), reused 0 (delta 0), pack-reused 0
remote: Gitee: 向分支 main 推送了 10 个对象
To https://gitee.com/zhangsan/yolo-face-detection.git
 * [new branch]      main -> main
 分支 'main' 设置为跟踪来自 'origin' 的远程分支 'main'。
```

### 第五步：验证

现在，打开浏览器访问你的 Gitee 仓库页面（https://gitee.com/你的用户名/你的仓库名），你应该能看到你的代码已经被上传上去了！

### 后续推送

以后每当你做了新的提交，就可以用以下命令推送到 Gitee：

```bash
git push
```

只需 `git push`，不需要 `-u origin main` 了。

### 使用令牌而不是密码（可选）

为了安全，Gitee（和 GitHub）现在推荐使用"访问令牌"代替密码进行推送。

**生成令牌的步骤：**

1. 登录 Gitee
2. 点击右上角你的头像，选择"设置"
3. 在左侧菜单找到"私人令牌"（或"Personal Access Token"）
4. 点击"生成新令牌"
5. 选择权限（至少选择 `api` 和 `push`）
6. 复制生成的令牌并保存到安全的地方

**使用令牌推送：**

当 Gitee 要求密码时，粘贴这个令牌而不是密码。

<!-- 补充区开始 -->
<!-- 讲师补充：Gitee 令牌的详细配置步骤、SSH 密钥的配置（更高级的方法）-->
<!-- 补充区结束 -->

---

## 8. 动手练习

现在，让我们把模块 08 中修改过的人脸识别项目推送到 Gitee。

### 步骤 1：进入项目目录

```bash
cd ~/Desktop/yolo-face-detection
```

（假设你的项目在 `~/Desktop/yolo-face-detection`，根据实际情况调整）

### 步骤 2：检查 Git 状态

```bash
git status
```

如果你的项目还没有初始化为 Git 仓库，你会看到一条错误信息。此时运行：

```bash
git init
```

### 步骤 3：创建 .gitignore

在项目根目录创建 `.gitignore` 文件，复制上面"第 6 节"给出的内容。

### 步骤 4：添加所有文件

```bash
git add .
```

### 步骤 5：进行首次提交

```bash
git commit -m "初始化人脸识别项目：完成基础功能和自定义修改"
```

### 步骤 6：在 Gitee 上创建新仓库

按照"第 7 节"的说明，在 Gitee 上创建一个新仓库。

### 步骤 7：关联远程仓库

```bash
git remote add origin https://gitee.com/你的用户名/yolo-face-detection.git
```

### 步骤 8：推送代码

```bash
git push -u origin main
```

### 步骤 9：验证

在浏览器中打开你的 Gitee 仓库页面，确认代码已经上传。

**如果一切顺利，恭喜你！你已经成功地用 Git 管理并上传了你的项目！**

<!-- 补充区开始 -->
<!-- 讲师补充：常见问题排查、如果推送失败应该怎么办、如何修改已推送的提交等 -->
<!-- 补充区结束 -->

---

## 9. 常见问题排查

### 问题 1：推送时要求输入密码，但我不知道是什么

**解决方案：** 使用 Gitee 的个人访问令牌（见第 7 节）。当要求密码时，粘贴令牌。

### 问题 2：输入用户名/密码后，推送还是失败

**可能的原因：**
- 用户名或密码（令牌）输入错误
- 网络问题
- Gitee 服务器问题

**解决方案：**
1. 检查你的用户名和密码（或令牌）是否正确
2. 检查网络连接
3. 等待几分钟后重试

### 问题 3：遇到 "fatal: remote origin already exists"

这说明你已经关联过远程仓库。你可以：

```bash
# 查看现在关联的远程仓库
git remote -v

# 如果需要更改，可以删除旧的并添加新的
git remote remove origin
git remote add origin 新的仓库地址
```

### 问题 4：提交时看到 "Please tell me who you are"

这说明你还没有配置 Git 用户名和邮箱。回到"第 4 节"按照步骤配置。

<!-- 补充区开始 -->
<!-- 讲师补充：更多常见问题、高级故障排除、与 Gitee 相关的特有问题 -->
<!-- 补充区结束 -->

---

## 10. 小贴士

- **提交信息要清晰**：几个月后再看 `git log`，清晰的提交信息能帮助你快速理解每次改动是为了什么。
- **频繁提交**：不要等到做完了很多功能才提交一次。相反，完成一个小功能就提交一次。这样，如果需要回滚，损失也最小。
- **避免提交太多不相关的改动**：一个提交最好只包含相关的改动。比如，不要在"修复了 bug"的提交中同时包含"添加了新功能"。
- **使用有意义的文件名**：给 `.gitignore` 等文件起好名字，遵循约定（比如 `README.md`、`requirements.txt` 等），这样别人（包括未来的你）更容易理解项目结构。

---

## 总结

在这个模块中，你学到了：

1. **版本控制的重要性**：为什么需要管理代码的版本
2. **Git 的基本概念**：仓库、提交、分支
3. **Git 基本操作**：`init`、`status`、`add`、`commit`、`log`
4. **文件忽略**：用 `.gitignore` 排除不需要跟踪的文件
5. **在线托管**：把代码推送到 Gitee，进行云端备份和分享

这些知识足以支撑一个小项目的管理。当你学习更多编程知识后，可以深入学习 Git 的高级功能（如分支管理、合并冲突解决等）。

---

下一模块：[模块 10：进阶方向与资源](10-进阶方向与资源.md)
