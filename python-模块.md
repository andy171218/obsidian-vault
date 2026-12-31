
```Python
# 模块是组织与复用代码的重要工具。
# 模块可将代码组织起来,一个.py文件
```

### 内置模块

```Bash
# Python 自带，无需额外下载即可使用
```

#### time

```Python
# 功能：获取当前时间、时间格式转换、程序延时等
import time  # 导入内置time模块

# 1. 获取当前时间戳（从1970年1月1日至今的秒数）
timestamp = time.time()
print("当前时间戳：", timestamp)  # 输出示例：1728000000.123456

# 2. 将时间戳转换为本地时间（结构化时间对象）
local_time = time.localtime(timestamp)
# 3. 格式化结构化时间为字符串
formatted_time = time.strftime("%Y-%m-%d %H:%M:%S", local_time)
print("当前本地时间：", formatted_time)  # 输出示例：2024-09-03 14:20:00

# 4. 程序延时1秒
print("开始延时...")
time.sleep(1)
print("延时结束！")
```

#### random

```Python
# 功能：生成随机整数、随机浮点数、随机选择元素等，常用于抽奖、随机排序场景。
import random  # 导入内置random模块

# 1. 生成1-100（包含边界）的随机整数
random_int = random.randint(1, 100)
print("1-100的随机整数：", random_int)  # 输出示例：47

# 2. 从列表中随机选择1个元素（如抽奖场景）
fruits = ["苹果", "香蕉", "橙子", "草莓"]
random_fruit = random.choice(fruits)
print("随机选中的水果：", random_fruit)  # 输出示例：香蕉

# 3. 打乱列表顺序（如洗牌场景）
random.shuffle(fruits)
print("打乱后的列表：", fruits)  # 输出示例：["草莓", "苹果", "橙子", "香蕉"]
```

#### os

```Python
# 功能：操作文件 / 文件夹（创建、删除、查看路径）、获取环境变量等，常用于文件管理场景。
import os  # 导入内置os模块

# 1. 获取当前工作目录（程序运行的当前路径）
current_dir = os.getcwd()
print("当前工作目录：", current_dir)  # 输出示例：C:\Users\Username\Desktop

# 2. 创建新文件夹（若不存在则创建）
new_folder = "test_folder"
if not os.path.exists(new_folder):
    os.mkdir(new_folder)  # 创建文件夹
    print(f"已创建文件夹：{new_folder}")
else:
    print(f"文件夹 {new_folder} 已存在")

# 3. 判断文件是否存在（如检查配置文件是否存在）
file_path = "config.txt"
if os.path.exists(file_path):
    print(f"文件 {file_path} 存在")
else:
    print(f"文件 {file_path} 不存在")
```

#### math

```Python
# 数学运算
import math

print(math.pi)        # 圆周率 π
print(math.sqrt(25))  # 平方根，输出: 5.0
print(math.sin(math.pi/2))  # 正弦值，输出: 1.0
print(math.ceil(4.2))  # 向上取整，输出: 5
```

#### re

