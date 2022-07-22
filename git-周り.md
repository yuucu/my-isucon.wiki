

```
#!/bin/bash

REPO="TODO"

# 初期設定周り
git config --global user.name "isucon"
git config --global user.email "isucon"

# cloneとか
git init
git remote add origin $REPO
# deploy keys登録
git pull origin main
git branch -M main
```


```

# .gitignore編集して、いらないやつをaddしない
# git add hoge
git commit -m "init"
git push origin main

# nginx設定ファイル持ってくる
sudo cp /etc/nginx/nginx.conf .
git add nginx.conf
git commit -m "add nginx.conf"
git push origin main

# mysql設定ファイル持ってくる
sudo cp /etc/mysql/mysql.conf.d/mysqld.cnf .
git add mysqld.cnf
git commit -m "add mysqld.cnf"
git push origin main

```


# deploy key

https://qiita.com/tamorieeeen/items/c24f8285448b607b12dd

```
mkdir ~/.ssh
cd ~/.ssh
ssh-keygen -t rsa
cat id_rsa.pub
# => deploy keyに貼り付け、write accessも
```

ssh config
```
Host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa
  User git
```
