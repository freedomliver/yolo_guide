# 模块 08：DIY 你的项目

> **学习目标**
> 学会修改和定制人脸识别项目，包括改变网页外观、调整检测参数、添加新功能。完成这个模块后，你就能把这个项目变成真正属于你自己的作品。
>
> **预计时长**
> 2-3 小时
>
> **前置要求**
> 完成模块 07：搭建你的第一个 AI 应用

---

## Part 1：修改网页界面（HTML/CSS 修改）

在这一部分，我们将学会改变网页的外观和感觉。网页由两个部分组成：
- **HTML**：网页的结构和内容（就像房子的框架）
- **CSS**：网页的样式和设计（就像房子的装修）

### 任务 1：修改视频框大小和颜色

首先，找到你的项目文件夹中的 `templates/index.html` 文件。用 VSCode 打开它。

#### 修改前的代码

你应该看到类似这样的代码（可能略有不同）：

```html
<style>
    body {
        font-family: Arial, sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        background-color: #f0f0f0;
    }
    
    .container {
        text-align: center;
    }
    
    #video {
        border: 2px solid #333;
        border-radius: 8px;
        max-width: 800px;
        max-height: 600px;
    }
</style>
```

这里的 `#video` 就是视频框的样式。

#### 修改任务

**修改 1：改变视频框大小**

在 VSCode 中，找到这一行：
```css
max-width: 800px;
max-height: 600px;
```

修改为你想要的尺寸。例如，改成更大的：
```css
max-width: 1000px;
max-height: 750px;
```

或者改成更小的：
```css
max-width: 600px;
max-height: 450px;
```

**修改 2：改变边框颜色和粗细**

找到这一行：
```css
border: 2px solid #333;
```

让我们分解这个属性：
- `2px`：边框的粗细（像素）
- `solid`：边框的样式（实线）
- `#333`：边框的颜色（深灰色，16进制颜色代码）

**改变边框粗细**，把 `2px` 改成其他值：
```css
border: 5px solid #333;  /* 更粗的边框 */
border: 1px solid #333;  /* 更细的边框 */
```

**改变边框颜色**，改变 `#333`。常见的颜色代码：
- `#ff0000` = 红色
- `#00ff00` = 绿色
- `#0000ff` = 蓝色
- `#ffd700` = 金色
- `#ff69b4` = 粉色
- `#000000` = 黑色
- `#ffffff` = 白色

例如，改成蓝色：
```css
border: 2px solid #0000ff;
```

**小贴士**：在 VSCode 中，把鼠标悬停在颜色代码上（如 `#0000ff`），会弹出一个颜色选择器，你可以可视化地选择颜色！

#### 修改后的代码示例

```html
<style>
    /* ... 其他样式不变 ... */
    
    #video {
        border: 4px solid #0000ff;  /* 改成蓝色，4px 粗细 */
        border-radius: 8px;
        max-width: 1000px;          /* 改成更宽 */
        max-height: 750px;          /* 改成更高 */
    }
</style>
```

保存文件（`Cmd + S`），然后重新刷新浏览器，你就能看到改变了。

---

### 任务 2：添加你的名字（署名）

现在让我们在网页上加上你的名字，表示这是你的作品。

#### 找到标题部分

在 `index.html` 中找到 `<h1>` 标签（这是最大的标题）。它可能看起来像：

```html
<h1>基于 YOLOv8 的实时人脸检测演示</h1>
```

#### 修改方法

方法一：直接在标题后添加你的名字

```html
<h1>基于 YOLOv8 的实时人脸检测演示 - 演示人：小明</h1>
```

方法二：添加一个副标题（更专业的做法）

在 `<h1>` 下面添加一个新行：

```html
<h1>基于 YOLOv8 的实时人脸检测演示</h1>
<h2 style="color: #666; font-size: 18px; margin-top: 0;">作者：小明 | 创建时间：2025年3月</h2>
```

#### 完整示例

```html
<!DOCTYPE html>
<html>
<head>
    <title>人脸检测演示</title>
    <style>
        /* ... CSS 样式 ... */
    </style>
</head>
<body>
    <div class="container">
        <h1>基于 YOLOv8 的实时人脸检测演示</h1>
        <p style="color: #888; font-size: 14px;">制作人：张三 | 班级：计算机学院 2023级</p>
        <img src="{{ url_for('video_feed') }}" width="800" />
    </div>
</body>
</html>
```

---

### 任务 3：美化整个页面

现在让我们进行更大的设计改造，让页面看起来更专业和美观。

