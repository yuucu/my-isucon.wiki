
# とりあえずベンチ

### 初期スコア: 1447

## もろもろgitへ入れる

https://github.com/yuucu/isucon11-qualify

## alp導入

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


## mysqlのslow log設定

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

## インデックス貼ってみる

mysqldumpslowの出力結果上の方の↓が気になったのでインデックスを貼ってみる。

https://github.com/yuucu/isucon11-qualify/commit/a8335fd171347966fbe368cab74187d06eb66e9a

```
`jia_isu_uuid` = 'S' ORDER BY `timestamp`
```

インデックス

```
ALTER TABLE isu_condition ADD INDEX jia_uu_ts_index (`jia_isu_uuid` DESC, `timestamp` DESC); 
```


## ちなみに現状のMakefile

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


# 2回目ベンチ

上がってる！

```
score: 6339(6342 - 3) : pass
```

## alp


`/api/isu` が下がってそう

```
sudo cat /var/log/nginx/access.log | alp ltsv -m "/api/condition/.*,/isu/.*,/api/isu/.*" --sort avg -r
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
| COUNT | 1XX |  2XX  | 3XX | 4XX  | 5XX | METHOD |             URI              |  MIN  |  MAX  |   SUM   |  AVG  |  P90  |  P95  |  P99  | STDDEV | MIN(BODY) | MAX(BODY)  |  SUM(BODY)   | AVG(BODY)  |
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
| 59    | 0   | 9     | 0   | 50   | 0   | GET    | /api/trend                   | 0.032 | 1.020 | 52.454  | 0.889 | 1.008 | 1.012 | 1.020 | 0.271  | 0.000     | 4570.000   | 38672.000    | 655.458    |
| 1     | 0   | 1     | 0   | 0    | 0   | POST   | /initialize                  | 0.452 | 0.452 | 0.452   | 0.452 | 0.452 | 0.452 | 0.452 | 0.000  | 23.000    | 23.000     | 23.000       | 23.000     |
| 1175  | 0   | 1011  | 0   | 164  | 0   | GET    | /api/condition/.*            | 0.004 | 1.004 | 234.912 | 0.200 | 0.400 | 0.516 | 0.844 | 0.167  | 0.000     | 7183.000   | 5932061.000  | 5048.563   |
| 194   | 0   | 171   | 0   | 23   | 0   | GET    | /api/isu                     | 0.004 | 0.808 | 32.775  | 0.169 | 0.368 | 0.444 | 0.732 | 0.150  | 3.000     | 4628.000   | 473577.000   | 2441.119   |
| 1915  | 0   | 1644  | 12  | 259  | 0   | GET    | /isu/.*                      | 0.008 | 1.008 | 281.322 | 0.147 | 0.328 | 0.432 | 0.708 | 0.147  | 0.000     | 135259.000 | 30414009.000 | 15881.989  |
| 55    | 0   | 51    | 0   | 4    | 0   | POST   | /api/isu                     | 0.004 | 0.200 | 5.936   | 0.108 | 0.176 | 0.188 | 0.200 | 0.046  | 15.000    | 154.000    | 7144.000     | 129.891    |
| 57    | 0   | 31    | 0   | 26   | 0   | POST   | /api/signout                 | 0.004 | 1.004 | 3.835   | 0.067 | 0.204 | 0.331 | 1.004 | 0.152  | 21.000    | 21.000     | 525.000      | 9.211      |
| 292   | 0   | 108   | 0   | 184  | 0   | POST   | /api/auth                    | 0.004 | 0.664 | 10.427  | 0.036 | 0.080 | 0.148 | 0.352 | 0.069  | 0.000     | 19.000     | 2116.000     | 7.247      |
| 91    | 0   | 39    | 0   | 52   | 0   | GET    | /api/user/me                 | 0.000 | 0.356 | 1.968   | 0.022 | 0.052 | 0.100 | 0.356 | 0.045  | 21.000    | 45.000     | 2575.000     | 28.297     |
| 69418 | 0   | 65119 | 0   | 4299 | 0   | POST   | /api/condition/.*            | 0.004 | 0.352 | 963.256 | 0.014 | 0.040 | 0.100 | 0.104 | 0.027  | 0.000     | 14.000     | 42.000       | 0.001      |
| 61    | 0   | 61    | 0   | 0    | 0   | GET    | /assets/logo_orange.svg      | 0.004 | 0.048 | 0.356   | 0.006 | 0.012 | 0.016 | 0.048 | 0.008  | 3288.000  | 3288.000   | 200568.000   | 3288.000   |
| 119   | 0   | 62    | 57  | 0    | 0   | GET    | /assets/vendor.ee7444dd.js   | 0.004 | 0.044 | 0.680   | 0.006 | 0.016 | 0.020 | 0.036 | 0.008  | 0.000     | 743417.000 | 46091854.000 | 387326.504 |
| 119   | 0   | 62    | 57  | 0    | 0   | GET    | /assets/favicon.d0f5f504.svg | 0.000 | 0.020 | 0.568   | 0.005 | 0.016 | 0.016 | 0.020 | 0.005  | 0.000     | 592.000    | 36704.000    | 308.437    |
| 126   | 0   | 101   | 25  | 0    | 0   | GET    | /                            | 0.000 | 0.044 | 0.528   | 0.004 | 0.012 | 0.012 | 0.020 | 0.006  | 0.000     | 528.000    | 53328.000    | 423.238    |
| 119   | 0   | 62    | 57  | 0    | 0   | GET    | /assets/index.23dac98b.js    | 0.004 | 0.036 | 0.488   | 0.004 | 0.012 | 0.016 | 0.020 | 0.005  | 0.000     | 26667.000  | 1653354.000  | 13893.731  |
| 119   | 0   | 62    | 57  | 0    | 0   | GET    | /assets/logo_white.svg       | 0.004 | 0.028 | 0.436   | 0.004 | 0.008 | 0.012 | 0.028 | 0.005  | 0.000     | 3285.000   | 203670.000   | 1711.513   |
| 119   | 0   | 62    | 57  | 0    | 0   | GET    | /assets/index.144d8ca8.css   | 0.000 | 0.020 | 0.388   | 0.003 | 0.008 | 0.012 | 0.020 | 0.004  | 0.000     | 19066.000  | 1182092.000  | 9933.546   |
| 3     | 0   | 1     | 2   | 0    | 0   | GET    | /register                    | 0.000 | 0.000 | 0.000   | 0.000 | 0.000 | 0.000 | 0.000 | 0.000  | 0.000     | 528.000    | 528.000      | 176.000    |
+-------+-----+-------+-----+------+-----+--------+------------------------------+-------+-------+---------+-------+-------+-------+-------+--------+-----------+------------+--------------+------------+
```


