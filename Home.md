# 1.master-replication搭建
## 准备工作：

|name   |ip         |port|
|-------|:---------:|---:|
|mysql_1|192.168.1.1|3306|
|mysql_2|192.168.1.2|3306|
## 步骤
* 1.授权replication
> 执行命令`GRANT REPLICATION SLAVE ON *.* to 'mysql_2'@'192.168.1.2' identified by ‘password’;`
* 2.查询master状态
> 执行命令`show master status;`
 ![res img](http://img3.c.yinyuetai.com/others/admin/181217/0/e1c701132233f67c0ea2582d628ac10b_0x0.png)


