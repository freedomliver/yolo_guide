# 模块 05：Web 开发基础

> **学习目标**
> - 理解浏览器和服务器的通信原理
> - 掌握 HTML 的基本结构和常用标签
> - 学会使用 CSS 进行基本的网页样式设计
> - 能够使用 Flask 框架创建一个简单的网页应用
> - 理解路由和模板的概念

> **预计时长**  
> 1-2 小时

> **前置要求**  
> 完成模块 04（项目工具链）

---

## 浏览器是怎么工作的：请求与响应

### 一个日常的类比

当你用手机点外卖时：
1. 你打开外卖 App，选择菜品，下单 → **这是"请求"**
2. 餐厅收到订单，开始做菜 → **这是"服务器处理"**
3. 外卖员将做好的菜送到你手里 → **这是"响应"**
4. 你打开包装，看到菜品 → **这是"浏览器展示"**

**网页请求就是一样的原理**：

```
你输入网址 (如 https://www.google.com)
    ↓
浏览器向 Google 的服务器发送一个请求
    ↓
Google 的服务器处理这个请求，准备网页内容
    ↓
服务器把网页内容返回给你
    ↓
浏览器接收到内容，渲染（画）出漂亮的网页
    ↓
你看到网页！
```

### 具体发生了什么？

当你在浏览器地址栏输入 `https://www.example.com` 时：

1. **浏览器拼凑请求**：把你的需求（我要访问这个网址）包装成一个网络包
2. **经过网络传输**：这个包通过互联网来到 example.com 的服务器
3. **服务器处理**：服务器接到请求，比如："嗯，有人要访问主页"
4. **服务器回复**：服务器把网页的代码（HTML）、样式（CSS）、动画（JavaScript）等内容发回来
5. **浏览器渲染**：浏览器读取这些代码，把网页"画"出来，展示给你

---

## 什么是 localhost：在自己电脑上运行服务器

通常，网站的服务器在远方的某个数据中心。但当你开发网页时，**你的电脑就既是"顾客"也是"餐厅"**。

### localhost 的含义

- `localhost` 就是"自己的电脑"
- `127.0.0.1` 是 localhost 的 IP 地址（它们是一样的）
- `localhost:5000` 表示"自己电脑上，5000 这个端口（可以理解为'大门号码'）"

### 一个具体例子

当你在开发时，运行了一个 Flask 网页应用，它会告诉你：

```
 * Running on http://127.0.0.1:5000
```

这表示：
- 你的服务器在你的电脑上运行
- 你可以通过 `http://localhost:5000` 或 `http://127.0.0.1:5000` 访问它
- 在你的浏览器地址栏输入 `localhost:5000`，你就能看到自己写的网页

### 为什么是 5000？

5000 只是一个常用的端口号。你也可以用 3000、8000、9000 等其他号码。只要不和其他程序冲突就可以。

---

## HTML 基础：网页的"骨架"

HTML 是**超文本标记语言**（HyperText Markup Language）。它定义了网页的**结构**——哪里是标题，哪里是段落，哪里是图片。

### 基本结构

一个最简单的 HTML 文件看起来是这样：

```html
<html>
  <head>
    <title>我的第一个网页</title>
  </head>
  <body>
    <h1>欢迎来到我的网页！</h1>
    <p>这是一段文字。</p>
  </body>
</html>
```

让我们逐行解释：

- `<html>` ... `</html>`：整个网页的根容器，所有内容都在里面
- `<head>` ... `</head>`：网页的"头部"，用来放一些元信息（比如标题、样式等）。用户看不到 head 里的内容
- `<title>我的第一个网页</title>`：浏览器标签栏上显示的标题
- `<body>` ... `</body>`：网页的"身体"，用户能看到的所有内容都在这里
- `<h1>` ... `</h1>`：一级标题（Heading 1，最大的标题）
- `<p>` ... `</p>`：段落（paragraph）

> **💡 HTML 的标签是成对的**  
> 几乎所有 HTML 标签都是成对的：`<tag>` 是开启，`</tag>` 是关闭。内容就夹在中间。

### 常用标签

#### 标题

```html
<h1>一级标题（最大）</h1>
<h2>二级标题</h2>
<h3>三级标题</h3>
<!-- 还有 h4, h5, h6，越往后越小 -->
```

