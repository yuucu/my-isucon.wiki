

# 導入

Debian/Ubuntu系

```
sudo apt update
sudo apt install percona-toolkit
```

RedHat系

```
sudo yum install https://repo.percona.com/yum/percona-release-latest.noarch.rpm
sudo yum install percona-toolkit
```

ソースコードから

```
cd /usr/local/bin
sudo curl -LO percona.com/get/pt-query-digest
sudo chmod +x pt-query-digest
```


# how to

```
pt-query-digest /var/log/mysql/mysql-slow.log
```