# 模块 03：Python 编程入门

> **学习目标**  
> 掌握 Python 编程的基础知识，包括变量、数据类型、函数、条件判断、循环和列表等概念。学完这个模块后，你就能看懂人脸识别项目 app.py 的基本结构了。

> **预计时长**  
> 2-3 小时

> **前置要求**  
> 完成模块 02：搭建开发环境

---

## 写你的第一个 Python 程序

### Hello World

在编程的世界里，学习任何语言的第一个程序通常是 "Hello World"（你好世界）。这是一个传统，象征着你开始了编程的旅程。

打开 VSCode，在项目文件夹中创建一个新文件，命名为 `hello.py`。

在文件中输入：

```python
print("Hello World!")
```

按 `⌘ + S` 保存。然后在 VSCode 的终端中运行：

```bash
python3 hello.py
```

你应该会看到输出：

```
Hello World!
```

恭喜！你已经写出了第一个 Python 程序。

### 理解 print() 函数

`print()` 是 Python 内置的函数。**函数** 是一个有名字的"操作步骤"，就像一个黑匣子，你给它输入（我们叫"参数"），它就执行相应的操作。

在这个例子中，`print()` 的作用是把你给它的内容打印到屏幕上。`"Hello World!"` 就是我们给 `print()` 的输入。

---

## 变量与数据类型

### 什么是变量？

变量就像一个贴了标签的盒子。你可以在盒子里放东西（数据），盒子上有一个标签（变量名），这样你就能随时从盒子里取出这个数据来用。

### 创建和使用变量

创建一个新文件 `variables.py`：

```python
# 变量赋值
name = "Alice"
age = 20
height = 1.75
is_student = True

# 使用变量
print(name)
print(age)
print(height)
print(is_student)
```

运行这个文件：

```bash
python3 variables.py
```

输出：

```
Alice
20
1.75
True
```

在第一行，`name = "Alice"` 中，`=` 不是数学意义的"等于"，而是"赋值"操作。我们把字符串 `"Alice"` 赋给变量 `name`。

### Python 的主要数据类型

在 Python 中，数据有不同的"类型"：

#### 字符串（String）

文字内容，用引号（单引号或双引号）括起来：

```python
greeting = "Hello"
name = 'Bob'
message = "Python is fun!"
```

#### 整数（Integer）

没有小数点的数字：

```python
age = 25
count = 100
temperature = -5
```

#### 浮点数（Float）

带小数点的数字，用来表示更精确的数值：

```python
height = 1.75
pi = 3.14159
weight = 65.5
```

#### 布尔值（Boolean）

只有两个值：`True`（真）或 `False`（假）。布尔值在条件判断中很重要：

```python
is_active = True
is_empty = False
```

### 检查变量的数据类型

Python 内置了 `type()` 函数，可以查看一个变量的数据类型：

创建 `check_types.py`：

```python
name = "Alice"
age = 20
height = 1.75
is_student = True

print(type(name))       # <class 'str'>
print(type(age))        # <class 'int'>
print(type(height))     # <class 'float'>
print(type(is_student)) # <class 'bool'>
```

运行：

```bash
python3 check_types.py
```

输出：

```
<class 'str'>
<class 'int'>
<class 'float'>
<class 'bool'>
```

### 小练习 1：变量和数据类型

创建文件 `exercise1.py`，定义以下变量并打印它们：
- 你的名字（字符串）
- 你的年龄（整数）
- 你的身高（浮点数）
- 你是否在读大学（布尔值）

然后用 `type()` 检查每个变量的类型。

---

## 函数

### 什么是函数？

函数是一个有名字的"操作步骤"或"处理流程"。就像一个烹饪食谱，你给定食材（参数），按照步骤操作，最后得到结果。

函数让我们能够：
- 重用代码（不用重复写同样的代码）
- 让代码更清晰（给一段代码起一个有意义的名字）
- 隐藏复杂细节（只需知道输入和输出）

### 调用内置函数

Python 已经有很多现成的函数，我们叫它们"内置函数"。

#### print() 函数

我们已经用过了，它把内容打印到屏幕上。

#### len() 函数

计算字符串的长度（字符个数）：

```python
text = "Hello"
length = len(text)
print(length)  # 输出 5
```

#### range() 函数

生成一个数字序列。这在循环中经常用到：

```python
# range(5) 生成 0, 1, 2, 3, 4
for i in range(5):
    print(i)
```

### 定义自己的函数

当内置函数不够时，我们可以定义自己的函数。

使用 `def` 关键字定义函数：

