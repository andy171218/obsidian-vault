
```sql

-- 列出集合列表
show collections

-- 建立集合
-- 显式创建：创建一个空集合
db.createCollection('集合名')
-- 隐式创建：在插入数据的同时创建集合
db.集合名.insertOne(参数)

-- 删除集合
db.集合名.drop()

```