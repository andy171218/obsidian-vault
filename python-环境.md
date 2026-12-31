
```Bash
# Windows
scoop install uv  

# Archlinux
sudo pacman -S uv

# uv的使用

# ===== Python 版本管理 ===== #
# 列出可用的 Python 版本
uv python list

# 安装指定版本
uv python install 3.11
uv python install 3.10

# 卸载版本
uv python uninstall 3.10

# 运行指定版本
uv run python xx.py
uv run -p 3.13 xx.py

# ===== 项目依赖管理 ===== #
# 初始化项目 (生成 pyproject.toml)
uv init

# 添加依赖 (记录到 pyproject.toml)
uv add requests
uv add httpx~=2.0

# 同步依赖 (安装所有依赖)
uv sync

# 卸载依赖
uv remove requests

# ===== 临时安装包 ===== #
# 仅安装包，不记录到项目
uv pip install requests
uv pip list

# ===== 命令行工具 ===== #
# 安装全局命令行工具
uv tool install ruff

# 列出已安装工具
uv tool list

# 运行工具
uv tool run ruff .

# 卸载工具
uv tool uninstall ruff

# ===== 打包 ===== #
# pyproject.toml 添加入口点
[project.scripts]
ai = "ai:main"

# 构建 wheel 包
uv build
```