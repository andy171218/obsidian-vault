
#### str

```Bash
# 有索引
# str:字符串类型
# 双引号,或单引号包围
str1 = 'hello world'
str2 = "i love you"
str3 = '''
天上的星星参北斗
地下的月亮不说话
'''

# 索引取值
# 正向:0,1,2,3,4
# 负向:-1,-2,-3,-4
print(str1[0]) # h
print(str2[-3]) # y

# 切片取值:[开始索引(包含),结束下标(不包含),步长]
# 正向切片
msg = "helloword"
print(msg[0:4:1])  # he11
# 负向切片索引从-1开始
msg = "helloword"
print(msg[-5:-1])  # owor

# 字符串拼接 +
s1 = "ba"
s2 = "cd"
print(s1 + s2)
print(s1 + "hello")

# .join() 拼接,给定的list中的元素必须是str类型的
# 可以是列表、元组、字符串、字典、集合等
code_list = ["14", "dsc", "90"]
code = "-".join(code_list)
print(code) # 14-dsc-90

# len(str):计算长度,返回int
st = "hello"
print(len(st))  # 5

# 原生字符:不作为转义字符输出
raw_str = r"Hello\nworld"
print(raw_str)

# 查
# str.find(str)
# 作用：检测某个子字符串是否存在该字符串中，如果存在就返回该子字符的开始位置下标，否则返回是-1。
st = "hello world"
print(st.find("o"))  # 4
print(st.find("a"))  # -1不存在返回
print(st.find("o", 5))  # 从5的位置开始找,第二个o索引位置7

# str.index(str)
# 作用：检测某个子字符串是否存在该字符串中，女如果存在就返回该子字符的开始位置下标，否则报错
st = "hello world"
print(st.index("o"))  # 4
print(st.index("a"))  # 报错
print(st.index("o", 5))  # 从5的位置开始找,第二个o索引位置7

# str.count(str)
# 作用：计算某个子字符在字符串中出现的次数，没有出现返回0
st = "hello world"
print(st.count("o"))  # 2
print(st.count("a"))  # 0不存在返回

# 改
# str.split(分隔符号,分割次数)
# 作用：切分，指定分隔符号来切字符串；适合有规律的字符串；返回的数据是列表
# 默认是按照空格切分
file_name = "hello.py.yetgb.adf"
res_list = file_name.split(".", 2)  # 返回的是列表赋值给到一个变量
print(res_list)  # ['hello', 'py', 'yetgb.adf']

# str.replace(旧,新,次数)
# 作用：把字符串中的old（旧字符串）替换成new(新字符串)，如果指定第三个参数max，则替换不超过max次
str1 = "hello world"
str1 = str1.replace("l", "L", 2)  # 2代表替换两次，默认是全部替换
print(str1)  # heLLo world

# str.strip()
# 作用：移除字符串首尾指定的字符，默认去除换行和空格，也可以去除其他的字符
# 应用场景：用户在输入的时候，不小心在首尾输入了空格，有点难发现，在程序里增加一个方法，让用户输入数据后自动去除首尾的空格。
name = input("请输入名字：").strip()
if name == "phoebe":
    print("名字正确")
else:
    print("反之不正确")

# str.upper():转成大写
# str.lower():转成小写

# str.isdigit():判断字符串是否全为纯数字
print("125ab55".isdigit())  # False

# str.istitle():判断字符串里的单词是否首字母为大写，其他为小写字母
print("Hellolw2orld".istitle())  # False包含数字不行
print("Helloworld".istitle())  # True

# str.isspace():判断字符是为空格
print("5".isspace())  # False
print("".isspace())  # False
print(" ".isspace())  # True

# str.startswith(str)方法用于判断字符串是否以子字符串开头，如果是，返回True，否则返回False。
print("hello world".startswith("he"))  # True
print("helloworld".startswith("lo"))  # False

# str.endswith(str)方法用于判断字符串是否以子字符串结尾，如果是，返回True，否则返固False。
print("he1lo world".endswith("1d"))  # True
print("hello world".endswith("he"))  # False

# str.isalpha():方法用于判断字符串是否只包含字母，如果是，返回True，否则返回False。
print("hello world".isalpha())  # False
print("hello123".isalpha())  # False
print("hello".isalpha())  # True

# str.isalnum():判断字符串是否由字母和数字组成
print("hello world".isalnum())  # False
print("hello123".isalnum())  # True
print("hello".isalnum())  # True
print("hel1%**".isalnum())  # False
```

#### list

