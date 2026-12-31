
```Python
# 包是模块的集合（一个包可包含多个模块）
# 包是一个目录,包含了多个.py文件

# 导入原理示例
# __init__.py的作用
一是在导入包时会自动执行文件内容，可利用此特性进行初始化操作，如加载驱动、配置资源等；二是可通过设置

# 定义包的公开接口，只有在这个列表中的模块可以被 from game import * 导入
__all__ = ['characters', 'items']

# 包初始化时执行的代码
print("游戏包已加载")

# 可以在这里定义包级别的变量或函数
VERSION = "1.0.0"

def game_info():
    return f"游戏包版本: {VERSION}"


# 多种导入方式
导入整个包：import game
导入特定模块：from game import characters
导入模块中的特定类：from game.items import Weapon
使用别名：import game.items as gi
```