```Python
'''
re.findall()
'''

# 从文本中提取所有手机号（国内手机号规则：1 开头，第二位 3-9，后续 9 位数字）
import re

text = "我的手机号是13800138000，朋友的是15912345678，无效号码是23800138000"
pattern = r"1[3-9]\d{9}"  # 手机号正则：1 + 3-9 + 9位数字
result = re.findall(pattern, text)
print(result)  # 输出：['13800138000', '15912345678']

'''
re.search ()
'''

# 在整个字符串中搜索第一个匹配项，不限制从开头开始。示例：从一段文本中提取第一个电话号码
import re

text = "联系电话：13812345678，备用电话：13987654321"
pattern = r"1[3-9]\d{9}"  # 手机号正则：1开头，第二位3-9，后接8位数字

result = re.search(pattern, text)
if result:
    print("找到的第一个手机号：", result.group())  # 输出：13812345678

'''
re.match ()
'''

# 仅从字符串开头匹配，若开头不匹配则返回None。示例：验证字符串是否以 "Python" 开头
import re

text1 = "Python is fun"
text2 = "I like Python"
pattern = r"Python"

# text1开头匹配
print(re.match(pattern, text1).group())  # 输出：Python
# text2开头不匹配
print(re.match(pattern, text2))  # 输出：None

'''
re.sub ()
'''

# 用指定内容替换匹配到的字符串，支持正则规则替换。示例：将手机号中间 4 位替换为星号
import re

phone = "13812345678"
pattern = r"(1[3-9]\d{2})(\d{4})(\d{4})"  # 分组：前3位、中间4位、后4位

# 用\1和\3引用前后分组，中间替换为****
result = re.sub(pattern, r"\1****\3", phone)
print(result)  # 输出：138****5678

'''
re.split ()
'''

# 根据正则匹配的内容分割字符串。示例：用逗号、分号或空格分割文本
import re

text = "apple, banana; orange grape"
pattern = r"[,; ]+"  # 匹配1个或多个逗号、分号、空格

result = re.split(pattern, text)
print(result)  # 输出：['apple', 'banana', 'orange', 'grape']
5. 正则预编译（re.compile ()）
多次使用同一正则时，预编译可提高效率。示例：重复验证多个邮箱格式
python
运行
import re

# 预编译邮箱正则
email_pattern = re.compile(r"^\w+@[a-zA-Z0-9]+\.[a-zA-Z]{2,}$")

emails = ["test@example.com", "invalid-email", "user123@domain.cn"]
for email in emails:
    if email_pattern.match(email):  # 直接调用编译后的对象方法
        print(f"{email} 是有效邮箱")
    else:
        print(f"{email} 无效")

# 贪婪模式（默认）
尽可能匹配最长的符合规则的字符串。示例：匹配 HTML 标签中的内容（贪婪模式会过度匹配）

import re

html = "<div>内容1</div><div>内容2</div>"
pattern = r"<div>(.*)</div>"  # .* 贪婪匹配任意字符

result = re.search(pattern, html)
print(result.group(1))  # 输出：内容1</div><div>内容2 （过度匹配）

# 非贪婪模式（加？）
尽可能匹配最短的符合规则的字符串（在量词后加?）。示例：修正上述 HTML 标签匹配
import re

html = "<div>内容1</div><div>内容2</div>"
pattern = r"<div>(.*?)</div>"  # .*? 非贪婪匹配

# 用findall获取所有匹配
results = re.findall(pattern, html)
print(results)  # 输出：['内容1', '内容2'] （正确匹配）

# 练习 1：验证日期格式（YYYY-MM-DD）
import re

def is_valid_date(date):
    pattern = r"^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$"
    return bool(re.match(pattern, date))

print(is_valid_date("2023-12-31"))  # True
print(is_valid_date("2023-02-30"))  # False（2月没有30日）

# 练习 2：匹配 URL（如https://www.example.com）
import re

url = "访问 https://www.bilibili.com 或 http://example.org"
pattern = r"https?://www\.\w+\.(com|org|cn)"  # 匹配http/https开头的URL

results = re.findall(pattern, url)
print(results)  # 输出：['com', 'org']（提取匹配的域名后缀）

# 练习 3：筛选特定手机号（最后一位不是 4 或 7）
import re

phones = ["13812345674", "13987654321", "13711112227"]
pattern = r"1[3-9]\d{8}[0-35689]$"  # 最后一位排除4和7

for phone in phones:
    if re.match(pattern, phone):
        print(f"有效手机号：{phone}")  # 输出：13987654321
```

#### json

```Python
# 处理json数据
import json

# 字典转JSON字符串
data = {"name": "Alice", "age": 30}
json_str = json.dumps(data, indent=2)
print(json_str)

# JSON字符串转字典
new_data = json.loads(json_str)
print(new_data["name"])  # 输出: Alice
```

#### sys

```Python
import sys

# 命令行参数
print(sys.argv)  # 输出传入的命令行参数列表

# Python 版本信息
print(sys.version)

# 退出程序
# sys.exit(0)  # 0表示正常退出
```

### 第三方模块

```Python
#由他人编写，需安装使用
# 基本的main.py
# pyproject.toml
[project]
name = "proj"
version ="0.1.0"
dependencies=[]

# 添加依赖(安装到当前虚拟环境中)
uv add xxx
# 同步依赖
uv sync
# 删除依赖
uv remove xxx

# 运行
uv run main.py

# 安装工具(脱离当前工程,独立运行,整个系统可用)
uv tool install ruff
# 查看工具
uv tool list
```

### 自定义模块

```Python
# 创建my_calculator.py
# my_calculator.py（自定义模块文件）

def add(a, b):
    """计算两个数的和"""
    return a + b

def multiply(a, b):
    """计算两个数的积"""
    return a * b

def square(x):
    """计算一个数的平方"""
    return x ** 2

# 模块内测试代码（仅在直接运行模块时执行，导入时不执行）
if __name__ == "__main__":
    print("模块内测试：3+5 =", add(3, 5))
    print("模块内测试：4×6 =", multiply(4, 6))
    print("模块内测试：7的平方 =", square(7))

# 创建main.py,导入my_calculator模块并调用其函数
# main.py（主程序文件）

# 方法1：导入整个模块，通过"模块名.函数名"调用
import my_calculator

print("3+5 =", my_calculator.add(3, 5))  # 输出：8
print("4×6 =", my_calculator.multiply(4, 6))  # 输出：24

# 方法2：导入模块并设置别名（简化调用）
import my_calculator as calc
print("7的平方 =", calc.square(7))  # 输出：49

# 方法3：只导入需要的函数，直接调用函数名
from my_calculator import add
print("10+20 =", add(10, 20))  # 输出：30
```
