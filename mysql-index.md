
# indexの種類


## 普通のindex

```
ALTER TABLE $table_name ADD INDEX $index_name($column_name);
```


## 全文検索index

```
CREATE FULLTEXT INDEX i_table_A_1 ON table_A (ft_column1) WITH PARSER ngram;
CREATE FULLTEXT INDEX i_table_A_2 ON table_A (ft_column2) WITH PARSER ngram;
```

or

```
ALTER TABLE table_A ADD FULLTEXT INDEX i_table_A_1 (ft_column1) WITH PARSER ngram;
ALTER TABLE table_A ADD FULLTEXT INDEX i_table_A_2 (ft_column2) WITH PARSER ngram;
```

検索の書き方がいつもと異なる

```
 SELECT * FROM $table_name WHERE MATCH($column_name) AGAINST ('$word1 $word2' IN BOOLEAN MODE);
```

[MySQLの全文検索で商品検索を作ってみた](https://tech.smartshopping.co.jp/mysql_fulltextindex)


## 空間index
isucon10参考

https://isucon.net/archives/55025156.html


# indexの消し方

```
DROP INDEX $index_name ON $table_name;
```


# explain

```
EXPLAIN select * from comments where post_id = 100 order by created_at desc limit 3;
```