```python
def greet(name):
    """问候函数"""
    message = f"Hello, {name}!"
    return message

# 调用函数
result = greet("Alice")
print(result)  # 输出：Hello, Alice!
```

让我们分解这个例子：

- `def`：定义函数的关键字
- `greet`：函数名
- `name`：函数的参数（输入）
- `return`：返回值（输出）
- 函数中的代码会缩进（4个空格或一个 Tab）

三引号 `"""..."""` 是函数的说明文档，可选但推荐写上。

### 函数的参数和返回值

创建 `functions.py`：

```python
# 没有参数，没有返回值
def say_hello():
    print("Hello!")

say_hello()  # 输出：Hello!

# 有参数，有返回值
def add(a, b):
    """计算两个数的和"""
    result = a + b
    return result

sum_result = add(3, 5)
print(sum_result)  # 输出：8

# 多个返回值
def get_user_info(name):
    """返回用户信息"""
    age = 20
    city = "Beijing"
    return name, age, city

name, age, city = get_user_info("Bob")
print(f"{name} is {age} years old, from {city}")
# 输出：Bob is 20 years old, from Beijing
```

### 字符串格式化（f-string）

在上面的例子中，我们用了 `f"Hello, {name}!"` 这样的字符串。这叫做 **f-string**（格式化字符串）。它让我们能在字符串中直接插入变量的值。

```python
name = "Charlie"
age = 21
greeting = f"My name is {name}, and I am {age} years old."
print(greeting)
# 输出：My name is Charlie, and I am 21 years old.
```

### 小练习 2：定义函数

创建文件 `exercise2.py`，定义以下函数：

1. `calculate_bmi(weight, height)`：计算 BMI（体重指数）
   - 公式：BMI = 体重(kg) / 身高(m)^2
   - 返回计算结果

2. `fahrenheit_to_celsius(f)`：华氏温度转摄氏温度
   - 公式：C = (F - 32) * 5/9
   - 返回转换结果

然后调用这两个函数，打印结果。

---

## 导入模块

### 什么是模块？

模块是别人已经写好的代码集合，打包成一个文件，可以被你直接使用。想象一下，如果你要搭建一个房子，不用从砖块、钉子、木材开始自己制造，而是购买现成的门、窗、地板来组装，这样就快多了。

模块就像这些现成的零件。

### 导入模块

使用 `import` 语句导入模块：

```python
import os
import sys
```

导入后，就可以访问模块中的函数和变量。

### 常用模块示例

创建 `modules.py`：

```python
import os

# os 模块提供了与操作系统交互的函数
current_dir = os.getcwd()  # 获取当前工作目录
print(f"Current directory: {current_dir}")

# 列出当前目录的文件
files = os.listdir(current_dir)
print(f"Files: {files}")
```

还有一种导入方式，叫做"从模块中导入特定的函数"：

```python
from os import getcwd

# 现在可以直接使用 getcwd()，不用加 os. 前缀
current_dir = getcwd()
print(current_dir)
```

我们的人脸识别项目会使用很多模块，比如 `cv2`（OpenCV，用于处理图像）、`numpy`（用于数学计算）等。

---

## 条件判断（if/elif/else）

### 为什么需要条件判断？

在实际程序中，我们经常需要根据不同的情况做出不同的决定。比如：
- 如果分数大于 90，就是"优秀"
- 如果分数在 80-89，就是"良好"
- 否则就是"需要改进"

这就是条件判断。

### if 语句

创建 `conditions.py`：

```python
age = 20

if age >= 18:
    print("You are an adult.")
else:
    print("You are a minor.")
```

运行：

```bash
python3 conditions.py
```

输出：

```
You are an adult.
```

### if/elif/else 语句

当有多个条件时，使用 `elif`（else if 的缩写）：

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(f"Your grade is {grade}")  # 输出：Your grade is B
```

### 比较操作符

条件判断中常用的操作符：

| 操作符 | 含义 | 例子 |
|--------|------|------|
| `==` | 等于 | `x == 5` |
| `!=` | 不等于 | `x != 5` |
| `>` | 大于 | `x > 5` |
| `<` | 小于 | `x < 5` |
| `>=` | 大于等于 | `x >= 5` |
| `<=` | 小于等于 | `x <= 5` |

### 逻辑操作符

结合多个条件：

```python
age = 25
income = 50000

if age >= 18 and income >= 40000:
    print("You can apply for a loan.")

# 'and' 表示"并且"，两个条件都要满足

if age < 18 or is_student:
    print("You are a student or minor.")

# 'or' 表示"或者"，至少一个条件满足

if not is_active:
    print("This account is inactive.")

