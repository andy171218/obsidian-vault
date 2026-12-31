
## 常见函数

#### **数学函数**

```SQL
round(x,y) --四舍五入函数

-- round函数对x值进行四舍五入，精确到小数点后y位
-- y为负值时，保留小数点左边相应的位数为0，不进行四舍五入
-- 列如：round(3.15,1)返回3.2，round(14.15,-1)返回10 
```


#### **字符串函数**

```SQL
concat(s1,s2,.) --连接字符串函数

-- concat函数返回连接参数s1、s2等产生的字符串
-- 任一参数为null时，则返回null
-- 例如：concat("My'，','SQL')返回My SQL，concat(My',null,'SQL')返回nul

replace(s,s1,s2) --替换函数
-- replace函数使用字符串s2代替s中所有的s1
-- 例如：replace("MySQLMySQL','SQL','sq|')返回MysqlMysql

left(s,n)
-- left函数返回字符串s最左边n个字符
-- left('abcdefg',3)返回abc

right(s,n)
-- right函数返回字符串s最右边n个字符
-- right('abcdefg',3)返回efg

substring(s,n,len)
-- substring函数返回字符串s从第n个字符起取长度为len的子字符串，n也可以为负值，则从倒数第n个字符起取长度为len的子字符串，没有len值则取从第n个字符起到最后一位
-- substring('abcdefg',2,3)返回bcd，substring('abcdefg'-2,3)返回fg，substring(abcdefg',2)返回bcdefg
```


#### **数据类型转换函数**

```SQL
cast(x as type)——转换数据类型的函数
-- cast函数将一个类型的x值转换为另一个类型的值
-- type参数可以填写char(n)、date、time、datetime、decimal等转换为对应的数据类型
```


#### **日期时间函数**

```SQL
year(date)、month(date)&day(date) --获取年月日的函数
-- date可以是年月日组成的日期，也可以是年月日时分秒组成的日期时间
-- year(date)返回日期格式中的年份 year('2021-08-03')返回2021
-- month(date)返回日期格式中的月份 month('2021-08-03')返回8
-- day(date)返回年日期格式中的日份 day('2021-08-03）返回3
```

#### **条件判断函数**

```SQL
if(expr,v1,v2) --根据满足不同条件，执行相应流程
-- 如果表达式expr是true返回值v1，否则返回v2
-- 例如：if(1<2,Y,N)返回Y，if(1>2,Y,N)返回N

case when
case expr when v1 then r1 [when v2 then r2] ..[else rn] end
-- 例如:case 2 when 1 then'one'when 2 then'two'else'more'end 返回two
-- case后面的值为2，与第二条分支语句when后面的值相等相等，因此返回two

case when v1 then r1 [when v2 then r2]..[else rn] end
-- 例如：casewhen1<0 then'T'else'F'end返回F
-- 1<0的结果为false，因此函数返回值为else后面的F
```

  
### 窗口函数

#### **排序窗口函数**

```SQL
-- 查询每一年S14000021选区中所有候选人所在的团体(party)和得票数(votes)，并对每一年中的所有候选人根据选票数的高低赋予名次，选票数最高则为1，第二名则为2，后续以此类推，最后根据团体(party)和年份(yr)排序
select
yr
,party
,Votes
,rank(l)over(partition by yr order by votes desc) as posn 
from ge
where constituency ='S14000021'
order by party,yr
```

#### **偏移分析函数**

```SQL
-- 查询法国和德国1月每天新增确诊人数，最后显示国家名、标准日期(2020-01-27）、当天截至时间累计确诊人数、昨天截至时间累计确诊人数、每天新增确诊人数，按照截至时间排序
select
name
date_format(whn,'%Y-%m-%d") date,confirmed 当天截至时间累计确诊人数
,lag(confirmed,1)over(partition by name order by whn) 昨天截至时间累计确诊人数
,(confirmed - lag(confirmed, 1)over(partition by name order by whn))每天新增确诊人数
from covid
where name in ('France','Germany') and month(whn) = 1 order by whn
```