## mysqldumpslow

上の方にあったクエリも時間下がっている & Rows_examined減っている

```
isucon@ip-172-31-1-90:~$ make mysqldumpslow
sudo mysqldumpslow -s t -t 10 /var/log/mysql/mysql-slow.log

Reading mysql slow query log from /var/log/mysql/mysql-slow.log
Count: 7459  Time=0.01s (56s)  Lock=0.00s (0s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=0.0 (0), isucon[isucon]@localhost
  COMMIT

Count: 4268  Time=0.00s (18s)  Lock=0.00s (0s)  Rows_sent=314.9 (1343982), Rows_examined=312.4 (1333331), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY timestamp DESC

Count: 68406  Time=0.00s (16s)  Lock=0.00s (2s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=1.0 (68406), isucon[isucon]@localhost
  INSERT INTO `isu_condition`   (`jia_isu_uuid`, `timestamp`, `is_sitting`, `condition`, `message`)     VALUES ('S', 'S', N, 'S', 'S')

Count: 179935  Time=0.00s (13s)  Lock=0.00s (0s)  Rows_sent=0.0 (0), Rows_examined=0.0 (0), Rows_affected=0.0 (0), 2users@localhost
  #

Count: 970  Time=0.00s (4s)  Lock=0.00s (0s)  Rows_sent=400.1 (388090), Rows_examined=400.1 (388090), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S'      AND `timestamp` < 'S'   ORDER BY `timestamp` DESC

Count: 317  Time=0.01s (2s)  Lock=0.00s (0s)  Rows_sent=742.4 (235355), Rows_examined=741.3 (234989), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY `timestamp` ASC

Count: 6923  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=1.0 (6923), Rows_examined=0.0 (238), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT COUNT(*) FROM `isu` WHERE `jia_isu_uuid` = 'S'

Count: 1475  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=2.9 (4268), Rows_examined=5.7 (8404), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu` WHERE `character` = 'S'

Count: 936  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=1.0 (922), Rows_examined=1.0 (922), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu_condition` WHERE `jia_isu_uuid` = 'S' ORDER BY `timestamp` DESC LIMIT N

Count: 1174  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=1.0 (1128), Rows_examined=0.1 (153), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT `image` FROM `isu` WHERE `jia_user_id` = 'S' AND `jia_isu_uuid` = 'S'
```

## insert数気になる

bulk出来そう -> ソースコード見てみる

## ソースコード修正

## ビルド・デプロイ

今アプリケーションがどうやって動いているかを探す。

