
```Python
# 作用
为了避免可维护性差、可读性差、增加错误风险等问题,就出现了函数
函数可以将一个功能代码封装到一个函数里,用的时候直接调用函数就能实现该功能

'''
函数代码块以def关键词开头，后接函数名称和小括号()
小括号之间可以用于定义参数，任何传入参数和自变量必须放在小括号中间
函数的第一行语句可以选择性地使用文档字符串存放函数说明
函数内容以冒号起始，再缩进。
return表示结束函数，且把后面的值返回给调用方。没写return的相当于返回None
'''

# 定义函数
def 函数名():
    函数代码

# 调用函数
函数名()

# 无参无返回值
def func():
        print("输出")
    
# 有参无返回值
def func(x, y):
    z = x + y

# 无参有返回值
def func():
    x = 1
    return x + 1

# 有参有返回值
def func(x, y):
    return x + y

# 空函数(pass占位)
def func():
    pass

# 单独的函数名:函数的内存地址
```

### 参数

```Python
# 函数体内的参数只能在函数内部使用
# 位置参数:位置和数量是多少就传多少
def func(name, greeting):
    print(name+greeting)

func("小明","你好")

# 关键字参数
def func(name, greeting):
    print(name+greeting)

func(greeting="你好",name="小明")

# 默认参数:默认参数只能在位置参数后面,否则会报错(放在最后)
def func(name, greeting="你好"):
    print(name+greeting)
# 新传入的会覆盖默认的
func("小明","hello")

# 可变参数:传入实参不固定
# 可变位置参数
def func(*args):
    print(args, type(args))

func(1, 2, 3, 4, 5, 6) # (1, 2, 3, 4, 5, 6) <class 'tuple'>
func("a", "b", "c") # ('a', 'b', 'c') <class 'tuple'>
# 例子
def func(*args):
    total = 0
    for number in args:
        total += number
    print(total)

func(12, 3, 4, 5, 8)
func(12, 3, 8)
func(12, 3)

# 可变关键字参数
def func(**kwargs):
    print(kwargs)
    for k, v in kwargs.items():
        print(f"{k} = {v}")

func(name="Alice", age=30, city="New York")
func(country="USA", profession="Engineer")

'''
结果:
{'name': 'Alice', 'age': 30, 'city': 'New York'}
name = Alice
age = 30
city = New York
{'country': 'USA', 'profession': 'Engineer'}
country = USA
profession = Engineer
'''
```

### 返回值

```Python
# 在程序开发中，有时候会希望一个函数执行程序结束后，告诉调用者一个结果，以便调用者针对具体的结果做后续的处理。
def login():
    username = input("请输入账号名：")
    password = input("请输入密码：")
    if username == "admin" and password == "123456":
        return True
    else:
        return False


def shop_car():
    print("查看购物车...")


print("请先登录")
result = login()
if result:
    shop_car()
else:
    print("请重新登录")

# 返回值可以返回任何类型,一个函数有无返回值,取决于调用者需不需要返回值
# return后的代码不会被执行,因为return是结束掉了函数
```

### 类型提示

```Python
# 希望a是int，b是str，返回值是str
# 只是一个类型提示,实际上什么类型都可以

def func(a: int, b: str) -> str:
    print("a = ", a)
    print("b = ", b)
    return "c"

func(1, "2")
```


### 内置函数

#### print()

```Python
# python里最常见的一个内置函数，它是程序调试、结果展示等操作中的一个基础工具。
# 参数
values：输出的数据值，可以是多个值，值和值之间用逗号隔开,没用逗号默认是一个值,也可以不输出值
sep：分隔符，设置输出值和值之间的间隔符号，默认为空格间隔。
end：结束符，设置输出结束时的字符，默认为换行符

# values
print（'a'，'n'，'c'，'d'） # 输出四个字符
print('a''n''c''d')  # ancd输出一串字符
print()  # 空行

# sep
# 123---342---2342---2324
print(123,342,2342,2324,sep='---')

# end
# \n:换行符
print('我的名字是:',end='\n')
print('Andy')

# 类型
#输出字符串
print("Hello，world!")
#输出整数
print(123)
#输出浮点数
print(3.14)
#输出列表
print([1，2，3])
#输出字典
print({"name"："Alice"，"age"：30})
```

#### input()

```Python
# 语法
# 当程序执行到input函数时，会暂停执行，直到用户输入数据并按下回车键。这种行为使得程序能够根据用户的输入进行下一步的操作
# 需要将其赋值给变量
age = input("提示信息")

# 输入的数据都存储为str类型
value=input（"请输入任意数据："）
print（f"您输入的数据是{value}")
print（f"数据类型是{type（value)}")

'''
请输入任意数据：12
您输入的数据是12       
数据类型是<class 'str'>
'''

# 类型转换
number = float(input("请输入:"))

# BMI
weight = float(input("请输入体重kg："))
height = float(input("请输入身高m"))
bmi = weight / height**2
print(f"您的bmi值是：{bmi}")
if bmi < 18.5:
    print("体重过轻")
elif 18.5 <= bmi < 24:
    print("体重正常")
elif 24 <= bmi < 28:
    print("体重过重")
else:
    print("肥胖")
```

#### zip()

```Python
# 将多个序列按位置配对
names = ["Alice", "Bob"]
ages = [25, 30]
for name, age in zip(names, ages):
    print(name, age)
# 输出:
# Alice 25
# Bob 30
```

#### enumerate()

```Python
fruits = ["apple", "banana", "cherry"]
for index, value in enumerate(fruits):
    print(index, value)
# 输出:
# 0 apple
# 1 banana
# 2 cherry
```

#### sorted()

```Python
# 对序列进行排序
print(sorted([3, 1, 4, 2]))  # 输出: [1, 2, 3, 4]
print(sorted("python"))      # 输出: ['h', 'n', 'o', 'p', 't', 'y']
```

#### range()

```Python
# 生成一个整数序列
for i in range(5):
    print(i)  # 输出: 0, 1, 2, 3, 4

for i in range(2, 8):
    print(i)  # 输出: 2, 3, 4, 5, 6, 7
```