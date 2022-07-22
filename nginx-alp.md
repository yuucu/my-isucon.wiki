

https://github.com/tkuchiki/alp


# 導入スクリプト

/tmpフォルダとかで

```bash
#!/bin/bash

# https://github.com/tkuchiki/alp

wget https://github.com/tkuchiki/alp/releases/download/v1.0.10/alp_linux_amd64.zip
unzip alp_linux_amd64.zip
sudo install ./alp /usr/local/bin
```


# 設定ファイル場所


```
/etc/nginx/nginx.conf
```

# nginx restart

```
sudo rm /var/log/nginx/access.log
```



```
sudo systemctl restart nginx
```

# コマンド例

```
cat /var/log/nginx/access.log | alp ltsv -m "/api/condition/.*,/isu/.*,/api/isu/.*" --sort avg -r
```