#### 改变背景颜色

找到 `body` 的样式部分，修改 `background-color`：

```css
body {
    /* ... 其他属性 ... */
    background-color: #1a1a2e;  /* 改成深蓝色 */
}
```

常见的好看背景颜色：
- `#f5f5f5`：浅灰色（专业）
- `#1a1a2e`：深蓝色（现代）
- `#0f3460`：更深的蓝色
- `#2c3e50`：深石板灰
- `#ecf0f1`：非常浅的灰色

#### 让标题居中、改字体颜色

修改 `h1` 的样式：

```css
h1 {
    text-align: center;      /* 居中 */
    color: #ffffff;          /* 改成白色 */
    font-size: 40px;         /* 增大字号 */
    margin-bottom: 20px;     /* 增加下方间距 */
}
```

#### 给视频框加圆角和阴影

修改 `#video` 的样式：

```css
#video {
    border: 2px solid #00a8ff;
    border-radius: 15px;     /* 增加圆角（像素） */
    max-width: 900px;
    max-height: 700px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);  /* 添加阴影 */
    transition: transform 0.3s;  /* 鼠标悬停时的平滑动画 */
}

#video:hover {
    transform: scale(1.02);   /* 鼠标悬停时放大 2% */
}
```

#### 完整的美化后的 CSS 示例

将 `index.html` 中的 `<style>` 部分替换为：

```html
<style>
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
    }
    
    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        min-height: 100vh;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        padding: 20px;
    }
    
    .container {
        background-color: rgba(255, 255, 255, 0.95);
        padding: 40px;
        border-radius: 20px;
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
        text-align: center;
        max-width: 1000px;
    }
    
    h1 {
        color: #2c3e50;
        font-size: 36px;
        margin-bottom: 10px;
        font-weight: bold;
    }
    
    .subtitle {
        color: #7f8c8d;
        font-size: 14px;
        margin-bottom: 30px;
    }
    
    #video {
        border: 3px solid #667eea;
        border-radius: 15px;
        max-width: 100%;
        max-height: 600px;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.3);
        display: block;
        margin: 0 auto;
        transition: all 0.3s ease;
    }
    
    #video:hover {
        transform: translateY(-5px);
        box-shadow: 0 15px 40px rgba(102, 126, 234, 0.4);
    }
    
    .status {
        margin-top: 20px;
        padding: 10px;
        background-color: #ecf0f1;
        border-radius: 8px;
        color: #2c3e50;
        font-size: 14px;
    }
</style>
```

#### 修改后的 HTML 主体

```html
<body>
    <div class="container">
        <h1>基于 YOLOv8 的实时人脸检测演示</h1>
        <div class="subtitle">
            制作人：小明 | 班级：计算机科学与技术 2023级 | 学号：20231234
        </div>
        <img id="video" src="{{ url_for('video_feed') }}" alt="实时摄像头画面" />
        <div class="status">
            实时检测进行中... 请确保摄像头权限已开启
        </div>
    </div>
</body>
```

保存文件，刷新浏览器，你就能看到一个专业的、美化后的界面了！

---

## Part 2：修改后端逻辑（Python 修改）

现在我们来改动 Python 代码，添加新功能。

### 任务 4：添加帧计数日志

**什么是帧？** 视频就是一张一张快速连续的静止图像，每一张叫一个"帧"。一个视频摄像头通常每秒捕捉 30 帧（30 FPS，Frames Per Second）。

现在，我们要在每处理 10 帧时，在终端输出一次当前已处理的总帧数。这对于调试和监控程序很有用。

#### 找到 app.py 中的处理函数

打开 `app.py` 文件，找到 `generate_frames` 函数。它应该看起来像这样：

```python
def generate_frames():
    """从摄像头生成视频流"""
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        # 运行 YOLO 检测
        results = model(frame)
        
        # 绘制检测框
        annotated_frame = results[0].plot()
        
        # 编码为 JPEG
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')
```

#### 修改方法

在函数开始处添加一个帧计数器变量：

```python
def generate_frames():
    """从摄像头生成视频流"""
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    frame_count = 0  # 添加这一行：初始化计数器
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        frame_count += 1  # 添加这一行：每次循环让计数器加 1
        
        # 每处理 10 帧，输出一次日志
        if frame_count % 10 == 0:  # 添加这三行
            print(f"已处理 {frame_count} 帧")
        
        # 运行 YOLO 检测
        results = model(frame)
        
        # ... 其余代码保持不变 ...
```

