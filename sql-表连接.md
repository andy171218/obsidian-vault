
#### **内连接**

select字段名 from 表名1 inner join 表名2 on 表名1.字段名 = 表名2.字段名 注意内连接inner可以省略，直接使用join默认为内连接

#### **左连接**

select 字段名 from 表名1 left join 表名2 on 表名1.字段名 =表名2.字段名

#### **右连接**

select 字段名 from 表名1 right join 表名2 on 表名1.字段名 = 表名2.字段名

**例子**

```SQL
-- 查询有球员名叫Mario进球的队伍1（team1），队伍2（team2）及球员姓名
select
team1
,team2
,player 
from game
join goal
on game.id = goal.matchid
where player like'Mario%'

-- 查询队伍1(team1）的教练是"FernandoSantos"的球队名称(teamname)、比赛日期(mdate）和赛事编号(id)
select
mdate
,teamname
,game.id 
from game
join eteam
on eteam.id = game.team1
where coach ='Fernando Santos'
```
