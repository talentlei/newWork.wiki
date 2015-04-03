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

> DROP TABLE [IF EXISTS] table_name;