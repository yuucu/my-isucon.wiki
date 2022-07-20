
# とりあえずベンチ

1447

# もろもろgitへ入れる

~~


# alp導入

alpのインストールとnginxへのログフォーマットの設定

もう一度ベンチ流して計測

```
cat /var/log/nginx/access.log | alp ltsv -m "/api/condition/.*,/isu/.*,/api/isu/.*" --sort avg -r
```

出力

```
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
| COUNT | 1XX |  2XX  | 3XX | 4XX  | 5XX | METHOD |             URI              |  MIN  |  MAX  |   SUM   |  AVG  |  P90  |  P95  |  P99  | STDDEV | MIN(BODY) | MAX(BODY)  |  SUM(BODY)   | AVG(BODY)  |
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
| 370   | 0   | 84    | 0   | 286  | 0   | GET    | /api/isu                     | 0.212 | 3.000 | 313.477 | 0.847 | 1.004 | 1.008 | 1.012 | 0.333  | 0.000     | 4633.000   | 218787.000   | 591.316    |
| 23    | 0   | 9     | 0   | 14   | 0   | GET    | /api/trend                   | 0.036 | 1.016 | 17.075  | 0.742 | 1.008 | 1.008 | 1.016 | 0.347  | 0.000     | 4712.000   | 41457.000    | 1802.478   |
| 1     | 0   | 1     | 0   | 0    | 0   | POST   | /initialize                  | 0.464 | 0.464 | 0.464   | 0.464 | 0.464 | 0.464 | 0.464 | 0.000  | 23.000    | 23.000     | 23.000       | 23.000     |
| 173   | 0   | 115   | 0   | 58   | 0   | GET    | /api/condition/.*            | 1.000 | 2.640 | 45.764  | 0.265 | 0.692 | 1.000 | 1.004 | 0.334  | 0.000     | 6836.000   | 491738.000   | 2842.416   |
| 791   | 0   | 630   | 12  | 149  | 0   | GET    | /isu/.*                      | 1.000 | 3.004 | 199.223 | 0.252 | 0.892 | 1.000 | 1.020 | 0.355  | 0.000     | 135259.000 | 12192260.000 | 15413.729  |
| 119   | 0   | 36    | 0   | 83   | 0   | POST   | /api/auth                    | 0.004 | 2.999 | 20.471  | 0.172 | 0.716 | 1.000 | 2.996 | 0.519  | 0.000     | 19.000     | 828.000      | 6.958      |
| 55    | 0   | 51    | 0   | 4    | 0   | POST   | /api/isu                     | 0.004 | 0.236 | 5.580   | 0.101 | 0.156 | 0.180 | 0.236 | 0.045  | 15.000    | 154.000    | 7134.000     | 129.709    |
| 24    | 0   | 13    | 0   | 11   | 0   | GET    | /api/user/me                 | 0.000 | 0.848 | 1.036   | 0.043 | 0.012 | 0.120 | 0.848 | 0.169  | 21.000    | 48.000     | 734.000      | 30.583     |
| 15    | 0   | 5     | 0   | 10   | 0   | POST   | /api/signout                 | 0.000 | 0.308 | 0.416   | 0.028 | 0.068 | 0.308 | 0.308 | 0.077  | 21.000    | 21.000     | 210.000      | 14.000     |
| 68431 | 0   | 62434 | 0   | 5997 | 0   | POST   | /api/condition/.*            | 0.004 | 0.152 | 868.956 | 0.013 | 0.060 | 0.100 | 0.104 | 0.030  | 0.000     | 14.000     | 56.000       | 0.001      |
| 49    | 0   | 39    | 10  | 0    | 0   | GET    | /                            | 0.000 | 0.024 | 0.180   | 0.004 | 0.008 | 0.016 | 0.024 | 0.005  | 0.000     | 528.000    | 20592.000    | 420.245    |
| 68    | 0   | 26    | 42  | 0    | 0   | GET    | /assets/favicon.d0f5f504.svg | 0.000 | 0.024 | 0.212   | 0.003 | 0.008 | 0.020 | 0.024 | 0.006  | 0.000     | 592.000    | 15392.000    | 226.353    |
| 25    | 0   | 25    | 0   | 0    | 0   | GET    | /assets/logo_orange.svg      | 0.004 | 0.012 | 0.064   | 0.003 | 0.008 | 0.008 | 0.012 | 0.003  | 3288.000  | 3288.000   | 82200.000    | 3288.000   |
| 68    | 0   | 26    | 42  | 0    | 0   | GET    | /assets/vendor.ee7444dd.js   | 0.000 | 0.020 | 0.172   | 0.003 | 0.008 | 0.012 | 0.020 | 0.004  | 0.000     | 743417.000 | 19328842.000 | 284247.676 |
| 68    | 0   | 26    | 42  | 0    | 0   | GET    | /assets/index.23dac98b.js    | 0.000 | 0.016 | 0.164   | 0.002 | 0.008 | 0.012 | 0.016 | 0.004  | 0.000     | 26667.000  | 693342.000   | 10196.206  |
| 68    | 0   | 26    | 42  | 0    | 0   | GET    | /assets/index.144d8ca8.css   | 0.000 | 0.020 | 0.148   | 0.002 | 0.008 | 0.008 | 0.020 | 0.004  | 0.000     | 19066.000  | 495716.000   | 7289.941   |
| 68    | 0   | 26    | 42  | 0    | 0   | GET    | /assets/logo_white.svg       | 0.000 | 0.020 | 0.132   | 0.002 | 0.008 | 0.008 | 0.020 | 0.004  | 0.000     | 3285.000   | 85410.000    | 1256.029   |
| 3     | 0   | 1     | 2   | 0    | 0   | GET    | /register                    | 0.000 | 0.000 | 0.000   | 0.000 | 0.000 | 0.000 | 0.000 | 0.000  | 0.000     | 528.000    | 528.000      | 176.000    |
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
```