#### 段落与文本

```html
<p>这是一个段落。</p>

<b>加粗文本</b>  或  <strong>强调文本（也是加粗）</strong>

<i>斜体文本</i>  或  <em>强调文本（也是斜体）</em>

<br>  <!-- 换行 -->

<hr>  <!-- 水平线 -->
```

#### 列表

```html
<!-- 无序列表 -->
<ul>
  <li>第一项</li>
  <li>第二项</li>
  <li>第三项</li>
</ul>

<!-- 有序列表 -->
<ol>
  <li>第一步</li>
  <li>第二步</li>
  <li>第三步</li>
</ol>
```

#### 图片

```html
<img src="图片的路径或网址" alt="图片加载失败时显示的文字">
```

例如：

```html
<img src="photo.jpg" alt="我的照片">
<img src="https://example.com/image.png" alt="示例图片">
```

#### 链接

```html
<a href="https://www.google.com">点我访问 Google</a>
```

#### 容器（最常用）

```html
<div>
  这是一个容器，可以放任何内容。
  用来分组和组织内容。
</div>
```

### 一个完整的示例

```html
<!DOCTYPE html>
<html>
  <head>
    <title>我的自我介绍</title>
  </head>
  <body>
    <h1>嗨，我是张三</h1>
    
    <p>我是一名大学学生，对 AI 和编程感兴趣。</p>
    
    <h2>我的爱好</h2>
    <ul>
      <li>编程</li>
      <li>看电影</li>
      <li>打篮球</li>
    </ul>
    
    <h2>我的联系方式</h2>
    <p>邮箱：<a href="mailto:zhangsan@example.com">zhangsan@example.com</a></p>
    
    <img src="my-photo.jpg" alt="我的照片">
  </body>
</html>
```

---

## CSS 基础：网页的"装修"

HTML 是骨架，CSS 是装修。CSS（层叠样式表，Cascading Style Sheets）让网页看起来漂亮。

### 颜色和文字

```html
<p style="color: red;">这段文字是红色的</p>
<p style="color: #FF5733;">用十六进制代码指定颜色</p>
<p style="font-size: 24px;">字体大小</p>
<p style="font-weight: bold;">加粗</p>
```

### 尺寸

```html
<div style="width: 640px; height: 480px;">
  这个容器宽 640 像素，高 480 像素
</div>

<img src="photo.jpg" style="width: 200px; height: auto;">
```

### 边框

```html
<div style="border: 2px solid #333;">
  实心黑色边框，厚度 2 像素
</div>

<div style="border: 1px dashed blue;">
  虚线蓝色边框
</div>

<div style="border-radius: 10px; border: 1px solid gray;">
  圆角边框
</div>
```

### 背景

```html
<div style="background-color: #F0F0F0;">
  灰色背景
</div>

<div style="background-color: lightblue; padding: 20px;">
  浅蓝色背景，内边距（内部留白）20 像素
</div>
```

### 间距

```html
<!-- margin：外边距（距离其他元素的距离） -->
<div style="margin: 20px;">周围留 20 像素空间</div>

<!-- padding：内边距（内部留白） -->
<div style="padding: 15px; background-color: yellow;">
  内部留白 15 像素
</div>
```

### 使用 style 标签（更好的做法）

与其在每个元素上写 `style` 属性，不如在 `<head>` 里统一写 CSS：

```html
<!DOCTYPE html>
<html>
  <head>
    <title>使用 CSS 样式</title>
    <style>
      h1 {
        color: blue;
        font-size: 32px;
      }
      
      p {
        color: #333;
        line-height: 1.6;  /* 行间距 */
      }
      
      .highlight {
        background-color: yellow;
        padding: 5px;
      }
    </style>
  </head>
  <body>
    <h1>我的标题</h1>
    <p>这是普通段落。</p>
    <p class="highlight">这个段落有黄色高亮。</p>
  </body>
</html>
```

注意 `.highlight` 前面的点 `.` —— 这表示一个 CSS **类**（class）。你可以给多个元素添加同一个类，这样它们会有相同的样式。

---

## Flask 是什么：用 Python 创建网页

### 概念介绍

Flask 是一个 Python 框架，帮助你用 Python 代码快速搭建一个网页应用。

