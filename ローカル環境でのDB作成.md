## 動作環境
```
$ mysql --help
mysql  Ver 8.0.19 for osx10.14 on x86_64 (Homebrew)
Copyright (c) 2000, 2020, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Usage: mysql [OPTIONS] [database]
......
```

## 実行
mysqlをインストールし、rootユーザーでログイン  
以下を実行  
```sql  
create database `medici_master`;  
create database `medici_user`;  
create user 'medici'@'localhost' identified by 'medici_local';  
alter user 'medici'@"localhost" identified with mysql_native_password by 'medici_local';  
flush privileges;  
grant all privileges on `medici_master`.* to 'medici'@'localhost';  
grant all privileges on `medici_user`.* to 'medici'@'localhost';  
flush privileges;  
```