#### 修改后的完整函数

```python
def generate_frames():
    """从摄像头生成视频流"""
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    frame_count = 0
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        frame_count += 1
        
        # 每处理 10 帧，输出一次日志
        if frame_count % 10 == 0:
            print(f"已处理 {frame_count} 帧")
        
        # 运行 YOLO 检测
        results = model(frame)
        
        # 绘制检测框
        annotated_frame = results[0].plot()
        
        # 编码为 JPEG
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')
```

**效果**：当你运行程序时，在终端中你会看到：

```
已处理 10 帧
已处理 20 帧
已处理 30 帧
...
```

这是你的第一个代码修改！你可以改变 `10` 这个数字来控制输出频率：
- 改成 `5` = 每 5 帧输出一次
- 改成 `30` = 每 30 帧输出一次（大约每秒一次）

---

### 任务 5：修改检测参数

YOLO 有一个很重要的参数叫做**置信度阈值（Confidence Threshold）**。

**置信度是什么？** 当 YOLO 检测到一张脸时，它会给出一个"确信程度"（0-1 之间的数字）。例如：
- 0.95 = 95% 确信这是一张脸
- 0.80 = 80% 确信这是一张脸
- 0.50 = 50% 确信这是一张脸

**置信度阈值的作用**：只有当置信度高于这个阈值时，YOLO 才会画出检测框。

例如：
- 阈值设为 0.9：只检测"非常确定"的人脸（准确率高，但可能漏掉一些）
- 阈值设为 0.5：也检测"不太确定"的人脸（检测更多，但可能有误判）

#### 在 app.py 中修改置信度阈值

找到这一行：
```python
results = model(frame)
```

改成：
```python
results = model(frame, conf=0.7)  # 设置置信度阈值为 0.7
```

不同的阈值的意义：
- `conf=0.9`：严格模式，只检测最确定的人脸（最准确）
- `conf=0.7`：平衡模式（推荐）
- `conf=0.5`：宽松模式，检测更多人脸（可能有误判）
- `conf=0.3`：非常宽松模式（可能产生很多误判）

#### 完整修改例子

```python
def generate_frames():
    """从摄像头生成视频流"""
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    frame_count = 0
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        frame_count += 1
        
        if frame_count % 10 == 0:
            print(f"已处理 {frame_count} 帧")
        
        # 修改置信度阈值为 0.6
        results = model(frame, conf=0.6)
        
        annotated_frame = results[0].plot()
        
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')
```

**调试建议**：你可以尝试不同的置信度值，观察检测效果的变化，找到最适合你的设置。

---

## Part 3：进阶 DIY 想法

这部分提供一些有趣的想法，你可以进一步定制你的项目。

### 想法 1：换用不同的 YOLO 模型

YOLOv8 有多个版本，在**速度**和**准确性**之间有不同的权衡：

| 模型 | 大小 | 速度 | 准确性 | 适用场景 |
|------|------|------|--------|---------|
| yolov8n | 3MB | 最快 | 较低 | 实时性要求高，对准确性要求低 |
| yolov8s | 23MB | 快 | 中等 | 平衡场景 |
| yolov8m | 50MB | 中等 | 较好 | 对准确性有要求 |
| yolov8l | 88MB | 较慢 | 最好 | 追求最高准确性 |

#### 修改方法

在 `app.py` 中，找到这一行：
```python
model = YOLO("yolov8n.pt")
```

改成你想要的模型，例如：
```python
model = YOLO("yolov8s.pt")  # 改成小型模型
model = YOLO("yolov8m.pt")  # 改成中等模型
```

当你运行程序时，如果本地没有这个模型，Ultralytics 会自动从网络下载（需要网络连接）。

#### 检测通用物体而不仅仅是人脸

YOLOv8 也可以检测 80 多种物体（人、车、猫、狗、自行车等）。要改成通用物体检测，只需改一行代码：

```python
model = YOLO("yolov8n.pt")  # 这个默认就是通用物体检测模型
```

运行程序时，它会检测视频中的所有物体，不仅仅是人脸。

---

### 想法 2：在网页上显示检测到的人脸数量

这个想法是在网页上实时显示"检测到 3 张人脸"这样的信息。

#### 实现步骤

**第 1 步：修改 Python 后端**

在 `app.py` 中，创建一个新的全局变量来存储人脸数量：

