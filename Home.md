> 索引在数据库系统中起着非常重要的作用，是用于数据库快速检索出指定记录的数据结构。不同数据库对于索引的设计和使用略有不同，因此数据库索引的优化针对不同数据库系统也存在差别，本文重点阐述mysql在索引方面的优化策略和应注意的方面。

# 1 Mysql索引的类型
- **主键索引（PRIMARY KEY）**
Mysql数据库的表中可以设置主键，主键索引是随表的创建而创建的，且该索引不可删除。它是特殊的唯一索引，因为它不可为空。

- **唯一索引（UNIQUE）**
唯一索引列的值必须唯一，**但允许有空值**。如果是组合索引，则列值的组合必须唯一，创建索引的SQL语句为：
```
ALTER TABLE table_name ADD UNIQUE INDEX index_name (column1,column2,...);
CREATE UNIQUE INDEX index_name ON table_name(column1,column2,...);
```

- **普通索引（INDEX）**
这是我们碰到最常见的索引，它对于字段没有任何限制，创建SQL语句为：
```
ALTER TABLE table_name ADD INDEX index_name (column1, column2,...);
CREATE INDEX index_name ON table_name(column1,column2,...);
```

- **全文索引（FULLTEXT）**
也称全文检索，是目前搜索引擎使用的一种关键技术，以通过以下SQL语句创建：
```
ALTER TABLE table_name ADD FULLTEXT INDEX index_name (column);
CREATE FULLTEXT INDEX index_name ON table_name(column1,column2,...);
```
索引不允许更改，只能删除重建，删除索引的SQL语句为：
```
DROP INDEX index_name ON table_name;
```

# 2 数据库索引优化
## 2.1 基本原则

- **尽可能选择适合索引的列是出现在where子句中的列，或者连接子句中指定的列；**
索引并非越多越好，索引泛滥不仅无法提高查询效率，而且还占用更多的存储资源，因此索引的设计应尽可能的选择业务中被使用最频繁的条件。

- **尽可能选择基数较大的字段作为索引，效果更好；**
基数（cardinality）：是指字段值不重复值的个数，例如性别设为0和1，那么性别字段的基数就是2，换句话说该字段在所有记录中存在大量的重复，像这种字段就不适合作为索引，因为索引起不到很大作用；再比如用户表中的姓名，一般情况下重名的概率相对较小，因而基数就较大，作为索引就比较合适，因为索引起作用时，命中的范围就会很小，因此就能显著的提升检索性能。

- **使用短索引，如果对长字符串列进行索引，应该指定一个前缀长度，这样能够节省大量索引空间和提高检索速度；**
尽可能选择数值型字段作为索引，因为数值型变量长度固定，占用空间小，计算快捷；当不得已必须使用字符串型字段做索引时，则尽可能将该字段设置为固定长度，且长度尽可能短。需要特别注意的是：Mysql对于一个表创建的索引是有长度限制的，**即所有字段加起来的长度不可超过3072byte**（注：这里Mysql版本是5.7，若5.6版则是767bytes），因此我们在设计索引时切忌要把好钢用在刀刃上，发挥索引的最大价值；

- **不要过度索引**
索引需要额外的磁盘空间，并降低写操作的性能。当表内容被修改或新增记录时，索引会进行更新甚至重构，索引列越多，这个时间就会越长，因此索引的设计就显得尤为重要，多了不行，少了无法解决问题，把握这个度是关键，适合业务场景的就是最好的。

