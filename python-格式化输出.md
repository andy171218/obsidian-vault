
### 占位符

```Bash
# 输出的效果：我的名字是：小明，我的年龄是：18岁
# 连字符
name = "小明"
age = 18
print("我的名字是：" + name + "，我的年龄是：" + str(age) + "岁")

# 占位符
name = "小明"
age = 18
print("我的名字是：%s,我的年龄是：%d岁" % (name, age))

# '%s %d %f' % (str,int,float)
# %d:不保留小鼠,小数点后面的全部去掉,不会四舍五入
# %.2f:保留两位小数,%.4f:保留4为小数(会四舍五入)
# 占几个位置,就要传几个值
```

### f格式化

```Bash
# f'{变量} {变量}'
name = "小明"
age = 18
print(f"我的名字是{name}，我的年龄：{age}岁")

# 小数
num =3.141592653589793
print(f"num ={num:.2f}")
print(f"num ={num:.4f}")
#输出结果：
num =3.14
num =3.1416

# =
value="hello world"
print(f'{value=}')
#输出结果：value='helloworld'

# 计算
a = 10
b = 20
print(f"{a}+{b}={a+b}")
print(f"{a}-{b}={a-b}")
print(f"{a}*{b}={a*b}")
print(f"{a}/{b}={a/b}")
```