# mysqlのslow log設定

設定場所確認
```
mysql --help | grep my.cnf
```

一応main.go見てmysql使っているのを確認。

slowログ設定をして、再起動。 

slow queryがなっているかの確認


```
MariaDB [(none)]> show variables like 'slow%';
+---------------------+-------------------------------+
| Variable_name       | Value                         |
+---------------------+-------------------------------+
| slow_query_log      | ON                            |
| slow_query_log_file | /var/log/mysql/mysql-slow.log |
+---------------------+-------------------------------+
```


時間sortの10件だけ出してみる

```
sudo mysqldumpslow -s t -t 10 /var/log/mysql/mysql-slow.log
```

```
Reading mysql slow query log from /var/log/mysql/mysql-slow.log
Count: 2365  Time=0.13s (301s)  Lock=0.00s (0s)  Rows_sent=1.0 (2350), Rows_examined=41469.3 (98074954), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY `timestamp` DESC LIMIT N

Count: 1406  Time=0.04s (61s)  Lock=0.00s (0s)  Rows_sent=333.6 (469004), Rows_examined=15991.4 (22483934), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY timestamp DESC

Count: 7355  Time=0.01s (58s)  Lock=0.00s (0s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=0.0 (0), isucon[isucon]@localhost
  COMMIT

Count: 165377  Time=0.00s (27s)  Lock=0.00s (0s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=0.0 (0), 2users@localhost
  #

Count: 68430  Time=0.00s (17s)  Lock=0.00s (3s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=1.0 (68430), isucon[isucon]@localhost
  INSERT INTO `isu_condition`   (`jia_isu_uuid`, `timestamp`, `is_sitting`, `condition`, `message`)     VALUES ('S', 'S', N, 'S', 'S')

Count: 98  Time=0.02s (2s)  Lock=0.00s (0s)  Rows_sent=108.6 (10645), Rows_examined=7734.0 (757935), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S'      AND `timestamp` < 'S'   ORDER BY `timestamp` DESC

Count: 6906  Time=0.00s (1s)  Lock=0.00s (0s)  Rows_sent=1.0 (6906), Rows_examined=0.0 (221), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT COUNT(*) FROM `isu` WHERE `jia_isu_uuid` = 'S'

Count: 39  Time=0.01s (0s)  Lock=0.00s (0s)  Rows_sent=128.3 (5004), Rows_examined=5703.6 (222442), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY `timestamp` ASC

Count: 575  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=2.4 (1406), Rows_examined=16.5 (9493), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu` WHERE `character` = 'S'

Count: 24  Time=0.01s (0s)  Lock=0.00s (0s)  Rows_sent=2.2 (53), Rows_examined=4357.8 (104587), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S'      AND `timestamp` < 'S'   AND 'S' <= `timestamp`  ORDER BY `timestamp` DESC
```

# インデックス貼ってみる

mysqldumpslowの出力結果上の方の↓が気になったのでインデックスを貼ってみる。

```
`jia_isu_uuid` = 'S' ORDER BY `timestamp`
```

インデックス

```
ALTER TABLE isu_condition ADD INDEX jia_uu_ts_index (`jia_isu_uuid` DESC, `timestamp` DESC); 
```


# ちなみに現状のMakefile

```
NOW=`date +%Y%m%d-%H%M%S`

run:
        make restart
        cd bench && ./bench -all-addresses 127.0.0.11 -target 127.0.0.11:443 -tls -jia-service-url http://127.0.0.1:4999

restart:
        make restart_nginx
        make restart_mysql

restart_mysql:
        sudo mv /var/log/mysql/mysql-slow.log /var/log/mysql/mysql-slow.log.${NOW}
        sudo systemctl restart mysql

restart_nginx:
        sudo mv /var/log/nginx/access.log /var/log/nginx/access.log.${NOW}
        sudo systemctl restart nginx

alp:
        sudo cat /var/log/nginx/access.log | alp ltsv -m "/api/condition/.*,/isu/.*,/api/isu/.*" --sort avg -r

mysqldumpslow:
        sudo mysqldumpslow -s t -t 10 /var/log/mysql/mysql-slow.log
```