```Bash
# 有索引
# list:列表(可以增删改查)
# ['小帅', '小明', '小美', '大聪明', 14, True, ['c', 'a']] <class 'list'>
students_list =［'小帅','小明','小美','大聪明',14,True,['c','a']]
print(students_list, type(students_list))

# 空列表
li1=[]
li2=list()

# 访问列表中的值
# 索引：序列中的每个值都有对应的位置值，可以理解给每个值进行编号，称之为索引/下标。
lis=[123，'abc'，'456'，['hello"，‘world']]
#索引：0     1     2            3
#负向：-4   -3    -2           -1
#正向取值：
print(lis[0]) # 123
#负向取值
print(lis[-1]) # ['hello'，‘world']
#嵌套取值
print(lis[3][0]) # 'hello

# 切片取值:[开始索引(包含),结束下标(不包含),步长]
lie=['a','b','c','d','e','f','g']
print(lie[:]) # ['a', 'b', 'c', 'd', 'e', 'f', 'g']
print(lie[0:]) # ['a', 'b', 'c', 'd', 'e', 'f', 'g']
print(lie[2:5]) # ['c', 'd', 'e']
print(lie[::2]) # ['a', 'c', 'e', 'g']
print(lie[1:5:2]) # ['b', 'd']
print(lie[::-1]) # ['g', 'f', 'e', 'd', 'c', 'b', 'a']
print(lie[5:0:-2]) # ['f', 'd', 'b']

# 增
# list.append():整体添加，在列表末尾追加元素
li = [1, 2, 3]
li.append(4)
print(li) # [1, 2, 3, 4]

# list.extend(可叠加对象):分散添加，把可迭代对象拆开逐一添加
li.extend('abc') # [1, 2, 3, 'a', 'b', 'c']
li.append('abc') # [1, 2, 3, 'a', 'b', 'c', 'abc']

# list.insert(index，要插入的元素)
li = ["a", "b", "c"]
li.insert(2, "hello")
print(li)  # ['a', 'b', 'hello', 'c']

# 删
# list.remove():根据指定的元素值进行删除，如果删除的元素不存在会报错(默认是删除最开始出现的指定元素)
li = [1, 2, 23, 1, 2, 5, 4, 8, 7, 10, 545, 10, 415]
li.remove(10)
# li.remove('a')#删除不存在的值会引发error

# 删除偶数
li = [1, 2, 23, 1, 2, 5, 4, 8, 7, 10, 545, 10, 415]
copy_li = [1, 2, 23, 1, 2, 5, 4, 8, 7, 10, 545, 10, 415]
for i in copy_li:
    if i % 2 == 0:
        li.remove(i)
# 要触发移除，满足if语句
print(li)

# list.pop():根据索引删除元素，如果没有指定索引则默认删除最后一位
li = [1, 10, 545, 10, 415]
li.pop()
li.pop(3)
print(li) # [1, 10, 545]

# del列表[索引]：根据下标删除，注意删除的索引不存在会报错
li = ["a", "b", "c"]
del li[0]
print(li)  # ['b', 'c']

# 改
#列表名[下标]值
li = [1, 2, 3]
li[0] = 'abc'
print(li)

# title():首字母大写
li = ["apple", "jack", "andy"]
li[0] = li[0].title()
print(li) #['Apple', 'jack', 'andy']

# 查
# list.index():返回指定元素所在的位置下标，如果查找的元素不存在就报错
li = ["a", "b", "c"]
print(li.index("c"))
print(li.index("dd"))  # ValueError:'dd’isnotinlist值错误，查找的元素不在列表

# list.count():统计指定的元素在当前列表中出现的次数，如果查找的元素不存在就返回0
li = ["a", "b", "c"]
print(li.count("c"))  # 1
print(li.count("dd"))  # 0

# 排序
# list.sort():把列表按照特定的顺序排序，默认按照从小到大的顺序
li = [1, 2, 23, 1, 2, 5, 4, 8, 7, 10, 545, 10, 415]
li.sort(reverse=True) # 倒叙
print(li)

# list.reverse():把列表倒置过来，无顺序
li = [1, 2, 23, 1, 2, 5, 4, 8, 7, 10, 545, 10, 415]
li.reverse()  # [415, 10, 545, 10, 7, 8, 4, 5, 2, 1, 23, 2, 1]
print(li)

# min(li):最小值
# max(li):最大值

# 列表推导式:[表达式 for 临时变量 in 可迭代对象]
#创建一个整数列表
number_1ist = [number for number in range(1, 6)]
print(number_list)  # [1,2,3,4,5]

#例子
fruits = ["apple", "banana", "orange", "peach", "watermelon"]
# 把长度超过6的水果生成一个新的列表
new_fruits = []
for f in fruits:
    if len(f) >= 6:
        new_fruits.append(f)
print(new_fruits)
# 列表推导式
new_fruits = [f for f in fruits if len(f) >= 6]
print(new_fruits)
```

#### tuple

```Python
# 有索引
# tuple:元组(不可变的列表:无法增删改查)
tu=(123，'abc'，'456'，['he11o'，'world'])

# 空元组
tu=()
tu=tuple()

# 注意
tu=(1) # int
tu=(1,) # tuple
t1=("abc")
print(type(t1)) # <class'str'>
t2=("abc",)
print(type(t2)) # <class'tuple'>

# 索引取值
fruits = ("apple", "banana", "cherry")
print(fruits[0])
print(fruits[-1])

# 切片取值
numbers = (0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
print(numbers[2:5])  # (2, 3, 4)

# 不可变性:无法增删改查
```