```python
from flask import Flask, render_template, Response, jsonify

app = Flask(__name__)

# 添加一个全局变量
face_count = 0

def generate_frames():
    """从摄像头生成视频流"""
    global face_count  # 声明使用全局变量
    
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        results = model(frame, conf=0.6)
        
        # 获取检测到的人脸数量
        face_count = len(results[0].boxes)  # 修改这一行
        
        annotated_frame = results[0].plot()
        
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')

# 添加一个新的路由，用来获取人脸数量
@app.route('/face_count')
def get_face_count():
    """返回当前检测到的人脸数量"""
    return jsonify({"count": face_count})
```

**第 2 步：修改 HTML 前端**

在 `index.html` 中添加一个显示人脸数量的区域：

```html
<body>
    <div class="container">
        <h1>基于 YOLOv8 的实时人脸检测演示</h1>
        <img id="video" src="{{ url_for('video_feed') }}" />
        
        <!-- 添加这个区域，显示人脸数量 -->
        <div class="face-count">
            检测到的人脸数量：<span id="count">0</span> 张
        </div>
    </div>
    
    <!-- 添加 JavaScript 代码，每秒更新一次 -->
    <script>
        function updateFaceCount() {
            fetch('/face_count')
                .then(response => response.json())
                .then(data => {
                    document.getElementById('count').textContent = data.count;
                });
        }
        
        // 每秒更新一次
        setInterval(updateFaceCount, 1000);
        
        // 页面加载时立即更新一次
        updateFaceCount();
    </script>
</body>
```

**第 3 步：添加 CSS 样式**

在 `<style>` 中添加：

```css
.face-count {
    margin-top: 20px;
    font-size: 20px;
    font-weight: bold;
    color: #667eea;
    padding: 15px;
    background-color: #f0f4ff;
    border-radius: 8px;
}

#count {
    color: #ff6b6b;
    font-size: 28px;
}
```

现在当你打开网页时，你会看到实时显示的人脸数量！

---

### 想法 3：添加截图保存功能

这个想法是让用户点击一个按钮，保存当前的摄像头画面。

#### 实现步骤

**第 1 步：在 app.py 中存储最新的帧**

```python
import os
from datetime import datetime

# 创建保存截图的文件夹
if not os.path.exists('screenshots'):
    os.makedirs('screenshots')

# 全局变量，存储最新的帧
latest_frame = None

def generate_frames():
    """从摄像头生成视频流"""
    global latest_frame, face_count
    
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        results = model(frame, conf=0.6)
        face_count = len(results[0].boxes)
        
        annotated_frame = results[0].plot()
        
        # 保存最新的帧
        latest_frame = annotated_frame
        
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')

# 添加一个路由来保存截图
@app.route('/screenshot')
def screenshot():
    """保存当前帧的截图"""
    if latest_frame is not None:
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = f"screenshots/face_detection_{timestamp}.jpg"
        cv2.imwrite(filename, latest_frame)
        return jsonify({"status": "success", "filename": filename})
    else:
        return jsonify({"status": "error", "message": "没有可用的画面"})
```

**第 2 步：在 HTML 中添加按钮**

```html
<body>
    <div class="container">
        <h1>基于 YOLOv8 的实时人脸检测演示</h1>
        <img id="video" src="{{ url_for('video_feed') }}" />
        
        <div class="face-count">
            检测到的人脸数量：<span id="count">0</span> 张
        </div>
        
        <!-- 添加截图按钮 -->
        <button id="screenshotBtn" onclick="takeScreenshot()">
            拍摄截图
        </button>
    </div>
    
    <script>
        function updateFaceCount() {
            fetch('/face_count')
                .then(response => response.json())
                .then(data => {
                    document.getElementById('count').textContent = data.count;
                });
        }
        
        function takeScreenshot() {
            fetch('/screenshot')
                .then(response => response.json())
                .then(data => {
                    if (data.status === 'success') {
                        alert('截图已保存：' + data.filename);
                    } else {
                        alert('保存失败：' + data.message);
                    }
                });
        }
        
        setInterval(updateFaceCount, 1000);
        updateFaceCount();
    </script>
</body>
```

**第 3 步：添加按钮样式**

```css
button#screenshotBtn {
    margin-top: 15px;
    padding: 12px 30px;
    font-size: 16px;
    background-color: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.3s;
}

button#screenshotBtn:hover {
    background-color: #5568d3;
}

button#screenshotBtn:active {
    transform: scale(0.98);
}
```

现在点击按钮就能保存截图了！截图会保存在项目文件夹的 `screenshots/` 文件夹中。

---

### 想法 4：显示检测置信度