## 2.2 Mysql关于索引的重要概念
- **最左匹配原则**
最左匹配原则针对的是联合索引，意思是索引必须从左到右起作用，例如有以下联合索引：
```
INDEX index_name on test(a, b, c);
```
要想索引起作用，查询条件中必须是a、ab、ac、abc，组合的顺序可以变，但必须存在最左遍的字段（也就是字段a），如果没有a，索引就失效，这就是最左匹配原则，更多例子如下：
```
select * from test where a = 3 and b = 5 and c = 4; // 使用了a，b，c索引
select * from test where c = 4 and b = 6 and a = 3; // 同上，联合索引顺序可以打乱
select * from test where a = 3 and c = 7; // b没有用上，因此c也被阻断，只用了a的索引
select * from test where a = 3 and b > 7 and c = 3; // 遇到范围条件（>、<、between等）阻断，只用了a的索引
select * from test where b = 3 and c = 4; // 联合索引最左的a索引没在条件里，因此b和c索引都不起作用
select * from test where d = 9 and a = 3; // a索引起作用
select * from test where a > 4 and b = 7 and c = 9; // a索引起作用，但因范围阻断，b和c不起作用
select * from test where b = 3 order by a; // a和b索引都没用上
```
- **回表**
当一个索引无法满足查询需求，需要返回表中再次查询的动作称为回表。举例简单说明：
假设有个表：
`t(a PK, b KEY, c, d, e);`
其中a字段为主键，b建立普通索引，现有查询如下：
```
select * from t where b > 2;
```
Mysql中普通索引一般采用B树，在索引的叶节点会保存行的主键值，索引结构如下图所示：
![](http://47.105.57.207/wordpress/wp-content/uploads/2020/11/1-9.png)
其中绿色区域记录的是行主键值（即a的值）。而上述SQL语句中光通过b的索引是无法获得所需的所有信息的（还需要c、d、e的字段信息），因此需要根据b索引查到主键后再次回到表中查询别的信息，这就是回表。

- **索引覆盖（Index Covering）**
如果一个SQL查询不需要回表就可以获取查询的所有信息，就称为索引覆盖。

## 2.3 索引优化实战
针对索引的优化的所有出发点就是围绕让索引命中，并发挥其做大作用（快速筛选出少量数据）；尽可能减少回表；尽可能满足索引覆盖。我们从简到难，逐步抽丝剥茧，一点一点把索引吃透，之后就不会再翻车了。
参考表：tb_fund_worth表，表结构如下：

```
+------------------------------+--------------+------+-----+---------+-------+
| Field                        | Type         | Null | Key | Default | Extra |
+------------------------------+--------------+------+-----+---------+-------+
| id                           | bigint(20)   | NO   | PRI | NULL    |       |
| accumulative_net_asset_value | double       | YES  |     | NULL    |       |
| change_rate                  | double       | YES  |     | NULL    |       |
| date                         | datetime(6)  | YES  |     | NULL    |       |
| fund_code                    | varchar(255) | YES  |     | NULL    |       |
| last_for                     | int(11)      | YES  |     | NULL    |       |
| net_asset_value              | double       | YES  |     | NULL    |       |
+------------------------------+--------------+------+-----+---------+-------+
```
目前表的总记录数为8797109条：
```
mysql> select count(id) from tb_fund_worth;
+-----------+
| count(id) |
+-----------+
|   8797109 |
+-----------+
1 row in set (12.27 sec)
```
表中除了主键id以外，没有建立任何索引。

### 案例（1）：不到万不得已禁止前置模糊匹配
错误示范：
```
select * from tb_fund_worth where fund_code like '%345';
```
因为前置模糊匹配全部走的是全表扫描，即使在fund_code建立的索引也无济于事！
正确示范：
```
select * from tb_fund_worth where fund_code like '12%';
```
这才是模糊查询正确的打开方式！！

### 案例（2）：不要让索引字段参与任何计算
错误示范：
```
select * from tb_fund_worth where (last_for-3) > 4;
```
一旦字段参与计算，那么将导致表中所有字段都必须参与计算之后才能得出结果，必然全表扫描，索引失效，这时候应该将计算放在条件上，正确示范：
```
select * from tb_fund_worth where last_for > (4 + 3);
```
有一种情况特别容易忽略且非常难排查的情形是隐性转换，例如：
```
select * from tb_fund_worth where fund_code = 763562;
```
fund_code是字符串类型的字段，但其表现形式是一组数字，因此很容易出现上述的书写错误，看起来还“特别顺眼”，殊不知这里就是坑，记住一条，字符串就老老实实加上引号包起来：
```
select * from tb_fund_worth where fund_code = '763562';
```
不然就等着加班吧。

### 案例（3）：尽可能使用联合索引，但必须符合最左匹配原则
联合索引的坑很多，千言万语归于一句话：**联合索引在使用中最左侧的索引必须在查询中出现**！最左匹配的索引也称为引导列，选择引导列应尽可能遵循以下规则：
1、引导列的基数尽可能大，能尽可能快的排除不满足行；
2、尽可能根据业务需要来选择引导列，命中行数最少的作为引导列；

### 案例（4）：in、or、union均走索引
in、or、union是否走索引争论很多，可以非常明确的说它们都是走索引的，执行效率也相差无几，但从资源消耗来看（尤其是CPU资源）or消耗最大，其次是in最后是union，所以绝大多数情况下可以放心大胆的使用in，不需要担心索引问题，而应该担心SQL语句过长的问题。or如果能用in替代则尽可能替代。

### 案例（5）or的条件必须都带索引
虽然or会走索引，但是如果or的前后有一个没有索引，则会走全表扫描，切记！
```
select * from tb_fund_worth where b = 3 or c > 4;
```
如果c没有建索引，那么即使b有索引也照样全表扫描，这是or在使用过程中经常被误认为不走索引的根本原因。
### 案例（6）谨慎使用反向条件
反向条件包括有：<>、!=、not like、not exists、not in，网上有大量关于反向条件不走索引的网文，也对也不全对，对于版本老的Mysql，确实是不走索引的，但对于较新版本（例如5.7以后版本），也会走索引，如：
```
mysql> explain select SQL_NO_CACHE  count(id) from tb_fund_worth where last_for !=0;
+----+-------------+---------------+------------+-------+-----------------+-----------------+---------+------+---------+----------+--------------------------+
| id | select_type | table         | partitions | type  | possible_keys   | key             | key_len | ref  | rows    | filtered | Extra                    |
+----+-------------+---------------+------------+-------+-----------------+-----------------+---------+------+---------+----------+--------------------------+
|  1 | SIMPLE      | tb_fund_worth | NULL       | range | idx_on_last_for | idx_on_last_for | 5       | NULL | 3143369 |   100.00 | Using where; Using index |
+----+-------------+---------------+------------+-------+-----------------+-----------------+---------+------+---------+----------+--------------------------+
1 row in set, 2 warnings (0.00 sec)
```
上图看得明白，索引类型为range，虽然级别差一点，但确实走了索引。为什么要谨慎使用，就是为了兼容性，确保万一部署在低版本数据库时出现问题。
反向条件通常优化为正向或者范围条件，例如：
```
#反例
select * from tb_fund_worth where last_for != 0;
#正例
select * from tb_fund_worth where last_for > 0 and last_for < 0;
```
```
#反例
select * from tb_fund_worth where last_for not in(0, 1, 2);
#正例
select * from tb_fund_worth where last_for in(4,5,6,7,8,9);
```
### 案例（7）尽可能满足索引覆盖
索引覆盖可以大幅提升查询性能，因为回表开销很大，这就是为什么不建议使用`select * `的原因，每次尽可能返回确定的字段，且这些字段尽可能在一组索引里。
反例：
```
select * from tb_fund_worth where fund_code = '123456';
```
正例：
```
select id, fund_code from tb_fund_worth where fund_code = '123456';
```
但覆盖索引往往难以满足业务需求，例如我们经常会根据编码查询基金的净值：
```
select id, fund_code, net_asset_value from tb_fund_worth where fund_code = '123456';
```
这时候由于需要获取net_asset_value，就必须回表查询，若确实业务特别频繁，则可以通过建立联合索引来解决：
```
create index idx_on_code_and_value on tb_fund_worth(fund_code, net_asset_value);
```
这样就满足了业务需求还不需要回表。

### 案例（8）避免索引泛滥
千万不要学会用锤子后看到什么都像钉子，索引本身开销也很大，索引的泛滥会直接影响记录的插入、删除和变更的效率，因为所有针对记录的修改都会触发索引更新，甚至重建，因此索引的使用一定需要结合业务需求有针对性的设计和使用。不能为了避免回表把所有字段都建立索引，那不仅无法提升效率，还会大大的降低性能。
