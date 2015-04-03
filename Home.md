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