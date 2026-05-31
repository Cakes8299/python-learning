# Python 入门教程

> 适合有SQL基础的学习者，目标：一个月学会Python，找测试实习

---

## 目录

1. [第一章：Python基础语法](#第一章python基础语法)
2. [第二章：条件判断](#第二章条件判断)
3. [第三章：循环](#第三章循环)
4. [第四章：数据结构](#第四章数据结构)
5. [第五章：字符串处理](#第五章字符串处理)
6. [第六章：函数](#第六章函数)
7. [第七章：文件操作](#第七章文件操作)
8. [第八章：异常处理](#第八章异常处理)
9. [第九章：Python操作数据库](#第九章python操作数据库)
10. [第十章：pandas数据处理](#第十章pandas数据处理)

---

## 第一章：Python基础语法

### 1.1 第一个程序

```python
print("Hello, World!")
```

**输出：**
```
Hello, World!
```

### 1.2 变量和数据类型

Python不需要声明变量类型，直接赋值即可。

```python
# 整数
age = 20

# 浮点数
height = 175.5

# 字符串
name = "张三"

# 布尔值
is_student = True

# 打印变量
print(age)
print(name)
```

**输出：**
```
20
张三
```

### 1.3 查看数据类型

```python
age = 20
height = 175.5
name = "张三"
is_student = True

print(type(age))        # <class 'int'>
print(type(height))     # <class 'float'>
print(type(name))       # <class 'str'>
print(type(is_student)) # <class 'bool'>
```

### 1.4 输入输出

```python
# 输入
name = input("请输入你的名字：")
print("你好，" + name)

# 输入数字需要转换类型
age = int(input("请输入你的年龄："))
print("明年你" + str(age + 1) + "岁")
```

**运行示例：**
```
请输入你的名字：小明
你好，小明
请输入你的年龄：20
明年你21岁
```

### 1.5 类型转换

```python
# 字符串转整数
num_str = "123"
num_int = int(num_str)

# 整数转字符串
age = 20
age_str = str(age)

# 字符串转浮点数
price_str = "9.99"
price = float(price_str)
```

### 练习1

1. 定义三个变量：姓名、年龄、身高，然后打印出来
2. 从键盘输入两个数字，计算它们的和并打印

### 练习1答案

```python
# 第1题
name = "李四"
age = 21
height = 170.5
print("姓名：", name)
print("年龄：", age)
print("身高：", height)

# 第2题
num1 = int(input("请输入第一个数字："))
num2 = int(input("请输入第二个数字："))
result = num1 + num2
print("两数之和：", result)
```

---

## 第二章：条件判断

### 2.1 if 语句

```python
age = 18

if age >= 18:
    print("你已成年")
```

**输出：**
```
你已成年
```

### 2.2 if-else 语句

```python
age = 16

if age >= 18:
    print("你已成年")
else:
    print("你还未成年")
```

**输出：**
```
你还未成年
```

### 2.3 if-elif-else 语句

```python
score = 85

if score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

**输出：**
```
良好
```

### 2.4 嵌套条件

```python
age = 20
has_id = True

if age >= 18:
    if has_id:
        print("可以进入")
    else:
        print("请出示身份证")
else:
    print("未成年人禁止进入")
```

**输出：**
```
可以进入
```

### 2.5 逻辑运算符

```python
age = 25
income = 8000

# and：两个条件都满足
if age >= 18 and income >= 5000:
    print("符合申请条件")

# or：满足一个即可
if age < 18 or income < 3000:
    print("不符合申请条件")

# not：取反
is_student = False
if not is_student:
    print("你不是学生")
```

### 2.6 比较运算符

```python
a = 10
b = 20

print(a == b)   # False，等于
print(a != b)   # True，不等于
print(a > b)    # False，大于
print(a < b)    # True，小于
print(a >= b)   # False，大于等于
print(a <= b)   # True，小于等于
```

### 练习2

1. 输入一个成绩，判断等级（90以上优秀，80以上良好，60以上及格，其他不及格）
2. 输入年份，判断是否是闰年（能被4整除但不能被100整除，或者能被400整除）

### 练习2答案

```python
# 第1题
score = int(input("请输入成绩："))
if score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 60:
    print("及格")
else:
    print("不及格")

# 第2题
year = int(input("请输入年份："))
if (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0):
    print(f"{year}年是闰年")
else:
    print(f"{year}年不是闰年")
```

---

## 第三章：循环

### 3.1 for 循环

```python
# 遍历列表
fruits = ["苹果", "香蕉", "橙子"]
for fruit in fruits:
    print(fruit)
```

**输出：**
```
苹果
香蕉
橙子
```

### 3.2 range() 函数

```python
# 生成0-4的数字
for i in range(5):
    print(i)

# 生成1-10的数字
for i in range(1, 11):
    print(i)

# 步长为2
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8
```

### 3.3 while 循环

```python
# 1到10的和
sum = 0
i = 1
while i <= 10:
    sum += i
    i += 1
print(f"1到10的和是：{sum}")
```

**输出：**
```
1到10的和是：55
```

### 3.4 break 和 continue

```python
# break：跳出循环
for i in range(10):
    if i == 5:
        break
    print(i)  # 输出 0, 1, 2, 3, 4

# continue：跳过本次循环
for i in range(10):
    if i % 2 == 0:
        continue
    print(i)  # 输出 1, 3, 5, 7, 9
```

### 3.5 嵌套循环

```python
# 九九乘法表
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i*j}", end="\t")
    print()  # 换行
```

**输出：**
```
1×1=1
1×2=2	2×2=4
1×3=3	2×3=6	3×3=9
1×4=4	2×4=8	3×4=12	4×4=16
...
```

### 练习3

1. 计算1到100之间所有偶数的和
2. 打印三角形星号（如下）
   ```
   *
   **
   ***
   ****
   *****
   ```

### 练习3答案

```python
# 第1题
sum = 0
for i in range(2, 101, 2):
    sum += i
print(f"1到100偶数和：{sum}")

# 第2题
for i in range(1, 6):
    print("*" * i)
```

---

## 第四章：数据结构

### 4.1 列表（List）

列表是有序的可变集合。

```python
# 创建列表
fruits = ["苹果", "香蕉", "橙子"]
numbers = [1, 2, 3, 4, 5]
mixed = [1, "hello", True, 3.14]

# 访问元素
print(fruits[0])      # 苹果
print(fruits[-1])     # 橙子（最后一个）

# 切片
print(fruits[0:2])    # ['苹果', '香蕉']
```

### 4.2 列表常用方法

```python
fruits = ["苹果", "香蕉", "橙子"]

# 添加元素
fruits.append("葡萄")      # 末尾添加
fruits.insert(1, "西瓜")   # 指定位置添加

# 删除元素
fruits.remove("香蕉")      # 删除指定元素
fruits.pop()               # 删除最后一个
fruits.pop(0)              # 删除指定位置

# 其他方法
print(len(fruits))         # 列表长度
print(fruits.count("苹果")) # 统计出现次数
fruits.sort()              # 排序
fruits.reverse()           # 反转
```

### 4.3 列表推导式

```python
# 传统方式
squares = []
for i in range(1, 6):
    squares.append(i ** 2)

# 列表推导式
squares = [i ** 2 for i in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# 带条件的列表推导式
even_numbers = [i for i in range(1, 11) if i % 2 == 0]
print(even_numbers)  # [2, 4, 6, 8, 10]
```

### 4.4 字典（Dictionary）

字典是键值对的集合。

```python
# 创建字典
student = {
    "name": "张三",
    "age": 20,
    "score": 85
}

# 访问值
print(student["name"])        # 张三
print(student.get("age"))    # 20
print(student.get("gender", "未知"))  # 未知（默认值）

# 修改/添加
student["age"] = 21           # 修改
student["gender"] = "男"      # 添加

# 删除
del student["score"]
```

### 4.5 字典常用方法

```python
student = {"name": "张三", "age": 20, "score": 85}

# 获取所有键、值、键值对
print(student.keys())    # dict_keys(['name', 'age', 'score'])
print(student.values())  # dict_values(['张三', 20, 85])
print(student.items())   # dict_items([('name', '张三'), ('age', 20), ('score', 85)])

# 遍历字典
for key, value in student.items():
    print(f"{key}: {value}")
```

### 4.6 元组（Tuple）

元组是不可变的列表。

```python
# 创建元组
coordinates = (10, 20)
colors = ("红", "绿", "蓝")

# 访问元素
print(colors[0])    # 红
print(colors[-1])   # 蓝

# 元组不能修改
# colors[0] = "黄"  # 报错！
```

### 4.7 集合（Set）

集合是无序且不重复的集合。

```python
# 创建集合
numbers = {1, 2, 3, 4, 5, 5, 5}
print(numbers)  # {1, 2, 3, 4, 5}，自动去重

# 添加和删除
numbers.add(6)
numbers.remove(3)

# 集合运算
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}
print(set1 & set2)  # 交集 {3, 4}
print(set1 | set2)  # 并集 {1, 2, 3, 4, 5, 6}
print(set1 - set2)  # 差集 {1, 2}
```

### 练习4

1. 创建一个学生成绩列表，计算平均分
2. 创建一个字典存储学生信息，然后遍历打印
3. 用列表推导式生成1-20中所有能被3整除的数

### 练习4答案

```python
# 第1题
scores = [85, 92, 78, 90, 88]
average = sum(scores) / len(scores)
print(f"平均分：{average}")

# 第2题
student = {
    "name": "李四",
    "age": 21,
    "major": "计算机",
    "score": 92
}
for key, value in student.items():
    print(f"{key}: {value}")

# 第3题
numbers = [i for i in range(1, 21) if i % 3 == 0]
print(numbers)  # [3, 6, 9, 12, 15, 18]
```

---

## 第五章：字符串处理

### 5.1 字符串基本操作

```python
# 创建字符串
s1 = "Hello"
s2 = 'World'
s3 = """多行
字符串"""

# 字符串拼接
s = s1 + " " + s2
print(s)  # Hello World

# 字符串重复
print("=" * 20)  # ====================
```

### 5.2 字符串格式化

```python
name = "张三"
age = 20
score = 85.5

# f-string（推荐）
print(f"姓名：{name}，年龄：{age}，成绩：{score}")

# format方法
print("姓名：{}，年龄：{}，成绩：{}".format(name, age, score))

# 格式化数字
price = 9.5
print(f"价格：{price:.2f}元")  # 价格：9.50元
```

### 5.3 字符串常用方法

```python
s = "  Hello, World!  "

# 大小写转换
print(s.upper())        #   HELLO, WORLD!
print(s.lower())        #   hello, world!
print(s.title())        #   Hello, World!

# 去除空白
print(s.strip())        # Hello, World!
print(s.lstrip())       # Hello, World!
print(s.rstrip())       #   Hello, World!

# 查找和替换
print(s.find("World"))  # 9（位置）
print(s.replace("World", "Python"))  #   Hello, Python!

# 分割和连接
s = "apple,banana,orange"
fruits = s.split(",")
print(fruits)  # ['apple', 'banana', 'orange']

joined = "-".join(fruits)
print(joined)  # apple-banana-orange
```

### 5.4 字符串判断

```python
s = "Hello123"

print(s.isdigit())      # False，是否全是数字
print(s.isalpha())      # False，是否全是字母
print(s.isalnum())      # True，是否是字母或数字
print(s.startswith("He"))  # True，是否以He开头
print(s.endswith("123"))   # True，是否以123结尾
```

### 5.5 切片操作

```python
s = "Hello, World!"

print(s[0])       # H
print(s[-1])      # !
print(s[0:5])     # Hello
print(s[7:])      # World!
print(s[:5])      # Hello
print(s[::2])     # Hlo ol!（步长为2）
print(s[::-1])    # !dlroW ,olleH（反转）
```

### 练习5

1. 输入一个字符串，统计其中大写字母、小写字母、数字的个数
2. 输入一个字符串，将其反转后输出
3. 输入一个英文句子，将每个单词的首字母大写

### 练习5答案

```python
# 第1题
s = input("请输入字符串：")
upper_count = 0
lower_count = 0
digit_count = 0

for char in s:
    if char.isupper():
        upper_count += 1
    elif char.islower():
        lower_count += 1
    elif char.isdigit():
        digit_count += 1

print(f"大写：{upper_count}，小写：{lower_count}，数字：{digit_count}")

# 第2题
s = input("请输入字符串：")
print(s[::-1])

# 第3题
s = input("请输入英文句子：")
print(s.title())
```

---

## 第六章：函数

### 6.1 定义和调用函数

```python
# 定义函数
def greet(name):
    print(f"你好，{name}！")

# 调用函数
greet("张三")  # 你好，张三！
greet("李四")  # 你好，李四！
```

### 6.2 函数参数

```python
# 位置参数
def add(a, b):
    return a + b

result = add(3, 5)
print(result)  # 8

# 默认参数
def greet(name, greeting="你好"):
    print(f"{greeting}，{name}！")

greet("张三")           # 你好，张三！
greet("张三", "早上好")  # 早上好，张三！

# 关键字参数
def student_info(name, age, score):
    print(f"姓名：{name}，年龄：{age}，成绩：{score}")

student_info(score=85, name="张三", age=20)
```

### 6.3 返回值

```python
# 返回单个值
def square(n):
    return n ** 2

result = square(5)
print(result)  # 25

# 返回多个值
def calc(a, b):
    return a + b, a - b, a * b

sum_result, diff_result, product = calc(10, 3)
print(f"和：{sum_result}，差：{diff_result}，积：{product}")
```

### 6.4 可变参数

```python
# *args：接收任意数量的位置参数
def total(*args):
    return sum(args)

print(total(1, 2, 3))       # 6
print(total(1, 2, 3, 4, 5)) # 15

# **kwargs：接收任意数量的关键字参数
def print_info(**kwargs):
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="张三", age=20, score=85)
```

### 6.5 匿名函数

```python
# 普通函数
def square(n):
    return n ** 2

# 匿名函数
square = lambda n: n ** 2
print(square(5))  # 25

# 常用场景
numbers = [3, 1, 4, 1, 5, 9, 2, 6]
sorted_numbers = sorted(numbers)
print(sorted_numbers)  # [1, 1, 2, 3, 4, 5, 6, 9]

# 按绝对值排序
numbers = [-5, 3, -1, 4, -2]
sorted_numbers = sorted(numbers, key=lambda x: abs(x))
print(sorted_numbers)  # [-1, -2, 3, 4, -5]
```

### 6.6 变量作用域

```python
# 全局变量
x = 10

def foo():
    # 局部变量
    y = 20
    print(x)  # 可以访问全局变量
    print(y)

foo()
# print(y)  # 报错！不能访问局部变量

# 修改全局变量
count = 0

def increment():
    global count
    count += 1

increment()
print(count)  # 1
```

### 练习6

1. 写一个函数，判断一个数是否是素数
2. 写一个函数，接收任意数量的数字，返回最大值和最小值
3. 写一个函数，将摄氏温度转换为华氏温度

### 练习6答案

```python
# 第1题
def is_prime(n):
    if n < 2:
        return False
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False
    return True

print(is_prime(7))   # True
print(is_prime(10))  # False

# 第2题
def find_max_min(*args):
    return max(args), min(args)

maximum, minimum = find_max_min(3, 1, 4, 1, 5, 9, 2, 6)
print(f"最大值：{maximum}，最小值：{minimum}")

# 第3题
def celsius_to_fahrenheit(celsius):
    return celsius * 9/5 + 32

print(f"100°C = {celsius_to_fahrenheit(100)}°F")  # 100°C = 212.0°F
```

---

## 第七章：文件操作

### 7.1 读写文本文件

```python
# 写入文件
with open("test.txt", "w", encoding="utf-8") as f:
    f.write("第一行\n")
    f.write("第二行\n")
    f.write("第三行\n")

# 读取整个文件
with open("test.txt", "r", encoding="utf-8") as f:
    content = f.read()
    print(content)

# 逐行读取
with open("test.txt", "r", encoding="utf-8") as f:
    for line in f:
        print(line.strip())  # strip()去除换行符

# 读取为列表
with open("test.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()
    print(lines)  # ['第一行\n', '第二行\n', '第三行\n']
```

### 7.2 追加内容

```python
# 追加模式
with open("test.txt", "a", encoding="utf-8") as f:
    f.write("第四行\n")
```

### 7.3 读写CSV文件

```python
import csv

# 写入CSV
data = [
    ["姓名", "年龄", "成绩"],
    ["张三", 20, 85],
    ["李四", 21, 92],
    ["王五", 19, 78]
]

with open("students.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerows(data)

# 读取CSV
with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

**输出：**
```
['姓名', '年龄', '成绩']
['张三', '20', '85']
['李四', '21', '92']
['王五', '19', '78']
```

### 7.4 读写JSON文件

```python
import json

# 写入JSON
data = {
    "students": [
        {"name": "张三", "age": 20, "score": 85},
        {"name": "李四", "age": 21, "score": 92}
    ]
}

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

# 读取JSON
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)
    print(data)
    print(data["students"][0]["name"])  # 张三
```

### 7.5 文件路径操作

```python
import os

# 获取当前工作目录
print(os.getcwd())

# 列出目录下的文件
print(os.listdir("."))

# 判断文件是否存在
print(os.path.exists("test.txt"))  # True

# 获取文件大小
print(os.path.getsize("test.txt"))

# 创建目录
os.makedirs("new_folder", exist_ok=True)

# 路径拼接
path = os.path.join("folder", "subfolder", "file.txt")
print(path)  # folder/subfolder/file.txt
```

### 练习7

1. 创建一个文本文件，写入5个学生的姓名和成绩，然后读取并计算平均分
2. 读取一个CSV文件，筛选出成绩大于80分的学生
3. 创建一个JSON文件存储学生信息，然后读取并打印

### 练习7答案

```python
# 第1题
# 写入
with open("scores.txt", "w", encoding="utf-8") as f:
    students = [("张三", 85), ("李四", 92), ("王五", 78), ("赵六", 90), ("钱七", 88)]
    for name, score in students:
        f.write(f"{name},{score}\n")

# 读取并计算
total = 0
count = 0
with open("scores.txt", "r", encoding="utf-8") as f:
    for line in f:
        name, score = line.strip().split(",")
        print(f"{name}: {score}")
        total += int(score)
        count += 1

print(f"平均分：{total / count}")

# 第2题
import csv

with open("students.csv", "r", encoding="utf-8") as f:
    reader = csv.reader(f)
    header = next(reader)  # 跳过标题行
    print("成绩大于80分的学生：")
    for row in reader:
        if int(row[2]) > 80:
            print(f"{row[0]}: {row[2]}")

# 第3题
import json

# 写入
students = {
    "students": [
        {"name": "张三", "age": 20, "major": "计算机"},
        {"name": "李四", "age": 21, "major": "数学"}
    ]
}

with open("students.json", "w", encoding="utf-8") as f:
    json.dump(students, f, ensure_ascii=False, indent=2)

# 读取
with open("students.json", "r", encoding="utf-8") as f:
    data = json.load(f)
    for student in data["students"]:
        print(f"姓名：{student['name']}，年龄：{student['age']}，专业：{student['major']}")
```

---

## 第八章：异常处理

### 8.1 try-except

```python
try:
    num = int(input("请输入数字："))
    result = 10 / num
    print(f"结果：{result}")
except ValueError:
    print("输入的不是数字！")
except ZeroDivisionError:
    print("不能除以零！")
```

### 8.2 try-except-else-finally

```python
try:
    num = int(input("请输入数字："))
    result = 10 / num
except ValueError:
    print("输入的不是数字！")
except ZeroDivisionError:
    print("不能除以零！")
else:
    print(f"结果：{result}")  # 没有异常时执行
finally:
    print("程序结束")  # 总是执行
```

### 8.3 捕获所有异常

```python
try:
    # 可能出错的代码
    result = 10 / 0
except Exception as e:
    print(f"发生错误：{e}")
```

### 8.4 抛出异常

```python
def validate_age(age):
    if age < 0:
        raise ValueError("年龄不能为负数")
    if age > 150:
        raise ValueError("年龄不合理")
    return True

try:
    validate_age(-5)
except ValueError as e:
    print(f"错误：{e}")
```

### 8.5 自定义异常

```python
class ScoreError(Exception):
    pass

def check_score(score):
    if score < 0 or score > 100:
        raise ScoreError(f"成绩{score}不在0-100范围内")
    return True

try:
    check_score(150)
except ScoreError as e:
    print(f"错误：{e}")
```

### 练习8

1. 写一个程序，让用户输入两个数字，计算它们的商，处理可能的异常
2. 写一个函数，读取文件内容，如果文件不存在则创建文件

### 练习8答案

```python
# 第1题
try:
    num1 = float(input("请输入被除数："))
    num2 = float(input("请输入除数："))
    result = num1 / num2
except ValueError:
    print("请输入有效的数字！")
except ZeroDivisionError:
    print("除数不能为零！")
else:
    print(f"{num1} / {num2} = {result}")

# 第2题
def read_or_create_file(filename):
    try:
        with open(filename, "r", encoding="utf-8") as f:
            content = f.read()
            print("文件内容：")
            print(content)
    except FileNotFoundError:
        print(f"文件{filename}不存在，正在创建...")
        with open(filename, "w", encoding="utf-8") as f:
            f.write("这是新创建的文件\n")
        print("文件创建成功！")

read_or_create_file("test_file.txt")
```

---

## 第九章：Python操作数据库

### 9.1 连接SQLite数据库

```python
import sqlite3

# 连接数据库（如果不存在会自动创建）
conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 创建表
cursor.execute("""
CREATE TABLE IF NOT EXISTS students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    age INTEGER,
    score REAL
)
""")

# 提交更改
conn.commit()

# 关闭连接
conn.close()
```

### 9.2 插入数据

```python
import sqlite3

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 插入单条数据
cursor.execute("INSERT INTO students (name, age, score) VALUES (?, ?, ?)", 
               ("张三", 20, 85))

# 插入多条数据
students = [
    ("李四", 21, 92),
    ("王五", 19, 78),
    ("赵六", 22, 90)
]
cursor.executemany("INSERT INTO students (name, age, score) VALUES (?, ?, ?)", 
                   students)

conn.commit()
conn.close()
```

### 9.3 查询数据

```python
import sqlite3

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 查询所有数据
cursor.execute("SELECT * FROM students")
rows = cursor.fetchall()
for row in rows:
    print(row)

# 查询单条数据
cursor.execute("SELECT * FROM students WHERE name = ?", ("张三",))
row = cursor.fetchone()
print(row)

# 条件查询
cursor.execute("SELECT * FROM students WHERE score > ?", (80,))
rows = cursor.fetchall()
print("成绩大于80分的学生：")
for row in rows:
    print(row)

conn.close()
```

### 9.4 更新和删除

```python
import sqlite3

conn = sqlite3.connect("test.db")
cursor = conn.cursor()

# 更新数据
cursor.execute("UPDATE students SET score = ? WHERE name = ?", (95, "张三"))
print(f"更新了{cursor.rowcount}条记录")

# 删除数据
cursor.execute("DELETE FROM students WHERE name = ?", ("赵六",))
print(f"删除了{cursor.rowcount}条记录")

conn.commit()
conn.close()
```

### 9.5 使用with语句

```python
import sqlite3

with sqlite3.connect("test.db") as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM students")
    rows = cursor.fetchall()
    for row in rows:
        print(row)
```

### 练习9

1. 创建一个数据库，包含学生表和课程表，插入一些数据
2. 查询某个学生的所有课程成绩
3. 统计每个学生的平均分

### 练习9答案

```python
import sqlite3

with sqlite3.connect("school.db") as conn:
    cursor = conn.cursor()
    
    # 创建表
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS students (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL
    )
    """)
    
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS scores (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        student_id INTEGER,
        subject TEXT,
        score REAL,
        FOREIGN KEY (student_id) REFERENCES students(id)
    )
    """)
    
    # 插入数据
    cursor.execute("INSERT INTO students (name) VALUES (?)", ("张三",))
    cursor.execute("INSERT INTO students (name) VALUES (?)", ("李四",))
    
    cursor.executemany("INSERT INTO scores (student_id, subject, score) VALUES (?, ?, ?)", [
        (1, "数学", 85),
        (1, "英语", 92),
        (1, "Python", 88),
        (2, "数学", 78),
        (2, "英语", 85),
        (2, "Python", 90)
    ])
    
    conn.commit()
    
    # 查询张三的所有成绩
    cursor.execute("""
    SELECT students.name, scores.subject, scores.score 
    FROM students 
    JOIN scores ON students.id = scores.student_id 
    WHERE students.name = ?
    """, ("张三",))
    
    print("张三的成绩：")
    for row in cursor.fetchall():
        print(f"{row[1]}: {row[2]}")
    
    # 统计每个学生的平均分
    cursor.execute("""
    SELECT students.name, AVG(scores.score) as avg_score
    FROM students 
    JOIN scores ON students.id = scores.student_id 
    GROUP BY students.id
    """)
    
    print("\n学生平均分：")
    for row in cursor.fetchall():
        print(f"{row[0]}: {row[1]:.2f}")
```

---

## 第十章：pandas数据处理

### 10.1 安装pandas

```bash
pip install pandas
```

### 10.2 创建DataFrame

```python
import pandas as pd

# 从字典创建
data = {
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [20, 21, 19, 22],
    "成绩": [85, 92, 78, 90]
}

df = pd.DataFrame(data)
print(df)
```

**输出：**
```
   姓名  年龄  成绩
0  张三   20   85
1  李四   21   92
2  王五   19   78
3  赵六   22   90
```

### 10.3 读取文件

```python
import pandas as pd

# 读取CSV
df = pd.read_csv("students.csv")
print(df)

# 读取Excel（需要安装openpyxl）
# df = pd.read_excel("students.xlsx")

# 读取数据库
import sqlite3
conn = sqlite3.connect("test.db")
df = pd.read_sql("SELECT * FROM students", conn)
print(df)
```

### 10.4 查看数据

```python
import pandas as pd

df = pd.read_csv("students.csv")

print(df.head())      # 前5行
print(df.tail())      # 后5行
print(df.shape)       # 行数和列数
print(df.info())      # 数据信息
print(df.describe())  # 统计信息
print(df.columns)     # 列名
print(df.dtypes)      # 数据类型
```

### 10.5 数据筛选

```python
import pandas as pd

data = {
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [20, 21, 19, 22],
    "成绩": [85, 92, 78, 90]
}
df = pd.DataFrame(data)

# 筛选成绩大于80的
filtered = df[df["成绩"] > 80]
print(filtered)

# 筛选多条件
filtered = df[(df["成绩"] > 80) & (df["年龄"] > 20)]
print(filtered)

# 选择特定列
print(df[["姓名", "成绩"]])
```

### 10.6 数据排序

```python
import pandas as pd

data = {
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [20, 21, 19, 22],
    "成绩": [85, 92, 78, 90]
}
df = pd.DataFrame(data)

# 按成绩排序
sorted_df = df.sort_values("成绩", ascending=False)
print(sorted_df)

# 多列排序
sorted_df = df.sort_values(["年龄", "成绩"], ascending=[True, False])
print(sorted_df)
```

### 10.7 数据分组统计

```python
import pandas as pd

data = {
    "班级": ["一班", "一班", "二班", "二班", "一班"],
    "姓名": ["张三", "李四", "王五", "赵六", "钱七"],
    "成绩": [85, 92, 78, 90, 88]
}
df = pd.DataFrame(data)

# 按班级分组计算平均分
grouped = df.groupby("班级")["成绩"].mean()
print(grouped)

# 多个统计量
grouped = df.groupby("班级")["成绩"].agg(["mean", "max", "min"])
print(grouped)
```

### 10.8 处理缺失值

```python
import pandas as pd
import numpy as np

data = {
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [20, np.nan, 19, 22],
    "成绩": [85, 92, np.nan, 90]
}
df = pd.DataFrame(data)
print("原始数据：")
print(df)

# 删除包含缺失值的行
cleaned = df.dropna()
print("\n删除缺失值后：")
print(cleaned)

# 填充缺失值
filled = df.fillna({"年龄": 0, "成绩": df["成绩"].mean()})
print("\n填充缺失值后：")
print(filled)
```

### 10.9 数据导出

```python
import pandas as pd

data = {
    "姓名": ["张三", "李四", "王五"],
    "成绩": [85, 92, 78]
}
df = pd.DataFrame(data)

# 导出为CSV
df.to_csv("output.csv", index=False, encoding="utf-8-sig")

# 导出为Excel
df.to_excel("output.xlsx", index=False)

# 导出为JSON
df.to_json("output.json", orient="records", force_ascii=False)
```

### 练习10

1. 读取一个CSV文件，筛选出成绩前3名的学生
2. 按班级分组，计算每个班级的平均分、最高分、最低分
3. 处理一个包含缺失值的数据集，填充或删除缺失值

### 练习10答案

```python
import pandas as pd

# 第1题
df = pd.read_csv("students.csv")
top3 = df.sort_values("成绩", ascending=False).head(3)
print("成绩前3名：")
print(top3)

# 第2题
data = {
    "班级": ["一班", "一班", "二班", "二班", "一班", "二班"],
    "姓名": ["张三", "李四", "王五", "赵六", "钱七", "孙八"],
    "成绩": [85, 92, 78, 90, 88, 75]
}
df = pd.DataFrame(data)

grouped = df.groupby("班级")["成绩"].agg(["mean", "max", "min"])
print("\n班级统计：")
print(grouped)

# 第3题
import numpy as np

data = {
    "姓名": ["张三", "李四", "王五", "赵六"],
    "年龄": [20, np.nan, 19, 22],
    "成绩": [85, 92, np.nan, 90]
}
df = pd.DataFrame(data)

# 用平均值填充
df["年龄"].fillna(df["年龄"].mean(), inplace=True)
df["成绩"].fillna(df["成绩"].mean(), inplace=True)

print("\n处理后的数据：")
print(df)
```

---

## 附录：常用内置函数

```python
# 数学函数
print(abs(-10))        # 10，绝对值
print(max(1, 2, 3))    # 3，最大值
print(min(1, 2, 3))    # 1，最小值
print(sum([1, 2, 3]))  # 6，求和
print(round(3.14, 1))  # 3.1，四舍五入
print(pow(2, 3))       # 8，幂运算

# 类型转换
print(int("123"))      # 123
print(float("3.14"))   # 3.14
print(str(123))        # "123"
print(list("hello"))   # ['h', 'e', 'l', 'l', 'o']

# 序列操作
numbers = [3, 1, 4, 1, 5, 9]
print(len(numbers))    # 6，长度
print(sorted(numbers)) # [1, 1, 3, 4, 5, 9]，排序
print(list(reversed(numbers)))  # [9, 5, 1, 4, 1, 3]，反转

# 枚举
fruits = ["苹果", "香蕉", "橙子"]
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# 压缩
names = ["张三", "李四", "王五"]
scores = [85, 92, 78]
for name, score in zip(names, scores):
    print(f"{name}: {score}")
```

---

## 学习建议

1. **每天坚持**：至少学习2小时，1小时看教程，1小时练习
2. **多敲代码**：不要只看，一定要自己动手写
3. **遇到错误**：仔细看错误信息，90%的问题错误信息会告诉你原因
4. **善用搜索**：遇到问题先搜索，再问人
5. **做项目**：学完基础后，尝试做一个小项目巩固知识

---

## 推荐资源

- **视频**：B站搜"Python入门"（黑马程序员、尚硅谷）
- **练习**：牛客网Python入门题
- **文档**：菜鸟教程 https://www.runoob.com/python3/
- **在线练习**：https://www.learnpython.org/

---

**祝你学习顺利，早日找到实习！**
