
https://github.com/tatsujin-web-performance/tatsujin-web-performance/tree/main/chapter-6


静的ファイルキャッシュ

```
 sudo vim /etc/nginx/sites-available/isucon.conf 
```

```
  location ~ ^/(favicon\.ico|css/|js/|img/) {
    root /home/isucon/private_isu/webapp/public/;
    expires 1d;
  }
```


# error メモ
```
2022/07/22 16:05:38 [error] 56472#56472: *1 open() "/home/isucon/private_isu/webapp/public/css/style.css" failed (13: Permission denied), client: 18.182.40.112, server: , request: "GET /css/style.css HTTP/1.1", host: "35.77.17.27"
```

↑ユーザのホームフォルダとかファイルの権限みる
今回に関しては、ユーザのホームフォルダに権限なかったので

```
sudo chmod 755 対象フォルダ
```

で解決



# なかったらアプリケーション側に処理任せるやつ

try_files でいける

```

  location /image/ {
          root /home/isucon/private_isu/webapp/public/;
          expires 1d;
          try_files $uri @app;
  }

  location @app {
          internal;
          proxy_pass http://localhost:8080;
  }
```

アプリケーションでは↓のpathに画像を出力していく。
```
/home/isucon/private_isu/webapp/public/
```