**类比**：Flask 就像一个"翻译官"。

- Python 代码 → Flask 翻译 → 浏览器能理解的网页
- 在你的电脑上，Flask 充当"服务器"的角色
- 浏览器充当"客户端"的角色

### 核心概念

#### 1. 路由（Route）

**路由**决定了：当用户访问某个网址时，应该返回什么内容。

例如：
- 用户访问 `http://localhost:5000/` → 返回首页
- 用户访问 `http://localhost:5000/about` → 返回关于页面
- 用户访问 `http://localhost:5000/user/123` → 返回用户 ID 123 的信息

#### 2. 模板（Template）

**模板**是 HTML 文件，可以和 Python 代码配合。这样你就可以：
- 从数据库读取数据
- 把数据填入 HTML
- 动态生成网页内容

Flask 使用 **Jinja2** 模板语言（简单地说，就是在 HTML 里插入 Python 代码）。

### Flask 的最简示例

让我们创建一个最简单的 Flask 网页应用：

```python
from flask import Flask

# 创建一个 Flask 应用
app = Flask(__name__)

# 定义一个路由
@app.route('/')
def hello():
    return '<h1>Hello World!</h1>'

# 运行应用
if __name__ == '__main__':
    app.run(debug=True)
```

**逐行解释**：

1. `from flask import Flask`：导入 Flask 框架
2. `app = Flask(__name__)`：创建一个 Flask 应用实例
3. `@app.route('/')`：装饰符，告诉 Flask："当用户访问 `/` 路由时，执行下面的函数"
4. `def hello():`：定义函数
5. `return '<h1>Hello World!</h1>'`：返回一个 HTML 字符串
6. `if __name__ == '__main__':`：只有直接运行这个文件时才执行下面的代码
7. `app.run(debug=True)`：启动 Flask 服务器，`debug=True` 表示开启调试模式（文件改动时自动重启）

### 运行这个应用

假设上面的代码保存在 `app.py`：

```bash
python3 app.py
```

你会看到：

```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

现在打开浏览器，访问 `http://localhost:5000`，你会看到：

```
Hello World!
```

恭喜！你的第一个 Flask 网页应用诞生了！

### 多个路由

一个应用通常有多个页面：

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return '<h1>首页</h1>'

@app.route('/about')
def about():
    return '<h1>关于我们</h1>'

@app.route('/user/<name>')
def greet_user(name):
    return f'<h1>你好，{name}！</h1>'

if __name__ == '__main__':
    app.run(debug=True)
```

现在你可以访问：
- `http://localhost:5000/` → 首页
- `http://localhost:5000/about` → 关于页面
- `http://localhost:5000/user/Alice` → "你好，Alice！"
- `http://localhost:5000/user/Bob` → "你好，Bob！"

在 `<name>` 处写的任何文字，都会被当作参数传给 `greet_user` 函数。

### 使用模板

用字符串返回 HTML 虽然可以，但当页面很长时会很麻烦。更好的做法是使用**模板文件**。

#### 第一步：创建文件夹结构

```
my-flask-app/
├── app.py
└── templates/
    └── index.html
```

#### 第二步：编写模板文件

`templates/index.html`：

```html
<!DOCTYPE html>
<html>
  <head>
    <title>我的网页</title>
  </head>
  <body>
    <h1>欢迎，{{ name }}！</h1>
    <p>{{ message }}</p>
  </body>
</html>
```

注意 `{{ name }}` 和 `{{ message }}` —— 这就是 Jinja2 的模板语法。这些变量会被 Python 传进来的值替换。

#### 第三步：修改 Flask 代码

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html', name='张三', message='欢迎来到我的网页！')

if __name__ == '__main__':
    app.run(debug=True)
```

`render_template` 函数的作用是：
- 加载 `templates/` 文件夹里的 `index.html`
- 把 `name='张三'` 和 `message='...'` 填进去
- 返回生成的 HTML

现在访问 `http://localhost:5000/`，你会看到：

```
欢迎，张三！
欢迎来到我的网页！
```

---

## 动手练习：创建你的个人网页

现在，让我们实际操作，创建一个显示你自己信息的 Flask 网页。

### 步骤 1：创建项目结构

