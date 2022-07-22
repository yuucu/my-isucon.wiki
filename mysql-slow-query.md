

# 設定ファイル場所確認

```
mysql --help | grep my.cnf
```

こことか

```
sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```
# slow query設定

```
[mysqld]
slow_query_log      = 1
slow_query_log_file = /tmp/slow.log
long_query_time     = 1
```

# restrat 
```
sudo systemctl restart mysql
```


# slow queryがなっているかの確認

```
show variables like 'slow%';
```