让网页显示 YOLO 对每个检测的"确信程度"。

#### 实现思路

```python
# 在 app.py 中，修改这部分代码：

def generate_frames():
    """从摄像头生成视频流"""
    global latest_frame, face_count
    
    cap = cv2.VideoCapture(0)
    model = YOLO("yolov8n.pt")
    
    while True:
        ret, frame = cap.read()
        if not ret:
            break
        
        results = model(frame, conf=0.6)
        
        # 获取所有检测框和置信度
        boxes = results[0].boxes
        annotated_frame = results[0].plot()
        
        # 在图像上绘制置信度信息
        for box in boxes:
            # box.conf 是置信度
            confidence = box.conf[0].item()  # 获取置信度值
            confidence_percent = f"{confidence * 100:.1f}%"
            
            # 获取框的坐标
            x1, y1, x2, y2 = map(int, box.xyxy[0])
            
            # 在框上方绘制置信度文字
            cv2.putText(annotated_frame, confidence_percent, 
                       (x1, y1 - 10), 
                       cv2.FONT_HERSHEY_SIMPLEX, 
                       0.7, (0, 255, 0), 2)
        
        latest_frame = annotated_frame
        
        ret, buffer = cv2.imencode('.jpg', annotated_frame)
        frame_bytes = buffer.tobytes()
        
        yield (b'--frame\r\n'
               b'Content-Type: image/jpeg\r\n\r\n' + frame_bytes + b'\r\n')
```

现在，每个检测框上方都会显示这个检测的置信度百分比，比如"92.5%"。

---

## Part 4：使用 AI 助手加速开发

当你想添加某个功能但不知道怎么写时，AI 助手可以帮助你。常见的 AI 编程助手有：

- **GitHub Copilot**：付费，但功能强大
- **Claude**（Anthropic）：免费和付费版本都有
- **通义千问**（阿里）：免费中文支持
- **ChatGPT**（OpenAI）：需要订阅

### 如何写好 Prompt（提示）

一个好的 Prompt 应该包含：
1. **上下文**：你在做什么项目
2. **文件信息**：相关的文件路径和代码
3. **目标**：你想要什么效果
4. **约束**：有什么限制条件

### Prompt 模板示例

#### 模板 1：HTML/CSS 修改

```
我在做一个人脸识别 Web 应用，使用 Flask 框架。

项目结构：
- app.py：Python 后端
- templates/index.html：前端网页

我想要修改 index.html 的外观，需求如下：
1. 改变页面背景颜色为深蓝色 (#1a1a2e)
2. 把视频框改成圆角，加上阴影效果
3. 在视频下面添加一个显示"检测到的人脸数量"的区域

请给出修改后的 HTML 代码，包括 CSS 部分。
```

#### 模板 2：Python 功能添加

```
我的 Flask 应用使用 YOLOv8 进行人脸检测。

当前的 generate_frames() 函数代码如下：
[粘贴你的代码]

我想要添加以下功能：
1. 每检测到一张新的人脸，在终端打印一条消息
2. 统计总共检测到了多少张人脸
3. 检测置信度低于 0.5 的时候，用不同颜色的框来标记

请给出修改后的代码。
```

#### 模板 3：整体功能实现

```
我正在教大学新生搭建一个实时人脸识别应用。

技术栈：
- 前端：HTML/CSS/JavaScript
- 后端：Python + Flask
- AI 模型：YOLOv8

需求：
1. 在网页上显示实时摄像头画面，检测人脸
2. 显示检测到的人脸数量
3. 用户可以点击按钮保存当前画面

请给出完整的实现方案，包括：
- Python 后端代码（app.py）的改动
- HTML/JavaScript 前端代码的改动
- 所需的文件夹结构

代码应该是零基础学生能理解的，包含详细的注释。
```

### 使用 AI 的最佳实践

1. **先尝试自己做**：不要一开始就依赖 AI，先尝试理解和自己解决问题
2. **使用 AI 学习**：不仅复制代码，还要理解 AI 给出的解释
3. **逐步测试**：AI 的代码不一定完全正确，需要你测试和调整
4. **提供反馈**：如果代码有问题，告诉 AI 具体是什么地方不对，它会改进

---

## Part 5：调试技巧

当代码出错时，这些技巧能帮助你快速找到问题。

### 技巧 1：读懂错误信息

**查看终端输出**

当你在终端运行程序时出错，会看到类似这样的信息：

```
Traceback (most recent call last):
  File "app.py", line 45, in generate_frames
    model = YOLO("yolov8n.pt")
FileNotFoundError: [Errno 2] No such file or directory: 'yolov8n.pt'
```

