# 1.master-replication搭建
## 准备工作：

|name   |ip         |port|
|-------|:---------:|---:|
|mysql_1|192.168.1.1|3306|
|mysql_2|192.168.1.2|3306|
## 步骤
* 1.授权replication
> 执行命令`GRANT REPLICATION SLAVE ON *.* to 'mysql_2'@'192.168.1.2' identified by ‘your password’;`
* 2.查询master状态
> 执行命令`show master status;`
 ![res img](http://img3.c.yinyuetai.com/others/admin/181217/0/e1c701132233f67c0ea2582d628ac10b_0x0.png)
记录下file和position值
* 3.修改repl数据库的配置文件
> 执行linux命令`vi /etc/my.cnf`修改配置文件[my.cnf]()然后重启mysql<br>
执行mysql命令<br>
`change master to master-host='192.168.1.1',master_port=3306,master_user='mysql_2', master_password='your password',master_log_file='master-bin.000002',master_log_pos=4673`<br>
执行mysql命令`start slave`
* 4.主从同步检查
> 执行mysql命令`show slave status`查看Slave_IO_Running: YES Slave_SQL_Running: YES 必须两个都为YES主从才搭建成功

# 2动态数据源

* 程序通过使用spring aop在执行数据库操作的方法作为joinPoint,在执行具体数据库操作时通过注解动态获取数据源，这样实现逻辑读写分离
> DatasourceAop切面类， DynamicDataSource动态数据源根据DynamicDataSourceHolder.getDataSouce()方法来决定使用什么数据源。

                                                                                                                                                                                                   
  

