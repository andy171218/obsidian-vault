
### select&from

select 字段名 from 表名

单行命令不需要; 多行命令需要用;隔开

**例子:**

```SQL
-- 表示从world表中获取所有字段
select * from world

-- 表示从world表中获取continent,name,population这三个字段
SELECT continent,name,population FROM world 

-- 表示从world表中获取continent,name,population这三个字段的别名
SELECT continent as 内容,name as 名称,population as 人口 FROM world

-- 去重:表示,distinct 只跟在select后面,否则会报错
SELECT distinct continent,name FROM world

-- 计算字段
SELECT name,continent,population,gdp,gdp/population as 人均gdp FROM world
```

### where

- = 等于
- \> 大于 
- < 小于 
- \>= 大于等于 
- <= 小于等于 
- <>或!= 不等于 
- between "" and "" 在指定的两个值之间 (包含这两个值)条件范围筛选
- in 在指定的多个值中筛选 
- not in 不在该条件范围 
- is null 为空值 
- is not null 不为空值 
- and 逻辑运算符：与 
- or 逻辑运算符：或 
- not 逻辑运算符：非（一般与其他连用）

**例子**

```SQL
-- 搜索人口大于2亿的国家
SELECT name,continent,population,gdp,gdp/population as 人均gdp FROM world where population >= 200000000

-- 搜索德国的人口
select population,name from world where name = 'Germany'

-- 搜索德国、挪威、丹麦的人口
select population,name from world where name in ('Germany','Norway','Denmark')

-- 搜索面积在25万到30万之间的国家
select name,area from world where area between 250000 and 300000
```

### 模糊查询

```SQL
-- 搜索名称以 'C' 开头、以 'dia' 结尾的国家
select name from world where name like 'C%dia'

-- 搜索名称第二个字符是 't' 的国家
select name from world where name like '_t%'

-- 搜索名称第四个字符是 't' 的国家,且名称长度为5个字符
select name from world where name like '___t_'

-- 搜索名称中包含 'o' 字符的国家,且两个o被两个字符隔开
select name from world where name like '%o__o%'

-- 搜索包含'a'的国家
select name from world where name like '%a%'
```

### 多条件查询

```SQL
-- 搜索名称中包含三个 'a' 字符且面积大于600000的国家
select name,area from world where name like '%a%a%a%'and area >600000

-- 搜索名称中包含三个 'a' 字符且面积大于600000的国家，或者人口大于13亿且面积大于500万的国家
select name,area,population from world where name like '%a%a%a%'and area >600000 or population >1300000000 and area >5000000

-- and 优先级高于 or,或者你可以使用括号来明确优先级
select name,area,population from world where (name like '%a%a%a%'and area >600000 )or (population >1300000000 and area >5000000)

-- 搜索南美洲的国家,且人口以百万为单位
select name,population/100000 as population from world where continent= 'south america'

-- 搜索1980年除了化学和医学以外的所有信息
select * from nobel where subject not in ('chemistry','medicine') and yr=1980

-- 搜索名称中包含'a','e','i','o','u'的国家,且名称中不包含空格

select name
from world
where name like'%a%'
and name like'%e%'
and name like'%i%'
and name like '%o%'
and name like'%u%'
and name not like'% %';

-- 搜索1910年以前的医学奖获得者或2004年及以后的文学奖获得者
select * from nobel where yr <1910 and subject ='medicine' or yr>=2004 and subject = 'literature'
```

### order by

order by字段名 asc(默认升序) desc(降序)

**例子**

```SQL
-- 搜索名字以 'Sir' 开头的获奖者，按年份降序、名字升序排列
select winner,yr,subject from nobel where winner like 'Sir%' order by yr desc ,winner asc 

-- Subject in()括号内的是1，1 排在0的后面。这叫做01排序。做完这个之后，再按照 subject排序，再按照winner排序。
select winner,subject,yr from nobel where yr =1984 order by subject in('chemistry','physics') , subject,winner
```

