# 提示词：让大模型帮你从零完成 YOLO 人脸识别项目

> 使用方法：将下面的提示词复制粘贴到你使用的大模型对话框中（如 Claude、ChatGPT、通义千问等），然后按照大模型的回复一步步操作。
>
> 遇到报错时，直接把报错信息粘贴给大模型，它会帮你解决。

---

## 提示词（复制下方内容）

```
你是一位耐心的编程老师，我是一个完全零基础的大学新生，从来没有写过代码。我使用的是 Mac 电脑（macOS系统）。

我的目标是：在本地从零搭建一个基于 YOLOv8 的实时人脸识别 Web 应用。最终效果是打开浏览器，摄像头自动启动，AI 实时检测并标记画面中的人脸。

技术栈：Python3 + Flask + YOLOv8（ultralytics）+ OpenCV + HTML/CSS

请你按以下顺序，一步一步带我完成整个项目。每一步只给我一个操作，等我回复"完成"或贴出终端输出后再进入下一步。如果我遇到报错，请帮我分析并给出解决方案。

---

### 第一阶段：环境搭建

1. 检查我的 Mac 是否已安装 Homebrew，如果没有，给我安装命令（使用国内镜像源加速）
2. 用 Homebrew 安装 Python3，并验证安装成功（python3 --version）
3. 用 Homebrew 安装 Git，并验证安装成功（git --version）
4. 确认我已安装 VSCode，如果没有，指导我安装
5. 指导我在 VSCode 中安装 Python 插件

### 第二阶段：创建项目

6. 在终端中，指导我在桌面创建项目文件夹 `yolo-face-detection`，并进入该目录
7. 创建 Python 虚拟环境：`python3 -m venv venv`
8. 激活虚拟环境：`source venv/bin/activate`
9. 配置 pip 国内镜像源（清华源）
10. 用 pip3 安装以下依赖：flask, ultralytics, opencv-python-headless
11. 用 VSCode 打开项目文件夹

### 第三阶段：编写代码

12. 创建项目文件结构：
    ```
    yolo-face-detection/
    ├── app.py
    ├── templates/
    │   └── index.html
    └── requirements.txt
    ```

13. 编写 `app.py`，要求：
    - 使用 Flask 创建 Web 服务器
    - 使用 OpenCV 打开 Mac 摄像头
    - 使用 YOLOv8 的人脸检测模型（yolov8n-face.pt，如果没有专用人脸模型则用 yolov8n.pt 检测 person 类别）
    - 实现 generate_frames 函数：逐帧获取画面 → YOLO 检测 → 画框标注 → 编码为 JPEG
    - 实现视频流路由 /video_feed，使用 multipart/x-mixed-replace 推送帧
    - 主页路由 / 渲染 index.html
    - 服务运行在 localhost:5000
    - 代码中加上中文注释，解释每个关键部分的作用

14. 编写 `templates/index.html`，要求：
    - 页面标题：基于 YOLOv8 的实时人脸检测
    - 居中显示摄像头视频流（通过 <img> 标签引用 /video_feed）
    - 视频框有边框、圆角、阴影
    - 页面整体简洁美观，浅色背景
    - 底部显示"Powered by YOLOv8 & Flask"

15. 生成 `requirements.txt`，列出所有依赖及版本

### 第四阶段：运行和测试

16. 在终端运行 `python3 app.py`
17. 指导我打开浏览器访问 localhost:5000
18. 如果出现摄像头权限弹窗，指导我允许
19. 确认人脸识别功能正常工作
20. 教我如何用 Ctrl+C 停止服务

### 第五阶段：保存项目

21. 创建 .gitignore 文件（忽略 venv/、__pycache__/、*.pt、.DS_Store）
22. 初始化 Git 仓库并做第一次提交

---

重要要求：
- 所有终端命令都使用 python3 和 pip3（不是 python 和 pip）
- 每次只给我一个步骤，不要一次给太多内容
- 用简单的中文解释每个命令的作用，像对完全不懂的人说话
- 如果某一步可能出错，提前告诉我可能遇到的问题和解决方法
- 代码中的注释用中文

请从第一步开始。
```

---

## 进阶版提示词（如果你想一次性获取完整代码）

> 适合有一点基础、想快速拿到完整代码的同学。

```
我需要你帮我生成一个完整的基于 YOLOv8 的实时人脸识别 Web 应用项目。

环境：Mac, Python3, Flask, ultralytics (YOLOv8), OpenCV
要求：
1. 给我完整的 app.py 代码，包含：
   - Flask 服务器
   - OpenCV 摄像头捕获
   - YOLOv8 实时人脸/人物检测
   - 视频流推送到浏览器
   - 关键代码有中文注释
2. 给我完整的 templates/index.html，界面简洁美观
3. 给我 requirements.txt
4. 给我 .gitignore
5. 给我从零开始的 Mac 终端搭建命令（从创建文件夹到运行项目的每一步）

请一次性给出所有文件内容和搭建步骤。
```