```bash
mkdir my-personal-webpage
cd my-personal-webpage
python3 -m venv venv
source venv/bin/activate
```

### 步骤 2：安装 Flask

```bash
pip3 install Flask
```

### 步骤 3：创建 `app.py`

创建文件 `app.py`，内容如下：

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html',
                          name='你的名字',
                          major='你的专业',
                          hobbies=['爱好1', '爱好2', '爱好3'],
                          bio='你的自我介绍文字')

if __name__ == '__main__':
    app.run(debug=True)
```

### 步骤 4：创建 `templates` 文件夹和模板

首先创建文件夹：

```bash
mkdir templates
```

然后在 `templates/` 里创建 `index.html`：

```html
<!DOCTYPE html>
<html>
  <head>
    <title>{{ name }} 的个人主页</title>
    <style>
      body {
        font-family: 'Arial', sans-serif;
        max-width: 800px;
        margin: 50px auto;
        padding: 20px;
        background-color: #f5f5f5;
      }
      
      .container {
        background-color: white;
        padding: 30px;
        border-radius: 10px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      }
      
      h1 {
        color: #333;
        text-align: center;
      }
      
      .info {
        background-color: #e8f4f8;
        padding: 15px;
        border-radius: 5px;
        margin: 20px 0;
      }
      
      .hobbies {
        list-style: none;
        padding: 0;
      }
      
      .hobbies li {
        background-color: #fff9e6;
        margin: 10px 0;
        padding: 10px;
        border-left: 4px solid #ffc107;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>欢迎来到 {{ name }} 的个人主页！</h1>
      
      <div class="info">
        <p><strong>专业：</strong> {{ major }}</p>
        <p><strong>自我介绍：</strong></p>
        <p>{{ bio }}</p>
      </div>
      
      <h2>我的爱好</h2>
      <ul class="hobbies">
        {% for hobby in hobbies %}
          <li>{{ hobby }}</li>
        {% endfor %}
      </ul>
    </div>
  </body>
</html>
```

注意 `{% for hobby in hobbies %} ... {% endfor %}` —— 这是 Jinja2 的 **for 循环**，会自动遍历列表中的每一项。

### 步骤 5：运行应用

```bash
python3 app.py
```

打开浏览器，访问 `http://localhost:5000`，你应该看到一个漂亮的个人主页！

### 步骤 6：自定义内容

现在，修改 `app.py` 中的 `name`、`major`、`hobbies` 和 `bio`，改成你真实的信息。刷新浏览器，网页会自动更新（因为开启了 debug 模式）。

### 恭喜！

你已经创建了一个真正的 Python 网页应用！这是 Web 开发的第一步。

---

## 常见问题解答

### Q1：访问 localhost:5000 时出现"连接被拒绝"

**答**：确保你的 Flask 应用正在运行。检查终端是否看到 "Running on ..." 的信息。如果没有，运行 `python3 app.py`。

### Q2：修改代码后网页没有更新

**答**：确保你启动 Flask 时使用了 `debug=True`。这样 Flask 会自动监听文件变化并重启。有时你可能需要手动刷新浏览器（按 Cmd+R）。

### Q3：模板文件找不到（TemplateNotFound 错误）

**答**：确保：
1. 有一个 `templates` 文件夹
2. 文件夹和 `app.py` 在同一目录
3. 文件夹名字必须是 `templates`（小写）

### Q4：如何停止 Flask 服务器？

**答**：在运行 Flask 的终端里，按 `Ctrl+C`（Mac 上有时是 `Control+C`）即可停止。

### Q5：多个 Flask 应用能同时运行吗？

**答**：可以，但要用不同的端口号。例如：

```python
app.run(debug=True, port=5000)   # 一个应用用 5000
# 另一个应用用：
app.run(debug=True, port=5001)   # 用 5001
```

---

<!-- 补充区开始 -->

## 讲师补充内容

（讲师可在此处补充更多的 Web 开发案例、常见错误调试方法，或与后续模块的衔接点）

<!-- 补充区结束 -->

---

## 下一模块

**[模块 06：AI 与人脸识别原理](06-AI与人脸识别原理.md)**

现在你已经掌握了 Web 开发的基础。在下一个模块，我们将进入激动人心的 AI 领域，学习人脸识别的原理，然后把它集成到网页应用中！
