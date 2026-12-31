
#### int

```Bash
# int:整型
# 12 <class 'int'>
number =12
print(number , type(number))
```

#### float

```Python
# float:浮点型
# 1.75 <class 'float'>
height = 1.75
print(height, type(height))
```

#### bool

```Bash
# bool:True(1),False(0)
# True <class 'bool'>
# 非0,非空,即为真
is_student = True
print(is_student, type(is_student))

print(bool(0))  # False
print(bool("0"))  # True
print(bool(""))  # False
print(bool([]))  # False
print(bool({"a": 1}))  # True

# True=1,False=0
print(True+False)
```

#### complex

```Bash
# complex:复数
# a是实部，b是虚部，a和b都是浮点数；
# z.real获得z的实部，
# z.imag获得z的虚部。
a=10.5
z = a + 15.5j
print(z)
print(z.rea1)
print(z.imag)
```
