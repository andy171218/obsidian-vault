
#### dict

```Bash
# 无索引
# dict:字典
# 每个用户的名字作为字典的key，Value值则是该用户的具体信息。
# 字典特性之一无序,是没有顺序的,可以存多个数据值,因此没有索引,此时想查找用户信息，只能通过key找value
# key是唯一的，但且只能是不可变类型的:str,int,tuple
# value值可以是任意类型，且可以一样

# 查
# dict[key]:通过key查value
user_dict = {
    "小明": [18, "17658942580"],
    "小爱": [20, "15547859514"],
    "小帅": [19, "19958459871"],
    "大聪明": [18, "15647582552"],
}
print("age:", user_dict["小明"][0]) # age: 18

# dict.get()
scores = {"张三": 100, "李四": 98, "王五": 45}
print(scores.get("李四"))  # 98
print(scores.get("小明"))  # None

# 改
# dict[key]=值
info_dict = {"张三": 100, "李四": 98, "王五": 45}
info_dict["张三"] = 88
print(info_dict)

# 增
# dict[key]=值(不存在的key就会新增)
info_dict = {"张三": 100, "李四": 98, "王五": 45}
info_dict["赵六"] = 88
print(info_dict)

# dict.update({})
info_dict = {"张三": 100, "李四": 98, "王五": 45}
info_dict.update({"小明":45,"小红":78})
print(info_dict)

# 删
# del dict[key]
info_dict = {"张三": 100, "李四": 98, "王五": 45}
del dict["张三"]
print(info_dict)

# dict.pop(key)
info_dict = {"张三": 100, "李四": 98, "王五": 45}
info_dict.pop({"张三"})
print(info_dict)

# dict.clear():清空列表

# for遍历字典
info_dict = {"张三": 100, "李四": 98, "王五": 45}
for key in info_dict:
    print(key, info_dict[key])
    
# dict.keys(),dict.values(),dict.items()
info_dict = {"张三": 100, "李四": 98, "王五": 45}
print(info_dict.keys())
print(info_dict.values())
print(info_dict.items())
```

#### set

```Bash
# 无索引
# set:集合
# 用于存储无序且不重复的元素集合
元素不可变：集合本身是可变的，支持进行增加元素删除元素，但是存储的元素必须是不可变类型(布尔,数值,字符,元组)

# 注意：创建一个空集合必须用set()而不是{}，因为{}是用来创建一个空字典。
#使用set函数创建一个空集合
empty_set= set()
#使用花括号创建一个包含元素的集合
element_set={1,2,3,'a',5}

# 增
# set.add()
s = {1, 2, 3}
s.add(4)

# set.update()
s.update([5, 6, 7])

# 删
# remove()
s.remove(3) 

# discard()
s.discard(10)  # 不会报错

# 集合的关系运算符
A = {1, 2, 3}
B = {1, 2, 3, 4, 5}

# 交集
print(A & B)  # {1, 2, 3}

# 并集
print(A | B)  # {1, 2, 3, 4, 5}

# 差集
print(B - A)  # {4, 5}
```