# 'not' 表示"非"，反转条件的真假
```

### 小练习 3：条件判断

创建文件 `exercise3.py`，写一个程序：

1. 输入一个整数（年份）
2. 判断这一年是否是闰年
   - 闰年的规则：4 的倍数是闰年，但 100 的倍数不是，除非也是 400 的倍数
   - 例如：2020 是闰年，1900 不是，2000 是

提示：可以使用 `input()` 函数获取用户输入，然后用 `int()` 转换为整数。

```python
year = int(input("Enter a year: "))
```

---

## 循环（for 和 while）

### 为什么需要循环？

有时我们需要重复执行相同的代码多次。比如，打印 1 到 100，如果一个一个写，会很麻烦。循环就是为了解决这个问题。

### for 循环

`for` 循环用来遍历（逐个访问）序列中的每个元素。

创建 `loops.py`：

```python
# 遍历列表
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)

# 输出：
# apple
# banana
# cherry
```

### range() 函数与 for 循环

当你需要循环一定次数时，使用 `range()`：

```python
# 打印 0 到 4
for i in range(5):
    print(i)

# 输出：0, 1, 2, 3, 4

# 打印 1 到 5（从 1 开始，到 5 结束）
for i in range(1, 6):
    print(i)

# 输出：1, 2, 3, 4, 5

# 打印 0 到 10，步长为 2（每次增加 2）
for i in range(0, 11, 2):
    print(i)

# 输出：0, 2, 4, 6, 8, 10
```

### while 循环

`while` 循环在条件为真时重复执行，直到条件变为假：

```python
count = 0

while count < 5:
    print(f"Count is {count}")
    count = count + 1  # 或者 count += 1

# 输出：
# Count is 0
# Count is 1
# Count is 2
# Count is 3
# Count is 4
```

**注意**：使用 `while` 循环时要小心"无限循环"。确保循环的条件最终会变为假，否则程序会一直运行下去。

### break 和 continue

有时我们想在循环中途停止或跳过某些迭代：

```python
# break：停止循环
for i in range(10):
    if i == 5:
        break  # 当 i 等于 5 时停止循环
    print(i)

# 输出：0, 1, 2, 3, 4

# continue：跳过当前迭代
for i in range(5):
    if i == 2:
        continue  # 跳过 i 等于 2 的这一次
    print(i)

# 输出：0, 1, 3, 4
```

### 小练习 4：循环

创建文件 `exercise4.py`，完成以下任务：

1. 用 `for` 循环计算 1 到 100 的和
2. 用 `while` 循环打印乘法表（比如 5 的乘法表：5x1=5, 5x2=10, ..., 5x9=45）
3. 用 `for` 循环和 `range()`，打印所有 1 到 100 之间的偶数

---

## 列表和字典

### 列表（List）

列表是一个**有序集合**，可以存储多个元素（可以是不同类型）。

创建 `data_structures.py`：

```python
# 创建列表
numbers = [1, 2, 3, 4, 5]
names = ["Alice", "Bob", "Charlie"]
mixed = [1, "two", 3.0, True]

# 访问列表元素（索引从 0 开始）
print(names[0])  # 输出：Alice
print(names[1])  # 输出：Bob

# 列表的长度
print(len(names))  # 输出：3

# 添加元素
names.append("David")
print(names)  # 输出：['Alice', 'Bob', 'Charlie', 'David']

# 删除元素
names.remove("Bob")
print(names)  # 输出：['Alice', 'Charlie', 'David']

# 遍历列表
for name in names:
    print(name)
```

### 字典（Dictionary）

字典是一个**键值对集合**。它由"键"和"值"组成，你可以通过键快速找到对应的值。想象一下一本电话簿，每个人的名字（键）对应一个电话号码（值）。

```python
# 创建字典
person = {
    "name": "Alice",
    "age": 20,
    "city": "Beijing"
}

# 访问字典元素
print(person["name"])  # 输出：Alice
print(person["age"])   # 输出：20

# 添加新键值对
person["email"] = "alice@example.com"

# 删除键值对
del person["city"]

# 遍历字典
for key in person:
    print(f"{key}: {person[key]}")
```

在人脸识别项目中，我们会经常使用字典来存储人脸数据（比如一个人的多张脸部特征）。

### 小练习 5：列表和字典

创建文件 `exercise5.py`：

1. 创建一个列表，包含 5 个同学的名字
2. 打印列表的长度和第一个同学的名字
3. 添加一个新同学，删除一个同学
4. 创建一个字典，存储你的个人信息（姓名、年龄、城市、邮箱等）
5. 修改字典中的某个值（比如更新年龄）

---

## 读懂别人代码的能力

在人脸识别项目中，你需要读懂别人写的代码（比如 app.py）。这需要一些技巧。

### 注释（Comment）

注释是代码中的说明文字，Python 执行程序时会忽略注释。注释用 `#` 开头：