```
$ systemctl | grep go
  isucondition.go.service                          loaded active running   isucondition.go
```

最近覚えた `systemctl cat`

```
isucon@ip-172-31-1-90:~/webapp/go$ systemctl cat isucondition.go.service
# /etc/systemd/system/isucondition.go.service
[Unit]
Description=isucondition.go
After=network.target mysql.service cloud-config.service

[Service]
WorkingDirectory=/home/isucon/webapp/go
EnvironmentFile=/home/isucon/env.sh

User=isucon
Group=isucon
ExecStart=/home/isucon/webapp/go/isucondition

Restart   = always
Type      = simple

[Install]
WantedBy=multi-user.target
```


ここの実行ファイルを置き換えればよさそう

`ExecStart=/home/isucon/webapp/go/isucondition`

そのままビルドしてみる。

```
isucon@ip-172-31-1-90:~/webapp/go$ which go
/home/isucon/local/go/bin/go
isucon@ip-172-31-1-90:~/webapp/go$ ls
go.mod  go.sum  isucondition  main.go
isucon@ip-172-31-1-90:~/webapp/go$ go build -o isucondition
isucon@ip-172-31-1-90:~/webapp/go$
```


Makefileにもこいつを追記する

```
build:
        cd webapp/go && go build -o isucondition && sudo systemctl restart isucondition.go.service
```


# 3回目ベンチ

とりあえず、関数化だけしたので動くことだけ確認する。
https://github.com/yuucu/isucon11-qualify/commit/e7c39d91fd6de78603de36da0d16e779aa481d77

??? なんかめちゃくちゃ上がったw

```
23:27:34.905357 score: 8233(8236 - 3) : pass
23:27:34.905368 deduction: 0 / timeout: 33
23:27:34.905377 <=== sendResult finish
```


# ４回目メンチ

bulk対応した

https://github.com/yuucu/isucon11-qualify/compare/e7c39d91fd6de78603de36da0d16e779aa481d77...3f8920ca29a377da893c12c24d6e7ea47917db43

```
23:58:35.640985 score: 13622(13624 - 2) : pass
```


# 5回目ベンチ

このn+1つぶす

(atcoder並に変数名がひどい)

https://github.com/yuucu/isucon11-qualify/compare/3f8920ca29a377da893c12c24d6e...eb9a9fddc4f753f75fe4b3689


```
Count: 2250  Time=0.00s (0s)  Lock=0.00s (0s)  Rows_sent=3.0 (6685), Rows_examined=5.3 (11934), Rows_affected=0.0 (0), isucon[isucon]@localhost
  SELECT * FROM `isu` WHERE `character` = 'S'
```

一発で行けた！嬉しい

```
00:19:31.027662 score: 14476(14478 - 2) : pass 
```

characterがマスターっぽい...?ので/initでメモリに載せるやつやってみる


# 6回目ベンチ

やったが、やはりボトルネックではなさそうなので、自己満

マスターかどうかもよく見てないので一旦実装はrevert

https://github.com/yuucu/isucon11-qualify/compare/eb9a9fddc4f753f75fe4b3689fb115e1c8cfa173...55a7441abd3523bc9ea2941cf76163a1069d9143


# 7回目ベンチ

下のようなふざけたコードを見つけたのでlimitつける



```
  isuLastCondition := conditions[0]

```

https://github.com/yuucu/isucon11-qualify/commit/b4c54e57b578b9912e9de68806abccab9b58edd0

```
01:02:06.098797 score: 18164(18166 - 2) : pass   
```


# 8回目

systemctlのログ見ていると、かなりログ量多そうなので、あんまり見てないし削ってみる

```
journalctl -u isucondition.go.service 
```

https://github.com/yuucu/isucon11-qualify/commit/cbb0dc5036b28f6d3e782201cef1c13b4cb8f1f4

```
01:06:43.518799 score: 21848(21850 - 2) : pass  
```


# 9回目のベンチ

https://github.com/isucon/isucon11-qualify/blob/main/docs/manual.md#%E4%BB%AE%E6%83%B3%E6%99%82%E9%96%93%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E5%BD%93%E6%97%A5%E3%81%AE%E3%82%B0%E3%83%A9%E3%83%95%E3%81%AE%E7%A2%BA%E8%AA%8D%E3%81%AB%E3%82%88%E3%82%8B%E5%8A%A0%E7%82%B9

ここを読んでグラフのデータがtimestampで絞れそうなのがわかる

indexもあるし、絞ってみる

https://github.com/yuucu/isucon11-qualify/commit/ecfc53999d10167d043145dc7bcea1fc028cb287


```
01:31:28.949901 score: 22783(22788 - 5) : pass
```