### limit

**例子**

```SQL
-- 搜索面积最大的3个国家
select name,area from world order by area desc limit 3

-- 跳过前3个记录，显示接下来的4个记录
select name,population from world order by population desc limit 3,4
```

### 聚合函数&group by

**聚合函数** 

- AVG():返回某列的均值 
- COUNT():返回某列的行数 
- MAX():返回某列的最大值
- MIN():返回某列的最小值 
- SUM():返回某列的和

**group by** 

group by 字段名 规定依据哪个字段分组聚合

**例子**

```SQL
单独使用聚合函数:
-- 计算非洲大陆的总人口
select sum(population) as 人口总数 from world where continent = 'Africa'

-- 计算整个表的行数,如果是对某个字段进行count,那么为空值的会被忽略不计
select count(*) from world


单独使用group by:
-- 生成一列新的表格continent,然后先分区,在去重分组
select continent from world group by continent

-- 查询2013至2015年每年每个科目的获奖人数，结果按年份从大到小，人数从大到小排序
select yr,subject,count(winner) 获奖人数from nobel 
where yr between 2013 and 2015
group by yr,subject
order by yr desc,count(winner) desc

-- 计算波罗的海三国的总人口
select sum(population) from world where name in ('Estonia','Latvia', 'Lithuania')


-- 查询每个大洲和该大洲里人口数超过1千万的国家的数量

select
continent
,count(name) 'number of countries'
from world
where population >= 10000000 group by continent
```

### having

where是聚合前的过滤条件，having是聚合后的过滤条件

什么是聚合?聚合是指将多行数据合并成一行数据的过程，通常伴随着聚合函数的使用，如SUM、AVG、COUNT等。聚合函数会对一组数据进行计算，并返回一个单一的值。


**例子**

```SQL
-- 查询总人口数量至少为1亿（100000000）的大洲

select continent from world group by continent having sum(population) >= 100000000

-- 查询总人口数至少为3亿的大洲和其平均gdp，其中只有gdp高于200亿且人口数大于6000万或者gdp低于80亿且首都中含有三个a的国家的计入计算，最后按国家数从大到小排序，只显示第一行

select continent,avg(gdp) 平均gdp from world where (gdp > 20000000000 and population > 60000000) or (gdp < 8000000000 and capital like '%a%a%a%') group by continent having sum(population) >= 300000000 order by count(name) desc limit 1

-- 查询人均gdp大于3000的大洲及其人口数，仅gdp在200亿和300亿之间的国家计入计算
select continent,sum(population),sum(gdp)/sum(population) as 平均gdp from world where gdp between 20000000000 and 30000000000 group by continent having sum(gdp)/sum(population) > 3000
```

  
### 子查询

子查询本身就是一段完整的查询语句，然后用括号英文括号0包裹嵌套在主查询语句中，子查询可以多层嵌套 最常用的子查询运用在from和where子句中 越在内部的子查询越先运行

**例子**

```SQL
-- 查询出gdp高于欧洲每个国家的所有国家名，有一些国家gdp值可能为NULL，请排除这些国家
select name
from world
where gdp is not null
and gdp > (select max(gdp)from world
where continent ='Europe')

-- 查询跟阿尔及尼亚（Argentina）和澳大利亚（Australia）在同一大洲的所有国家名及其所属大洲，并按照国家名进行排序
select
name
,continentfrom world
where continent in (
    select continent
    from World
    where name in ('Argentina','Australia'))
order by name

-- 查询2017年所有在爱丁堡的选区当选议员所在选区(constituency）及其团队（party），已知爱丁堡选区编号为S14000021至S14000026，当选议员即各选区得票数最高的候选人
select
constituency
,party
from
(
    select
    constituency
    ,party
    ,Votes
    ,rank()over(partition by constituency order by votes desc) as posn 
    from ge
    where constituency between'S14000021'and'S14000026'
    and yr = 2017
)as rk
where rk.posn = 1
```