```python
# 这是一行注释
x = 5  # 这也是一行注释

# 计算两个数的和
def add(a, b):
    """这是函数说明（多行注释用三引号）"""
    return a + b
```

好的注释能帮助别人（以及未来的你自己）理解代码。

### 缩进的重要性

在 Python 中，缩进不仅是为了美观，而是**语法的一部分**。缩进用来表示代码块的范围：

```python
if age >= 18:  # if 后面
    print("Adult")  # 这一行缩进了，表示它在 if 语句内
    print("Age is", age)  # 同样缩进，也在 if 语句内

print("Done")  # 没有缩进，所以它在 if 外，总会执行
```

### 命名规范

好的变量名能让代码更容易理解：

```python
# 不好的命名
x = 20
y = 100

# 好的命名
user_age = 20
user_income = 100
```

在 Python 中，通常用小写字母和下划线（如 `user_name`），而不用驼峰式（如 `userName`）。

### 如何读懂一段陌生代码

当你看到一段陌生的代码时，按这个步骤：

1. **先看变量名和注释**，了解代码的大意
2. **从上到下读一遍**，找出主要的逻辑流程
3. **找出函数**，理解每个函数做什么
4. **如果有不懂的地方，Google 或问**（这完全正常）
5. **在脑子里"执行"一遍代码**，跟踪变量的值如何变化

示例：理解一段陌生代码

```python
def count_vowels(text):
    """计算字符串中的元音个数"""
    vowels = "aeiouAEIOU"
    count = 0
    for char in text:
        if char in vowels:
            count += 1
    return count

result = count_vowels("Hello World")
print(result)  # 输出：3（e, o, o）
```

读这段代码：
- 函数名是 `count_vowels`，说明它是计算元音
- 注释说明了它的作用
- 第一行定义了什么是元音
- 然后逐个遍历字符，检查是否是元音
- 最后返回计数结果

---

## 现在你可以读懂 app.py 了

经过这个模块的学习，你已经掌握了：

✓ 变量和数据类型  
✓ 函数的定义和调用  
✓ 模块的导入  
✓ 条件判断  
✓ 循环  
✓ 列表和字典  
✓ 读代码的方法  

这些是 Python 编程的"核心语法"。人脸识别项目的 app.py 就是用这些基本概念构建的。虽然它可能还涉及一些高级概念（比如图像处理、深度学习模型），但核心逻辑是你现在完全能理解的。

---

## 综合练习

创建文件 `comprehensive_exercise.py`，写一个小程序，要求使用本模块学到的所有概念：

程序目标：管理一个学生成绩系统

要求：
1. 创建一个列表，包含至少 3 个学生的信息（每个学生用字典表示，包含姓名、语文、数学、英语成绩）
2. 定义一个函数 `calculate_average(scores)`，计算平均成绩
3. 定义一个函数 `get_grade(score)`，根据平均成绩返回等级（A/B/C/D/F）
4. 用循环遍历每个学生，计算他们的平均成绩和等级，打印出来
5. 找出成绩最好的学生

示例输出：

```
Alice - Average: 85.0 - Grade: B
Bob - Average: 92.3 - Grade: A
Charlie - Average: 78.5 - Grade: C

Best student: Bob with average 92.3
```

---

<!-- 补充区开始 -->

## 讲师补充区

在实际教学中，你可能想补充或调整：

- 更多关于字符串方法的内容（`.split()`, `.join()`, `.lower()` 等）——如果学生代码中用到了
- 异常处理（try/except）——当需要处理错误时
- 文件操作（读写文件）——如果涉及数据保存
- 列表推导式（List Comprehension）——更高级的列表操作
- 类和对象（Object-Oriented Programming）——更复杂的代码结构
- 调试技巧（使用 print 或 debugger）——帮学生排查错误
- 第三方库的使用（比如 numpy, cv2）——在实际项目中需要

根据学生的反馈和问题，灵活调整教学深度。

<!-- 补充区结束 -->

---

## 下一步

恭喜完成模块 03！现在你已经掌握了 Python 编程的基础，可以理解简单的程序代码了。

在下一个模块中，我们会开始接触**项目工具链**——你将学会如何安装项目依赖、运行现成的代码，为后续的深度学习和 YOLO 模型学习做准备。

**下一模块**：[模块 04：项目工具链](04-项目工具链.md)
