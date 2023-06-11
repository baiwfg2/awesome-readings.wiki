# build & run

`cmake .. -G Ninja -DWITH_DEBUG=1 -DCMAKE_INSTALL_PREFIX=/data/opt/mysql -DDOWNLOAD_BOOST=1 -DWITH_UNIT_TESTS=OFF`

`bld/bin/mysqld --initialize --user=mysql --datadir=/data/mysql-data`

它给root 分出了临时密码

启动： `bld/bin/mysqld --user=mysql --datadir=/data/mysql-data`

`bin/mysql -h 127.0.0.1 -u root -p` (在mysql.log中）

`alter user root@localhost identified by '123456';`

## **调试**

[https://dev.mysql.com/doc/refman/8.0/en/making-trace-files.html](https://dev.mysql.com/doc/refman/8.0/en/making-trace-files.html)

加 --debug 可生成trace file

永久断点是 build_show_tables_query

[https://dev.mysql.com/doc/refman/8.0/en/using-gdb-on-mysqld.html](https://dev.mysql.com/doc/refman/8.0/en/using-gdb-on-mysqld.html)

使用gdb 调试mysql技巧

推荐使用 --thread_cache_size=5

# testing

[https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_MYSQLTEST_FRAMEWORK_COMPONENTS.html](https://dev.mysql.com/doc/dev/mysql-server/latest/PAGE_MYSQLTEST_FRAMEWORK_COMPONENTS.html)

介绍了mysql-test 下各文件的命名含义

> mysqltest itself knows nothing of the t and r directories under the mysql-test directory. The use of files in those directories is a convention that is used by [[mysql-test-run.pl](http://mysql-test-run.pl/)](http://mysql-test-run.pl), which invokes mysqltest with the appropriate options for each test case to tell mysqltest where to read input and write output

![](https://cdn.nlark.com/yuque/0/2022/png/357419/1670064895846-062c8425-27c9-4971-aebc-c057d28f307b.png)

storage/heap/hp_test1.cc 中没有用 gtest ，而直接用了 main （且不在 unittests/ 下）

storage/perfschema/unittest/pfs_connect_attr-t.cc

m_string-t.cc 是在 unittest/gunit下

ninja test 似乎没没有生成所有的 *-t.cc 的二进制，可以：

`ninja m_string-t`

一直报：

![](https://cdn.nlark.com/yuque/0/2022/png/357419/1670064895831-4fe271df-e91a-41f6-8b36-55de40036b91.png)



## **运行perl脚本**

安装：

yum install perl-Memoize

yum install perl-English

yum install perl-Time

![](https://cdn.nlark.com/yuque/0/2022/png/357419/1670064895684-76d5330b-fb75-497f-a2ae-4afe959f4f20.png)

![](https://cdn.nlark.com/yuque/0/2022/png/357419/1670064895788-eb1eb505-4124-4874-925b-231b26a16e11.png)



## ## **运行innodb cases**

`./mysql-test/mysql-test-run.pl --do-test=innodb`

(不能运行 [[mysql-test-run.pl](http://mysql-test-run.pl/)](http://mysql-test-run.pl), 没设置相关环境变量)

![](https://cdn.nlark.com/yuque/0/2022/png/357419/1670064895745-e727c0fd-947f-4ab4-bb99-21d0e6a99308.png)