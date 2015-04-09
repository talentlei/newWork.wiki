## ODPS
**Create Table**
>  CREATE TABLE [IF NOT EXISTS] table_name
>  [(col_name data_type [COMMENT col_comment], ...)]
>  [COMMENT table_comment]
>  [PARTITIONED BY (col_name data_type [COMMENT col_comment], ...)]
>  [LIFECYCLE days]
>  [AS select_statement]

> CREATE TABLE [IF NOT EXISTS] table_name
>  LIKE existing_table_name

示例

> CREATE TABLE IF NOT EXISTS sale_detail(
>  shop_name     STRING,
>  customer_id   STRING,
>  total_price   DOUBLE)
> PARTITIONED BY (sale_date STRING,region STRING);    --如果没有同名表存在，创建一张分区表sale_detail

通过CREATE TABLE ... AS SELECT ... 语句创建的表不会复制分区属性，只会把源表的分区列作为目标表的一般列处理,**分区的字段也是属性**

**Drop Table**

DROP TABLE [IF EXISTS] table_name;

**Describe Table**

DESC <table_name>;

SHOW TABLES;

SHOW PARTITIONS <table_name>;

**Job操作**

通过Job提交任务

> run job <jobname>  [cron(expression)] [Parameters(name:value [,])]

查看jobs

list jobs;

show job <jobname> [from 2012-11-01] [to 2012-11-01] ;

**资源操作**

添加资源

> add file <local_file> [as alias] [comment 'cmt'][-f];
> add archive <local_file> [as alias] [comment 'cmt'][-f];
> add table <table_name> [partition <(spec)>] [as alias] [comment 'cmt'][-f];
> add jar <local_file.jar> [comment 'cmt'][-f];
> add py <local_file.py> [comment 'cmt'][-f];

删除资源

DROP RESOURCE <resource_name>;

**函数操作**

注册函数

CREATE FUNCTION <function_name> AS <package_to_class> USING <resource_list>;

说明：

function_name：UDF函数名，这个名字就是SQL中引用该函数所使用的名字。
package_to_class：如果是java UDF，这个名字就是从顶层包名一直到实现UDF类名的fully qualified class name。如果是python UDF，这个名字就是python脚本名.类名。这个名字必须用引号引起来。
resource_list：UDF所用到的资源列表，这个里面必须包括UDF代码所在的资源。如果用户代码中通过distributed cache接口读取资源文件，这个列表中还得包括udf所读取的资源文件列表。资源列表由多个资源名>组成，资源名之间由逗号(”,”)分隔。资源列表必须用引号引起来。
使用示例：假设Java UDF类org.alidata.odps.udf.examples.Lower在my_lower.jar中，创建函数my_lower：

CREATE FUNCTION test_lower AS 'org.alidata.odps.udf.examples.Lower'
    USING 'my_lower.jar';

**Set**

**导出project meta**

export <projectname> <local_path>;

show flags;

**创建视图**

> CREATE [OR REPLACE] VIEW [IF NOT EXISTS] view_name
>  [(col_name [COMMENT col_comment], ...)]
>  [COMMENT view_comment]
>  [AS select_statement]

**添加分区**

> ALTER TABLE table_name ADD [IF NOT EXISTS] PARTITION partition_spec

> partition_spec:
>  : (partition_col1 = partition_col_value1, partition_col2 = partiton_col_value2, ...)

INSERT INTO与INSERT OVERWRITE的区别是，INSERT INTO会向表或表的分区中追加数据，而INSERT OVERWRITE则会在向表或分区中插入数据前清空表中的原有数据

需要注意的是，在进行INSERT更新数据操作时，源表与目标表的对应关系依赖于在SELECT子句中列的顺序，而不是表与表之间列名的对应关系，下面的SQL语句仍然是合法的：

**注解 子查询必须要有别名。**

**连接条件，只允许AND连接的等值条件。只有在MAPJOIN中，可以使用不等值连接或者使用OR连接多个条件。并且最多支持16路JOIN操作**