**从下往上读**：最后一行是错误的关键信息。在上面的例子中：
- `FileNotFoundError`：找不到文件
- `'yolov8n.pt'`：特指这个文件没找到

**常见错误及解决方案**：

| 错误类型 | 含义 | 解决方法 |
|---------|------|---------|
| `IndentationError` | 缩进错误 | 检查代码的缩进是否正确（通常是空格和 Tab 混用） |
| `NameError: name 'xxx' is not defined` | 变量未定义 | 检查变量名是否拼写正确 |
| `TypeError` | 数据类型错误 | 检查函数的参数类型是否匹配 |
| `FileNotFoundError` | 找不到文件 | 检查文件路径是否正确，文件是否存在 |
| `ModuleNotFoundError` | 缺少模块 | 用 `pip3 install` 安装缺失的模块 |

### 技巧 2：使用浏览器开发者工具

当网页有问题时，打开**开发者工具**（按 `Cmd + Option + I`）。

在 **Console** 标签中，你能看到 JavaScript 的错误信息。例如：

```
Failed to fetch /face_count: TypeError: Failed to fetch
```

这可能意味着后端的 `/face_count` 路由有问题。

### 技巧 3：添加调试输出

在代码中加入 `print()` 语句，看看程序执行的流程：

```python
def generate_frames():
    print("函数开始执行")
    cap = cv2.VideoCapture(0)
    print("摄像头已打开")
    model = YOLO("yolov8n.pt")
    print("模型已加载")
    
    frame_count = 0
    while True:
        ret, frame = cap.read()
        if not ret:
            print("读取帧失败，程序结束")
            break
        
        frame_count += 1
        print(f"正在处理第 {frame_count} 帧")
        
        # ... 其余代码 ...
```

这样你能清楚地看到程序执行到了哪一步，在哪里停止了。

### 技巧 4：最常见的错误

**错误 1：忘记保存文件**
- 解决：确保按 `Cmd + S` 保存了修改

**错误 2：缩进错误**
```python
# 错误示例
def foo():
print("hello")  # 这一行没有缩进

# 正确示例
def foo():
    print("hello")  # 缩进了 4 个空格
```

**错误 3：拼写错误**
```python
# 错误
model = YOLO("yolov8n.pt")
resutls = model(frame)  # resutls 拼错了
annotated_frame = results[0].plot()  # 这里会报错

# 正确
results = model(frame)
```

**错误 4：路由路径错误**
```python
# app.py 中
@app.route('/video_feed')
def video_feed():
    # ...

# HTML 中要这样调用
src="{{ url_for('video_feed') }}"  # 函数名要一致
```

---

<!-- 补充区开始 -->

## 讲师补充区

在实际教学中，你可以：

- **展示修改前后的对比**：用截图或录屏展示各个修改的效果
- **让学生分享作品**：组织一个"作品展示"活动，让学生展示各自的 DIY 成果
- **鼓励创意**：激励学生尝试其他创意修改，而不仅仅是这里列举的
- **分组竞赛**：可以组织学生进行"功能添加"竞赛，看谁能添加最有创意的功能
- **讨论 AI 伦理**：在使用 AI 工具的同时，讨论 AI 辅助编程的利弊
- **版本控制实践**：鼓励学生在本模块中使用 Git，为下一模块做准备

如果学生遇到复杂的问题，记住：
- 逐步调试，不要同时改多个地方
- 做好代码备份，可以在试验前复制一份原文件
- 不怕出错，错误往往是最好的学习机会

<!-- 补充区结束 -->

---

## 总结：你已经掌握的技能

完成这个模块后，你已经能够：

✓ 理解和修改 HTML/CSS，改变网页的外观  
✓ 修改 Python 代码，添加新的功能  
✓ 理解 YOLO 的置信度参数，调整检测的严格程度  
✓ 使用不同的 YOLO 模型  
✓ 使用 AI 助手加速开发  
✓ 调试代码中的常见错误  

更重要的是，**你现在已经可以把这个项目变成属于你自己的作品了**。

---

## 下一步

恭喜完成模块 08！你已经学会了如何 DIY 和定制一个 AI 应用。

在下一个模块中，我们会学习 **Git**——一个版本控制工具，它能帮助你管理代码的多个版本，与团队协作，以及在网上分享你的代码。

**下一模块**：[模块 09：用 Git 管理你的代码](09-用Git管理你的代码.md)
