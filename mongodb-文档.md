
### 格式

{键1:值1,键2:值2,……键n:值n}

键：关键字/属性/字段名（字符串型，通常不需要加引号），值：关键字对应的取值（多种多样，如果是字符串型，需要加引号）

```sql
{
	"name":"lihua",
	"age":20,
	"hobby":"fish"
}
```

### 增删改查

```sql
-- 增

-- 增加一个文档
db.集合名.insertOne({
	"name":"lihua",
	"age":20,
	"hobby":"fish"
})

-- 增加多个文档
db.集合名.insertMany([{
	"name":"lihua",
	"age":20,
	"hobby":"fish"
},{
	"name":"lisi",
	"age":20,
	"hobby":"fish"
}])

-- 删
db.集合名.deleteMany(删除条件)

-- 有条件的删除——》删除满足特定条件的数据
-- 删除所有电影票
db.product.deleteMany({item:"电影票"})

-- 无条件的删除——》删除全部数据
-- 删除所有数据
db.product.deleteMany({})

-- 改
db.集合名.updateMany(更新的条件，更新的内容)

-- 有条件更新
-- 将电影票“英雄”的价格更新为30——》$set
db.product.updateMany({$and:[{item:"电影票"},{name:"英雄"}]},{$set:{price:30}})

-- 无条件更新:更新全部数据
-- 将所有商品涨价2块钱——》$inc
db.product.updateMany({},{$inc:{price:2}})

-- 查

-- 查询集合里的所有数据
db.集合名.find()

-- 查询满足特定条件的数据
db.集合名.find({键名:{$操作符:值}})

$eq equal =

$ne not equal !=

$gt greater than >

$gte >=

$lt less than <

$lte <=

$in in 在某个数据集合范围里

$nin not in 不在某个数据集合范围里

$and 并且

$or 或者

db.product.find({stocks:{$lt:50}})

-- 查询特定的键
db.集合名.find(查询条件,键的说明)

-- 查询所有的电影票的名字和价格(去掉_id)
db.product.find({item:"电影票"},{name:1,price:1,_id:0})

-- 查询所有商品的名字和价格
db.product.find({},{name:1,price:1,_id:0})

-- 排序显示
sort()

-- 查询所有的电影票的名字和价格，按价格升序
db.product.find({item:"电影票"},{name:1,price:1,_id:0}).sort({price:1})

-- 按价格降序
db.product.find({item:"电影票"},{name:1,price:1,_id:0}).sort({price:-1})

```