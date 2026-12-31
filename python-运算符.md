
### 算数运算符

```Python
加法:+ # 1+1=2
减法:- # 1-2=-1
乘法:* # 2*4=8
'''
对于数字类型，* 表示乘法运算（如 3 * 5 = 15）
对于字符串类型，* 表示重复操作，即将字符串重复指定的次数
'''
除法:/ # 4/2=2.0
整除:// # 10//3=3
取余:% # 10%3=1
幂次方:** # 2**10=1024
```

### 赋值运算符

```Bash
# 支持多变量同时赋值
a,b,c=1,2,'hello'
print(a)#输出1
print(b)#输出2
print(c)#输出‘hello"

# 支持多个变量赋相同的值
a=b=c=10
print(a,b,c)#10 10 10

# 交换值
x = 10
y = 99
x, y = y, x
print(f"{x=:.2f}, {y=:.4f}")  # x=99.56, y=10.2342
```

### 复合运算符

```Bash
age += 1  # age=age+1
age -= 3  # age=age-3
age *= 2  # age=age*2
age /= 4  # age=age/4
age //= 5  # age=age//5
age %= 6  # age=age%6
age **= 2  # age=age**2
```

### 比较运算符

```Bash
# 输出bool:true或false
# ==
print("a" == "a")  # True
print("1" == 1)  # False

# > < >= <=
num1 = 19
num2 = 15
print(numl > num2)  # True
print(num1 < num2)  # False
print(num1 >= num2)  # True
print(num1 <= num2)  # False

# ASCII编码127个字符
print("a" > "A")  # True
print(ord("a"))  # 97
print(ord("A")) # 65

# !=
a = 1
b = 2
print(a != b)  # True
print("1" != 1)  # True
```

### 逻辑运算符

```Bash
# x and y :逻辑"与"。如果x和y的值都为True，则返回最后后一个为True的值y；若x和y其中一个为False，则返回第一个为False的值
print(45 > 45 and 45 >= 23) # False

# x or y :逻辑"或"。如果x和y的值任意一个为True，则返回第一个为True的值。若x和y两个值都为Fasle，则返回最后一个为假的值
print('a'=='a'or'a'="b") # True

# not x :逻辑"非"。如果x的值为True，返回False；若x为False，返回True
not (100 > 50) # False

# 非0,非空都为真
print(2 and 55)  # 55(都为真,返回最后)
print("a" and "b" != "a")  # True
print(0 and "a")  # 0 (第一个为false,返回第一个)

print(2 or 55)  # 2
print("a" or "b" != "a")  # a
print(0 or "a")  # a
```

### 成员运算符

```Python
# 成员运算符是用于判断一个元素是否存在于一个集合中的特殊运算符
# in
# list
li = ["a", "b", "c"]
print("a" in li)  # True
print("d" in li)  # False
# str
str1 = "hello world"
print("o" in str1)  # True
print("eo" in str1)  # False
# dic
dic = {"a": 1, "b": 2, "c": 5}
print("a" in dic)  # 字符a是不是字典的key值
print(2 in dic)  # False

# not in
name = input("请输入:")
name_list = ["phoebe", "小明"]
print(name in name_list)
```

### 身份运算符

```Python
# 检查两个对象是否实际上即它们是否具有相同的内存地址
a =[1,2, 3]
b =[1, 2, 3]
c=a
print(id(a)) # 2403572474496
print(id(b)) # 2403572623552
print(a is b) # False
print(a is c) # True

# is和==的区别
==比较值是否相等,is比较地址是否一样

# 不可变类型,不会开辟新的地址
a=1
b=1
print(a is b)）#输出True
```

### 三目运算符

```Bash
# if:true,前面的返回;false,后面的返回
a=int(input("请输入a:"))
b=int(input("请输入b:"))
max_num =a if a>b else b
print(max_num)
```