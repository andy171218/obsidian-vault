
```Bash
# 示例:语法严格,冒号,缩进
num = 5
if num == 3:  # 判断num的值
    print("boss")
elif num == 2:
    print("user")
elif num == 1:
    print("worker")
elif num < 0:  # 值小于零时输出
    print("error")
else:
    print("roadman")  # 条件均不成立时输出
    
# 非0或非空都为真
char = "南"
if char:
    print("输出", char)
    
# if嵌套
# 分析：
# 1.输入数字
# 2.判断输入的数字是否在0-100的范围内
# 3.存在则再判断是否被3整除
num = int(input("请输入一个数字："))
if 0 <= num <= 100:
    if num % 3 == 0:
        print(f"{num}在0-100之间，并且能被3整除")
    else:
        print(f"{num}在0-100之间，但不能被3整除")
else:
    print(f"{num}不在0-100之间")
```