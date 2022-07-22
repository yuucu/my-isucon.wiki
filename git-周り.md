# 最初

```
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


# deploy key

https://qiita.com/tamorieeeen/items/c24f8285448b607b12dd

```
mkdir ~/.ssh
cd ~/.ssh
ssh-keygen -t ed25519
cat id_ed25519.pub
# => deploy keyに貼り付け、write accessも
```

ssh config
```
Host github.com
  HostName github.com
  IdentityFile ~/.ssh/id_rsa
  User git
```

check 
```
ssh git@github.com
```



# addした後にgitignore入れちゃうスクリプト

```
git status --porcelain | grep '^??' | cut -c4- >> .gitignore
```

# 使いそうなコピー

```
# nginx設定ファイル持ってくる
sudo cp /etc/nginx/nginx.conf .
git add nginx.conf
git commit -m "add nginx.conf"

# mysql設定ファイル持ってくる
sudo cp /etc/mysql/mysql.conf.d/mysqld.cnf .
git add mysqld.cnf
git commit -m "add mysqld.cnf"
```

