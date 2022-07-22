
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