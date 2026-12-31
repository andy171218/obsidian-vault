
### 连接excel

安装mysql-connector-odbc-9.6.0-winx64.msi 配置ODBC:控制面板->系统和安全->管理工具->ODBC(64位)

#### csv乱码处理

- 鼠标右键点击选中的csv文件，在弹出的菜单中选择“编辑“，则系统会用文本方式（记事本）打开该csv文件 
- 打开csv文件后，进行“另存为"“操作，在弹出的界面底部位置有“编码”，修改编码方式即可：从UTF-8改成ANSI，然后保存 
- 再用Excel 打开后，显示汉字正常 
- 导入数据库的话,要求两个编码格式一样,否则会乱码(utf8)

### 连接powerbi

安装mysql-connector-net-9.6.0.msi