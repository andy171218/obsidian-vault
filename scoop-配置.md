
```PowerShell
# 创建/编辑配置文件
notepad C:\Users\andy1\Documents\PowerShell\Microsoft.PowerShell_profile.ps1

# 在里面配置
# --------------------------
# 别名/快捷命令
# --------------------------
# ====== Scoop 命令别名 ======
# 安装应用
function sin { scoop install $args }
# 卸载应用
function su { scoop uninstall $args }
# 更新所有应用
function sup { scoop update * }
# 搜索应用
function ss { scoop-search $args } 
# 查看应用信息
function sinfo { scoop info $args }
# 清理缓存
function scr { scoop cache rm * }
# 列出已安装应用
function sli { scoop list }
# 重置应用（修复损坏的安装）
function sre { scoop reset $args }
# 添加仓库
function sba { scoop bucket add $args }
# 列出仓库
function sbl { scoop bucket list }
# 删除仓库
function sbr { scoop bucket rm $args }
# 统计应用数量
function stotal { (scoop list | Measure-Object).Count }
```