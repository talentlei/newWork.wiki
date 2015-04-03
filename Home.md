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

SQL内建函数
数学运算函数
ABS

函数定义：

DOUBLE ABS(DOUBLE number)
BIGINT ABS(BIGINT number)
DECIMAL ABS(DECIMAL number)
用途：返回绝对值。

参数说明
number: Double或bigint类型，输入为bigint时返回bigint，输入为double时返回double类型，输入decimal类型时返回decimal类型。若输入为string类型会隐式转换到double类型后参与运算，其它类型抛异常。
返回值：Double或者bigint类型，取决于输入参数的类型。若输入为null，返回null。

注解 当输入bigint类型的值超过bigint的最大表示范围时，会返回double类型，这种情况下可能会损失精度。
示例：

abs(null) =  null
abs(-1) = 1
abs(-1.2) = 1.2
abs("-2") = 2.0
abs(122320837456298376592387456923748) = 1.2232083745629837e32
下面是一个完整的ABS函数在SQL中使用的例子，其他内建函数(除窗口函数、聚合函数外)的使用方式与其类似，不再一一举例：

SELECT ABS(id) FROM tbl1;
  -- 取tbl1表内id字段的绝对值
ACOS

函数定义：

DOUBLE ACOS(DOUBLE number)
DECIMAL ACOS(DECIMAL number)
用途：计算number的反余弦函数。

参数说明
number: Double或Decimal类型， -1≤number≤1。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型，值域在0 ~ π 之间。若number为NULL，返回NULL。

示例：

acos("0.87") = 0.5155940062460905
acos(0) = 1.5707963267948966
ASIN

函数定义：

DOUBLE ASIN(DOUBLE number)
DECIMAL ASIN(DECIMAL number)
用途：反正弦函数。

参数说明
number: Double或Decimal类型， -1≤number≤1。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型，值域在-π/2 ~π/2之间。若number为NULL，返回NULL。

示例：

asin(1) = 1.5707963267948966
asin(-1) = -1.5707963267948966
ATAN

函数定义：

DOUBLE ATAN(DOUBLE number)
DECIMAL ATAN(DECIMAL number)
用途：反正切函数。

参数说明
number: Double或Deciaml类型，若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型，值域在-π/2 ~π/2之间。若number为NULL，返回NULL。

示例：

atan(1) = 0.7853981633974483
atan(-1) = -0.7853981633974483
CEIL

函数定义：

BIGINT CEIL(DOUBLE value)
BIGINT CEIL(DECIMAL value)
用途:返回不小于输入值value的最小整数

参数说明
value: Double或Decimal类型, 若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Bigint类型。任一输入为NULL，返回NULL。

示例：

ceil(1.1) = 2
ceil(-1.1) = -1
CONV

函数定义：

STRING CONV(STRING input, BIGINT from_base, BIGINT to_base)
用途:进制转换函数

参数说明
input: 以string表示的要转换的整数值，接受bigint, double的隐式转换。
from_base,to_base，以十进制表示的进制的值，可接受的的值为2,8,10,16。接受string,double,decimal的隐式转换。
from_base,to_base，以十进制表示的进制的值，可接受的的值为2,8,10,16。接受string,double,decimal的隐式转换。
返回值：String类型。任一输入为NULL，返回NULL。 转换过程以64位精度工作，溢出时报异常。 输入如果是负值，即以’-‘开头，报异常。如果输入的是小数，则会转为整数值后进行进制转换，小数部分会被舍弃。

示例

conv('1100',2,10) = '12'
conv('1100',2,16) = 'c'
conv('ab', 16, 10) = '171'
conv('ab', 16, 16) = 'ab'
COS

函数定义：

DOUBLE COS(DOUBLE number)
DECIMAL COS(DECIMAL number)
用途：余弦函数，输入为弧度值。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

示例：

cos(3.1415926/2)=2.6794896585028633e-8
cos(3.1415926)=0.9999999999999986
COSH

函数定义：

DOUBLE COSH(DOUBLE number)
DECIMAL COSH(DECIMAL number)
用途：双曲余弦函数。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

COT

函数定义：

DOUBLE COT(DOUBLE number)
DECIMAL COT(DECIMAL number)
用途：余切函数，输入为弧度值。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

EXP

函数定义：

DOUBLE EXP(DOUBLE number)
DECIMAL EXP(DECIMAL number)
用途:指数函数。返回number的指数值。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值:Double或Decimal类型。若number为NULL，返回NULL。

FLOOR

函数定义：

BIGINT FLOOR(DOUBLE number)
BIGINT FLOOR(DECIMAL number)
用途：向下取整，返回比number小的整数值。

参数说明
number: Double或Decimal类型，若输入为string类型或bigint型会隐式转换到double类型后参与运算，其他类型抛异常
返回值：返回Bigint类型。若number为NULL，返回NULL。

示例

floor(1.2)=1
floor(1.9)=1
floor(0.1)=0
floor(-1.2)=-2
floor(-0.1)=-1
floor(0.0)=0
floor(-0.0)=0
LN

函数定义：

DOUBLE LN(DOUBLE number)
DECIMAL LN(DECIMAL number)
用途：返回number的自然对数。

参数说明
number: Double或Decimal类型，若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。若number为NULL返回NULL, 若number为负数或零，则抛异常。
返回值：Double或Decimal类型。

LOG

函数定义：

DOUBLE LOG(DOUBLE base, DOUBLE x)
DECIMAL LOG(DECIMAL base, DECIMAL x)
用途：返回以base为底的x的对数。

参数说明
base: Double或Decimal类型, 若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
x: Double或Decimal类型，若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值: Double或Decimal类型的对数值，若base和x中存在NULL，则返回NULL；若base和x中某一个值为负数或0，会引发异常；若base为1（会引发一个除零行为）也会引发异常。

POW

函数定义：

DOUBLE POW(DOUBLE x, DOUBLE y)
DECIMAL POW(DECIMAL x, DECIMAL y)
用途：返回x的y次方，即x^y。

参数说明：
X: Double或Decimal类型, 若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
Y: Double或Decimal类型, 若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。 若x或y为NULL，则返回NULL

RAND

函数定义：

DOUBLE RAND(BIGINT seed)
DECIMAL RAND(DECIMAL seed)
用途：以seed为种子返回double或decimal类型的随机数，返回值区间是的0～1.

参数说明
seed:Bigint类型，随机数种子，决定随机数序列的起始值
返回值：Double或Decimal类型。

ROUND

函数定义：

DOUBLE round(DOUBLE number, [BIGINT decimal_places])
DECIMAL round(DECIMAL number, [BIGINT decimal_places])
用途：四舍五入到指定小数点位置。

参数说明
number: Double或Decimal类型，若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
decimal_place: Bigint类型常量，四舍五入计算到小数点后的位置，其他类型参数会引发异常. 如果省略表示四舍五入到个位数。 默认值为0.
返回值：返回Double或Decimal类型。若number或decimal_places为NULL，返回NULL。

注解 decimal_places可以是负数。负数会从小数点向左开始计数，并且不保留小数部分；如果decimal_places超过了整数部分长度，返回0.
示例：

round(125.315) = 125.0
round(125.315, 0) = 125.0
round(125.315, 1) = 125.3
round(125.315, 2) = 125.32
round(125.315, 3) = 125.315
round(-125.315, 2) = -125.32
round(123.345, -2) = 100.0
round(null) = null
round(123.345, 4) = 123.345
round(123.345, -4) = 0.0
SIN

函数定义：

DOUBLE SIN(DOUBLE number)
DECIMAL SIN(DECIMAL number)
用途：正弦函数，输入为弧度值。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

SINH

函数定义：

DOUBLE SINH(DOUBLE number)
DECIMAL SINH(DECIMAL number)
用途：双曲正弦函数。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

SQRT

函数定义：

DOUBLE SQRT(DOUBLE number)
DECIMAL SQRT(DECIMAL number)
用途:计算平方根。

参数说明
number: Double或Decimal类型，必须大于0。小于0时引发异常。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：返回double或decimal类型。若number为NULL，返回NULL。

TAN

函数声明:

DOUBLE TAN(DOUBLE number)
DECIMAL TAN(DECIMAL number)
用途：正切函数，输入为弧度值。

参数说明
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值：Double或Decimal类型。若number为NULL，返回NULL。

TANH

函数声明:

DOUBLE TANH(DOUBLE number)
DECIMAL TANH(DECIMAL number)
用途：双曲正切函数。

参数说明：
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
返回值: Double或Decimal类型。若number为NULL，返回NULL。

TRUNC

函数声明:

DOUBLE TRUNC(DOUBLE number[, BIGINT decimal_places])
DECIMAL TRUNC(DECIMAL number[, BIGINT decimal_places])
用途：将输入值number截取到指定小数点位置。

参数说明：
number:Double或Decimal类型，若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。
decimal_places: Bigint类型常量，要截取到的小数点位置，其他类型参数会隐式转为bigint，省略此参数时默认到截取到个位数。
返回值：返回值类型为Double或Decimal。若number或decimal_places为NULL，返回NULL。

注解
掉的部分补0。
decimal_places可以是负数，负数会从小数点向左开始截取，并且不保留小数部分；如果decimal_places超过了整数部分长度，返回0.
示例：

trunc(125.815) = 125.0
trunc(125.815, 0) =125.0
trunc(125.815, 1) = 125.8
trunc(125.815, 2) = 125.81
trunc(125.815, 3) = 125.815
trunc(-125.815, 2) = -125.81
trunc(125.815, -1) = 120.0
trunc(125.815, -2) = 100.0
trunc(125.815, -3) = 0.0
trunc(123.345, 4) = 123.345
trunc(123.345, -4) = 0.0
字符串处理函数
CHAR_MATCHCOUNT

函数声明:

BIGINT CHAR_MATCHCOUNT(STRING str1, STRING str2)
用途：用于计算str1中的每个字符在str2中出现的次数总和。

参数说明
str1, str2: String类型，必须为有效的UTF-8字符串，如果对比中发现有无效字符则函数返回负值。
返回值：Bigint类型。任一输入为NULL返回NULL。

示例：

char_matchcount('abd', 'aabc') = 2
  -- str1中得两个字符串'a', 'b'在str2中出现过
CHR

函数声明:

STRING CHR(BIGINT ascii)
用途：将给定ASCII码ascii转换成字符。

参数说明：
ascii: Bigint类型ASCII值,若输入为string、decimal类型或double类型会隐式转换到bigint类型后参与运算，其它类型抛异常。
返回值：String类型。参数范围是0~255，超过此范围会引发异常。输入值为NULL返回NULL。

CONCAT

函数声明:

STRING CONCAT(STRING a, STRING b...)
用途：返回值是将参数中的所有字符串连接在一起的结果。

参数说明：
a,b等为String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值：String类型。如果没有参数或者某个参数为NULL，结果均返回NULL。

示例：

concat('ab','c') = 'abc'
concat() = NULL
concat('a', null, 'b') = NULL
GET_JSON_OBJECT

函数声明:

STRING GET_JSON_OBJECT(STRING json,STRING path)
用途：在一个标准json字符串中，按照path抽取指定的字符串.

参数说明：
json:String类型，标准的json格式字符串。
path:String类型，用于描述在json中的path，以$开头。
返回值：String类型

注解
如果json为空或者非法的json格式，返回NULL
如果path为空或者不合法（json中不存在）返回NULL
如果json合法，path也存在则返回对应字符串
示例：

$ : Root object
. : Child operator
[] : Subscript operator for array
* : Wildcard for []
EXAMPLE 1：
+----+
 json
+----+
{"store":
  {"fruit":\[{"weight":8,"type":"apple"},{"weight":9,"type":"pear"}],
     "bicycle":{"price":19.95,"color":"red"}
  },
  "email":"amy@only_for_json_udf_test.net",
  "owner":"amy"
}
+----+
The fields of the json object can be extracted using these queries:
odps> SELECT get_json_object(src_json.json, '$.owner') FROM src_json;
amy

odps> SELECT get_json_object(src_json.json, '$.store.fruit\[0]') FROM src_json;
{"weight":8,"type":"apple"}

odps> SELECT get_json_object(src_json.json, '$.non_exist_key') FROM src_json;
NULL
EXAMPLE 2：
get_json_object('{"array":[[aaaa,1111],[bbbb,2222],[cccc,3333]]}','$.array[1].[1]') = "2222"
get_json_object('{"aaa":"bbb","ccc":{"ddd":"eee","fff":"ggg","hhh":["h0","h1","h2"]},"iii":"jjj"}','$.ccc.hhh[*]') = "["h0","h1","h2"]"
get_json_object('{"aaa":"bbb","ccc":{"ddd":"eee","fff":"ggg","hhh":["h0","h1","h2"]},"iii":"jjj"}','$.ccc.hhh[1]') = "h1"
INSTR

函数声明:

BIGINT INSTR(STRING str1, STRING str2[, BIGINT start_position[, BIGINT nth_appearance]])
用途：计算一个子串str2在字符串str1中的位置.

参数说明：
str1:String类型，搜索的字符串，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
str2:String类型， 要搜索的子串，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算, 其它类型报异常。
start_position:Bigint类型，其它类型会抛异常，表示从str1的第几个字符开始搜索，默认起始位置是第一个字符位置1。开始位置如果小于等于0会引发异常。
nth_appearance:Bigint类型，大于0，表示子串在字符串中的第nth_appearance次匹配的位置，如果nth_appearance为其它类型或小于等于0会抛异常。
返回值：Bigint类型

注解
如果在str1中未找到str2，返回0.
任一输入参数为NULL返回NULL
如果str2为空串时总是能匹配成功， 因此instr(‘abc’,’‘) 会返回1
示例：

instr('Tech on the net', 'e') = 2
instr('Tech on the net', 'e', 1, 1) = 2
instr('Tech on the net', 'e', 1, 2) = 11.
instr('Tech on the net', 'e', 1, 3) = 14.
IS_ENCODING

函数声明:

BOOLEAN IS_ENCODING(STRING str, STRING from_encoding, STRING to_encoding)
用途：判断输入字符串str是否可以从指定的一个字符集from_encoding转为另一个字符集to_encoding。可用于判断输入是否为’乱码’, 通常的用法是将from_encoding设为’utf-8’,to_encoding设为’gbk’。

参数说明：
str:String类型，输入为NULL返回NULL。空字符串则可以被认为属于任何字符集。
from_encoding, to_encoding: String类型，源及目标字符集。输入为NULL返回NULL。
返回值：Boolean类型, 如果str能够成功转换，则返回true，否则返回false

示例：

is_encoding('测试','utf-8','gbk') = true
is_encoding('測試','utf-8','gbk') = true
     -- gbk字库中有这两个繁体字
is_encoding('測試','utf-8','gb2312') = false
     -- gb2312库中不包括这两个字
IP2REGION

函数声明:

ip2region(ip, region_level)
用途：根据ip地址取相应的城市地址.

参数说明：
ip:String类型，其它类型报异常，ip格式如192.168.0.1，每段的值在0-255之间，非法的ip返回NULL。
region_level: String类型，指定返回地址的级别 * country – 国家 * province – 省 * city – 市 * district – 县/区 * school – 学校，如果是教育网的IP，则返回学校
返回值：String类型，地区名称。当给定IP找不到相应记录时，返回NULL。如果有符合条件的多条记录，只返回一条。

注解 此函数依赖于字典文件ip_region_dict,字典内容由PE维护。当前字典中是用”-“表示内容不存在，因此当字典中的值为”-“时，会返回NULL.
KEYVALUE

函数声明:

KEYVALUE(STRING srcStr，STRING split1，STRING split2， STRING key)
KEYVALUE(STRING srcStr， STRING key) //split1 = ";"，split2 = ":"
用途: 将srcStr按split1分成key-value对，按split2将key-value对分开，返回key所对应的value

参数说明
srcStr 输入待拆分的字符串
key 指定返回第几个字符串
split1, split2 拆分的字符串，只有两个参数时，默认split1为’;’, split2为’:’。当某个被split1拆分后的字符串中有多个split2时，返回结果未定义；
返回值: string
Split1或split2 为NULL时，返回NULL.
srcStr,key为NULL或者没有匹配的key时，返回NULL
如果有多个key-value匹配，返回第一个匹配上的key对应的value
示例：

keyvalue('0:1\;1:2', 1) = '2'
keyvalue("\;decreaseStore:1\;xcard:1\;isB2C:1\;tf:21910\;cart:1\;shipping:2\;pf:0\;market:shoes\;instPayAmount:0\;", "\;",":","tf") = "21910"
keyvalue("阿里云=飞天=2;飞天=数据平台", ";","=", "阿里云") 返回未知结果，请用户避免这种用法
注解 如果从console输入时字符串中有分号，应该用;转义。该函数行为是实现成与taobao hive里的UDF一致，如果在taobao hive里的UDF行为有改动，请联系产品经理。
LENGTH

命令格式：

BIGINT LENGTH(STRING str)
用途：返回字符串str的长度。

参数说明：
str: String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值：Bigint类型。若str是NULL返回NULL。如果str非UTF-8编码格式，返回-1。

示例

length('hi! 中国') = 6
LENGTHB

函数声明:

BIGINT LENGTHB(STRING str)
用途：返回字符串str的以字节为单位的长度。

参数说明：
str: String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值：Bigint类型。若str是NULL返回NULL。

示例

lengthb('hi! 中国') = 10
MD5

函数声明:

STRING MD5(STRING value)
用途: 计算输入字符串value的md5值

参数说明：
value: String类型，如果输入类型是bigint, decimal, double, datetime会隐式转换成string类型参与运算，其它类型报异常。输入为NULL，返回NULL。
返回值：String类型。

PARSE_URL

函数声明:

STRING PARSE_URL(STRING url, STRING part[,STRING key])
用途：对url的解析，按key提取信息。

参数说明:

- url或part为NULL则返回NULL，url为无效抛异常。
- part：String 类型，支持HOST, PATH, QUERY, REF, PROTOCOL, AUTHORITY, FILE, 和 USERINFO，不区分大小写，不在此范围抛异常
- 当part为QUERY时根据key的值取出在query string中的value值，否则忽略key参数。
返回值：String类型。

示例：

url = file://username:password@example.com:8042/over/there/index.dtb?type=animal&name=narwhal#nose

parse_url('url', 'HOST') = "example.com"
parse_url('url', 'PATH') = "/over/there/index.dtb"
parse_url('url', 'QUERY') = "type=animal&name=narwhal"
parse_url('url', 'QUERY', 'name') = "narwhal"
parse_url('url', 'REF') = "nose"
parse_url('url', 'PROTOCOL') = "file"
parse_url('url', 'AUTHORITY') = "username:password@example.com:8042"
parse_url('url', 'FILE') = "/over/there/index.dtb?type=animal&name=narwhal"
parse_url('url', 'USERINFO') = "username:password"
REGEXP_EXTRACT

函数声明:

STRING REGEXP_EXTRACT(STRING source, STRING pattern[, BIGINT occurrence])
用途: 将字符串source按照pattern正则表达式的规则拆分，返回第occurrence个group的字符。

参数说明：
source: String类型，待搜索的字符串。
pattern: String类型常量，pattern为空串时抛异常, pattern中如果没有指定group，抛异常。
occurrence: Bigint类型，必须>=0，其它类型或小于0时抛异常，不指定时默认为1，表示返回第一个group。若occurrence = 0，返回满足整个pattern的子串。
返回值：String类型，任一输入为NULL返回NULL。

示例：

regexp_extract('foothebar','foo(.*?)(bar)', 1) = the
regexp_extract('foothebar','foo(.*?)(bar)', 2) = bar
regexp_extract('foothebar','foo(.*?)(bar)', 0) = foothebar

regexp_extract('foothebar','foothebar')
   -- 异常返回，pattern中没有指定group
REGEXP_INSTR

命令格式：

BIGINT REGEXP_INSTR(STRING source, STRING pattern[, BIGINT start_position[, BIGINT nth_occurrence[, BIGINT return_option]])
用途：返回字符串source从start_position开始, 和pattern第n次（nth_occurrence）匹配的子串的 起始/结束 位置。 任一输入参数为NULL时返回NULL。

参数说明
source: String类型，待搜索的字符串。
pattern: String类型常量，pattern为空串时抛异常。
start_position:Bigint类型,搜索的开始位置。不指定时默认值为1，其它类型或小于等于0的值会抛异常。
nth_occurrence: Bigint类型，不指定时默认值为1， 表示搜索第一次出现的位置。小于等于0或者其它类型抛异常。
return_option: Bigint类型，值为0或1， 其它类型或不允许的值会抛异常。0表示返回匹配的开始位置，1表示返回匹配的结束位置。
返回值：Bigint类型。视return_option指定的类型返回匹配的子串在source中的开始或结束位置。

示例：

regexp_instr("i love www.taobao.com", "o[[:alpha:]]{1}",3, 2) = 14
REGEXP_REPLACE

函数声明:

STRING REGEXP_REPLACE(STRING source, STRING pattern, STRING replace_string[, BIGINT occurrence])
用途: 将source字符串中第occurrence次匹配pattern的子串替换成指定字符串replace_string后返回。

参数说明
source: String类型，要替换的字符串。
pattern: String类型常量，要匹配的模式，pattern为空串时抛异常。
replace_string:String类型，将匹配的pattern替换成的字符串。
occurrence: Bigint类型，必须大于等于0，表示将第几次匹配替换成replace_string，为0时表示替换掉所有的匹配子串。其它类型或小于0抛异常。可缺省，默认值为0。
返回值:String类型，当引用不存在的组时，不进行替换。当输入source, pattern, occurrence参数为NULL时返回NULL，若replace_string为NULL且pattern有匹配，返回NULL，replace_string为NULL但pattern不匹配，则返回原串 。

注解 当引用不存在的组时，行为未定义。
示例：

regexp_replace("123.456.7890","([[:digit:]]{3})\\.([[:digit:]]{3})\\.([[:digit:]]{4})","(\\1)\\2-\\3",0) = "(123)456-7890"
regexp_replace("abcd","(.)","\\1 ",0) = "a b c d "
regexp_replace("abcd","(.)","\\1 ",1) = "a bcd"
regexp_replace("abcd","(.)","\\2",1) = "abcd"
    -- 因为pattern中只定义了一个组，引用的第二个组不存在，请避免这样使用，引用不存在的组的结果未定义。
regexp_replace("abcd","(.*)(.)$","\\2",0) = "d"
regexp_replace("abcd","a","\\1",0) = "bcd"
    -- 因为在pattern中没有组的定义，所以\1引用了不存在的组，请避免这样使用，引用不存在的组的结果未定义。
REGEXP_SUBSTR

函数声明:

STRING REGEXP_SUBSTR(STRING source, STRING pattern[, BIGINT start_position[, BIGINT nth_occurrence]])
用途: 从start_position位置开始，source中第nth_occurrence次匹配指定模式pattern的子串。

参数说明
source: String类型，搜索的字符串。
pattern: String类型常量，要匹配的模型，pattern为空串时抛异常。
start_position: Bigint，必须大于0。其它类型或小于等于0时抛异常，不指定时默认为1， 表示从source的第一个字符开始匹配。 不指定时默认为1， 表示从source的第一个字符开始匹配。
nth_occurrence:Bigint，必须大于0，其它类型或小于等于0时抛异常。不指定时默认为1，表示返回第一次匹配的子串。不指定时默认为1，表示返回第一次匹配的子串。
返回值: String类型。任一输入参数为NULL返回NULL。没有匹配时返回NULL。

示例：

regexp_substr ("I love aliyun very much", "a[[:alpha:]]{5}") = "aliyun"
regexp_substr('I have 2 apples and 100 bucks!','[[:blank:]][[:alnum:]]*',1,1) = " have"
regexp_substr('I have 2 apples and 100 bucks!','[[:blank:]][[:alnum:]]*',1,2) = " 2"
REGEXP_COUNT

函数声明:

BIGINT REGEXP_COUNT(STRING source, STRING pattern[, BIGINT start_position])
用途: 计算source中从start_position开始，匹配指定模式pattern的子串的次数。

参数说明
source: String类型，搜索的字符串, 其它类型报异常。
pattern: String类型常量，要匹配的模型，pattern为空串时抛异常,其它类型报异常。
start_position: Bigint类型，必须大于0。其它类型或小于等于0时抛异常，不指定时默认为1，表示从source的第一个字符开始匹配。
返回值: Bigint类型。没有匹配时返回0。任一输入参数为NULL返回NULL。

示例：

regexp_count('abababc', 'a.c') = 1
regexp_count('abcde', '[[:alpha:]]{2}', 3) = 1
SPLIT_PART

函数声明:

STRING SPLIT_PART(STRING str, STRING separator, BIGINT start[, BIGINT end])
用途: 依照分隔符separator拆分字符串str，返回从第start部分到第end部分的子串(闭区间)。

参数说明：
Str：String类型，要拆分的字符串。如果是bigint, decimal, double, datetime类型会隐式转换到string类型后参加运算，其它类型报异常。
Separator：String类型常量，拆分用的分隔符，可以是一个字符，也可以是一个字符串，其它类型会引发异常。
start:Bigint类型常量，必须大于0。非常量或其它类型抛异常。返回段的开始编号(从1开始)，如果没有指定end，则返回start指定的段。
end: Bigint类型常量，大于等于start，否则抛异常。返回段的截止编号，非常量或其他类型会引发异常。可省略，缺省时表示最后一部分。
返回值: String类型。若任意参数为NULL，返回NULL；若separator为空串，返回原字符串str.

注解
如果separator不存在于str中，且start指定为1，返回整个str。 若输入为空串，输出为空串。
如果start的值大于切分后实际的分段数，例如：字符串拆分完有6个片段，但start大于6，返回空串’‘。
若end大于片段个数，按片段个数处理。
示例：

split_part('a,b,c,d',',',1) = 'a'
split_part('a,b,c,d',',',1,2) = 'a,b'
split_part('a,b,c,d',',',10) =  ''
SUBSTR

函数声明:

STRING SUBSTR(STRING str, BIGINT start_position[, BIGINT length])
用途: 返回字符串str从start_position开始长度为length的子串。

参数说明
str: String类型，若输入为bigint, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
start_position: Bigint类型，当start_position为负数时表示开始位置是从字符串的结尾往前倒数，最后一个字符是-1，起始位置为1。其它类型抛异常。
length: Bigint类型，大于0，其它类型或小于等于0抛异常。子串的长度。
返回值: String类型。若任一输入为NULL，返回NULL。

注解 当length被省略时，返回到str结尾的子串。
示例

substr("abc", 2) = "bc"
substr("abc", 2, 1) = "b"
TOLOWER

函数声明:

STRING TOLOWER(STRING source)
用途：输出英文字符串source对应的小写字符串。

参数说明
source: String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值: String类型。输入为NULL时返回NULL。

示例：

tolower("aBcd") = "abcd"
tolower("哈哈Cd") = "哈哈cd"
TOUPPER

函数声明:

STRING TOUPPER(STRING source)
用途：输出英文字符source串对应的大写字符串。

参数说明
source: String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值：String类型。输入为NULL时返回NULL。

示例：

toupper("aBcd") = "ABCD"
toupper("哈哈Cd") = "哈哈CD"
TO_CHAR

函数声明:

STRING TO_CHAR(BOOLEAN value)
STRING TO_CHAR(BIGINT value)
STRING TO_CHAR(DECIMAL value)
STRING TO_CHAR(DOUBLE value)
用途:将Boolean类型、bigint类型、decimal类型或者double类型转为对应的string类型表示

参数说明
value:可以接受boolean类型、bigint类型或者double类型输入，其它类型抛异常。对datetime类型的格式化输出请参考 TO_CHAR 。
返回值: String类型。如果输入为NULL，返回NULL。

示例:

to_char(123) = '123'
to_char(true) = 'TRUE'
to_char(1.23) = '1.23'
to_char(null) = NULL
TRIM

函数声明:

STRING trim(STRING str)
用途: 将输入字符串str去除左右空格。

参数说明
str：String类型，若输入为bigint, decimal, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值: String类型。输入为NULL时返回NULL。

URL_ENCODE

函数声明：

STRING URL_ENCODE(STRING input[, STRING encoding])
用途：将输入字符串编码为application/x-www-form-urlencoded MIME格式，规范参考: http://zh.wikipedia.org/wiki/%E7%99%BE%E5%88%86%E5%8F%B7%E7%BC%96%E7%A0%81。
a-z, A-Z保持不变
”.”, “-”, “*”,”_”保持不变
空格转为”+”
其余字符根据指定的encoding转为字节值, encoding不输入默认UTF-8， 然后将每个字节值表示为%xy的格式, xy是该字符值的十六进制表示方式
参数说明
input：要输入的字符串。
encoding：指定的编码格式，不输入默认UTF-8。
返回值：String类型。input为NULL时返回空。

示例：

url_encode('示例for url_encode:// (fdsf)') = "%E7%A4%BA%E4%BE%8Bfor+url_encode%3A%2F%2F+%28fdsf%29"

url_encode('Exaple for url_encode :// dsf(fasfs)', 'GBK') = "Exaple+for+url_encode+%3A%2F%2F+dsf%28fasfs%29"
URL_DECODE

函数声明：

STRING URL_DECODE(STRING input[, STRING encoding])
用途:将输入字符串从application/x-www-form-urlencoded MIME格式转为正常字符串，是url_encoding的逆过程
a-z, A-Z保持不变
”.”, “-”, “*”,”_”保持不变
“+”转为空格
%xy格式的序列转为对应的字节值，连续的字节值根据输入的encoding名称解成对应的字符串
其余的字符保持不变
函数最终的返回值是UTF-8编码的字符串
参数说明
input：要输入的字符串。
encoding：指定的编码格式，不输入默认UTF-8。
返回值：String类型。input为NULL时返回空。

示例：

url_decode('%E7%A4%BA%E4%BE%8Bfor+url_encode%3A%2F%2F+%28fdsf%29')= "示例for url_encode:// (fdsf)"

url_decode('Exaple+for+url_encode+%3A%2F%2F+dsf%28fasfs%29', 'GBK') = "Exaple for url_encode :// dsf(fasfs)"
日期函数
ODPS SQL提供了针对datetime类型的操作函数。

DATEADD

函数声明:

DATETIME DATEADD(DATETIME date, BIGINT delta, STRING datepart)
用途： 按照指定的单位datepart和幅度delta修改date的值。

参数说明
date:Datetime类型，日期值。若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。。
delta:Bigint类型，修改幅度。若输入为string、decimal类型或double型会隐式转换到bigint类型后参与运算，其他类型会引发异常。若delta大于0，加；否则减。
datepart: String类型常量。此字段的取值遵循string与datetime类型转换的约定，即’yyyy’表示年，’mm’表示月…. 关于类型转换的规则请参考 String类型与Datetime类型之间的转换 。此外也支持扩展的日期格式：年-‘year’, 月-‘month’或’mon’, 日-‘day’, 小时-‘hour’。 非常量、不支持的格式会或其它类型抛异常。
返回值：Datetime类型。若任一输入参数为NULL，返回NULL。

注解
按照指定的单位增减delta时导致的对更高单位的进位或退位，年、月、时、分、秒分别按照10进制、12进制、24进制、60进制、60进制计算。当delta的单位是月时，计算规则如下：若datetime的月部分在增加delta值之后不造成day溢出，则保持day值不变，否则把day值设置为结果月份的最后一天。
datepart的取值遵循string与datetime类型转换的约定，即’yyyy’表示年，’mm’表示月…. datetime相关的内建函数如无特殊说明均遵守此约定。同时如果没有特殊说明，所有datetime相关的内建函数的part部分也同样支持扩展的日期格式：年-‘year’, 月-‘month’或’mon’, 日-‘day’, 小时-‘hour’。
示例：

若trans_date = 2005-02-28 00:00:00：
dateadd(trans_date, 1, 'dd') = 2005-03-01 00:00:00
  -- 加一天，结果超出当年2月份的最后一天，实际值为下个月的第一天
dateadd(trans_date, -1, 'dd') = 2005-02-27 00:00:00
  -- 减一天
dateadd(trans_date, 20, 'mm') = 2006-10-28 00:00:00
  -- 加20个月，月份溢出，年份加1

若trans_date = 2005-02-28 00:00:00, dateadd(transdate, 1, 'mm') = 2005-03-28 00:00:00
若trans_date = 2005-01-29 00:00:00, dateadd(transdate, 1, 'mm') = 2005-02-28 00:00:00
  -- 2005年2月没有29日，日期截取至当月最后一天
若trans_date = 2005-03-30 00:00:00, dateadd(transdate, -1, 'mm') = 2005-02-28 00:00:00
此处对trans_date的数值表示仅作示例使用，在文档中有关datetime介绍会经常使用到这种简易的表达方式。在ODPS SQL中，datetime类型没有直接的常数表示方式，如下使用方式是错误的：

SELECT DATEADD(2005-03-30 00:00:00, -1, 'MM') FROM tbl1;
如果一定要描述datetime类型常量，请尝试如下方法：

SELECT DATEADD(CAST("2005-03-30 00:00:00" AS DATETIME), -1, 'MM') FROM tbl1;
    -- 将String类型常量显式转换为Datetime类型
DATEDIFF

命令格式：

BIGINT DATEDIFF(DATETIME date1, DATETIME date2, STRING datepart)
用途: 计算两个时间date1, date2在指定时间单位datepart的差值。

参数说明：
datet1, date2: Datetime类型，被减数和减数，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
datepart: String类型常量。支持扩展的日期格式。若datepart不符合指定格式或者其它类型则会发生异常。
返回值： Bigint类型。任一输入参数是NULL，返回NULL。

注解 计算时会按照datepart切掉低单位部分，然后再计算结果。
示例：

若start = 2005-12-31 23:59:59, end = 2006-01-01 00:00:00:
datediff(end, start, 'dd') = 1
datediff(end, start, 'mm') = 1
datediff(end, start, 'yyyy') = 1
datediff(end, start, 'hh') = 1
datediff(end, start, 'mi') = 1
datediff(end, start, 'ss') = 1

datediff(2013-05-31 13:00:00, 2013-05-31 12:30:00, 'ss') = 1800
datediff(2013-05-31 13:00:00, 2013-05-31 12:30:00, 'mi') = 30
DATEPART

函数声明:

BIGINT DATEPART(DATETIME date, STRING datepart)
用途：提取日期date中指定的时间单位datepart的值。

参数说明：
date: Datetime类型，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
datepart: String类型常量。支持扩展的日期格式。若datepart不符合指定格式或者其它类型则会发生异常。
返回值：Bigint类型。若任一输入参数为NULL，返回NULL。

示例：

datepart('2013-06-08 01:10:00', 'yyyy')  =  2013
datepart('2013-06-08 01:10:00', 'mm')  =  6
DATETRUNC

函数声明:

DATETIME DATETRUNC (DATETIME date, STRING datepart)
用途： 返回日期date被截取指定时间单位datepart后的日期值。

参数说明：
date: Datetime类型，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
datepart: String类型常量。支持扩展的日期格式。若datepartt不符合指定格式或者其它类型则会发生异常。
返回值：Datetime类型。任意一个参数为NULL的时候返回NULL。

示例：

datetrunc(2011-12-07 16:28:46, 'yyyy') = 2011-01-01 00:00:00
datetrunc(2011-12-07 16:28:46, 'month') = 2011-12-01 00:00:00
datetrunc(2011-12-07 16:28:46, 'DD') = 2011-12-07 00:00:00
FROM_UNIXTIME

函数声明:

DATETIME FROM_UNIXTIME(BIGINT unixtime)
用途：将数字型的unix时间日期值unixtime转为日期值。

参数说明：
unixtime: Bigint类型，秒数，unix格式的日期时间值，若输入为string, decimal, double类型会隐式转换为bigint后参与运算。
返回值：Datetime类型的日期值, unixtime为NULL时返回NULL。

示例：

from_unixtime(1232456789) = 2009-01-20 21:06:29
GETDATE

函数声明:

DATETIME GETDATE()
用途：获取当前系统时间。使用东八区时间作为ODPS标准时间。

返回值：返回当前日期和时间，datetime类型。

注解 在一个ODPS SQL任务中(以分布式方式执行)，getdate总是返回一个固定的值。返回结果会是ODPS SQL执行期间的任意时间，时间精度精确到秒。
ISDATE

函数声明:

BOOLEAN ISDATE(STRING date, STRING format)
用途：判断一个日期字符串能否根据对应的格式串转换为一个日期值，如果转换成功返回TRUE,否则返回FALSE。

参数说明：
date: String格式的日期值，若输入为bigint, decimal, double, datetime类型会隐式转换为string类型后参与运算，其它类型报异常。
format: String类型常量，不支持日期扩展格式。其它类型或不支持的格式会抛异常。如果format中出现多余的格式串，则只取第一个格式串对应的日期数值，其余的会被视为分隔符。如isdate(‘1234-yyyy ‘, ‘yyyy-yyyy ‘)，会返回TRUE。
返回值: Boolean类型，如任意参数为NULL，返回NULL.

LASTDAY

函数声明:

DATETIME LASTDAY(DATETIMEI date)
用途：取date当月的最后一天, 截取到天，时分秒部分为00:00:00。

参数说明：
date: Datetime类型，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型报异常。
返回值：Datetime类型，如输入为NULL，返回NULL

TO_DATE

函数声明:

DATETIME TO_DATE(STRING date, STRING format)
用途：将一个字符串date按照format指定的格式转成日期值。

参数说明：
date: String类型，要转换的字符串格式的日期值，若输入为bigint, decimal, double, datetime类型会隐式转换为String类型后参与运算，为其它类型抛异常，为空串时抛异常。
format: String类型常量，日期格式。非常量或其他类型会引发异常。format不支持日期扩展格式，其他字符作为无用字符在解析时忽略。format参数至少包含’yyyy’，否则引发异常，如果format中出现多余的格式串，则只取第一个格式串对应的日期数值，其余的会被视为分隔符。如to_date(‘1234-2234 ‘, ‘yyyy-yyyy ‘)会返回1234-01-01 00:00:00。
返回值: Datetime类型。若任一输入为NULL，返回NULL值。

注解 format参数在解析时，出于效率考虑，会要求yyyy对应的部分是四个字符，mm、dd、hh、mi、ss对应的部分是分别是两个字符，否则会引发异常。详见示例。
示例:

to_date('阿里金融2010-12*03', '阿里金融yyyy-mm*dd') = 2010-12-03 00:00:00
to_date('20080718', 'yyyymmdd') = 2008-07-18 00:00:00

to_date('2008718','yyyymmdd')
    -- 格式不符合，引发异常
to_date('阿里金融2010-12*3', '阿里金融yyyy-mm*dd')
    -- 格式不符合，引发异常
to_date('2010-24-01', 'yyyy')
    -- 格式不符合，引发异常
TO_CHAR

函数声明:

STRING TO_CHAR(DATETIME date, STRING format)
用途： 将日期类型date按照format指定的格式转成字符串

参数类型：
date: Datetime类型，要转换的日期值，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
format: String类型常量。非常量或其他类型会引发异常。format中的日期格式部分会被替换成相应的数据，其它字符直接输出。
返回值：String类型。任一输入参数为NULL，返回NULL。

示例：

to_char('2010-12-03 00:00:00', '阿里金融yyyy-mm*dd') = '阿里金融2010-12*03'
to_char('2008-07-18 00:00:00', 'yyyymmdd') = '20080718'
UNIX_TIMESTAMP

函数声明:

BIGINT UNIX_TIMESTAMP(DATETIME date)
用途：将日期date转化为整型的unix格式的日期时间值。

参数说明：
date: Datetime类型日期值，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
返回值：Bigint类型，表示unix格式日期值, 单位为秒, date为NULL时返回NULL。

示例：

unix_timestamp('2009-01-20 21:06:29') = 1232456789
WEEKDAY

函数声明:

BIGINT WEEKDAY (DATETIME date)
用途：返回date日期当前周的第几天。

参数说明：
date: Datetime类型，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
返回值：Bigint类型，若输入参数为NULL，返回NULL. 周一作为一周的第一天，返回值为0。其他日期依次递增，周日返回6。

WEEKOFYEAR

函数声明:

BIGINT WEEKOFYEAR(DATETIME date)
用途：返回日期date位于那一年的第几周。周一作为一周的第一天。

参数说明：
date:Datetime类型日期值，若输入为string类型会隐式转换为datetime类型后参与运算，其它类型抛异常。
返回值：Bigint类型。若输入为NULL，返回NULL

窗口函数
ODPS SQL中可以使用窗口函数进行灵活的分析处理工作，窗口函数只能出现在SELECT子句中，窗口函数中不要嵌套使用窗口函数和聚合函数，窗口函数不可以和同级别的聚合函数一起使用。目前在一个ODPS SQL语句中，可以使用至多5个窗口函数。

窗口函数的语法

WINDOW_FUNC() OVER (PARTITION BY col1,[col2…] [ORDER BY col1 [ASC|DESC][,col2[ASC|DESC]…]] windowing_clause)
partition by部分用来指定开窗的列。分区列的值相同的行被视为在同一个窗口内。同一窗口内最多包含1亿行数据，否则运行时报错。

order by用来指定数据在一个窗口内如何排序

windowing_clause部分可以用ROWS指定开窗方式，有两种方式：
ROWS BETWEEN x PRECEDING|FOLLOWING AND y PRECEDING|FOLLOWING 表示窗口范围是从前或后x行到前或后y行。
ROWS x PRECEDING|FOLLOWING 窗口范围是从前或后第x行到当前行
x, y 必须为大于等于0的整数常量， 限定范围0 ~ 10000， 值为0时表示当前行。 必须指定ORDER BY才可以用ROWS方式指定窗口范围 。
注解 并非所有的窗口函数都可以用ROWS指定开窗方式，支持这种用法的窗口函数有avg、count、max、min、stddev和sum。
COUNT

函数声明:

BIGINT COUNT([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算计数值。

参数说明：
expr: 任意类型，当值为NULL时，该行不参与计算。当指定distinct关键字时表示取唯一值的计数值。
partition by col1[,col2…]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 不指定ORDER BY时，返回当前窗口内expr的计数值，指定ORDER BY时返回结果以指定的顺序排序，并且值为当前窗口内从开始行到当前行的累计计数值。
返回值：Bigint类型

注解 当指定DISTINCT关键字时不能写ORDER BY。
示例： 假设存在表test_src，表中存在bigint类型的列user_id，

SELECT user_id,
    COUNT(user_id) OVER (PARTITION BY user_id) AS count
FROM test_src;

+---------+------------+
| user_id |  count     |
+---------+------------+
| 1       | 3          |
| 1       | 3          |
| 1       | 3          |
| 2       | 1          |
| 3       | 1          |
+---------+------------+

    -- 不指定ORDER BY时，返回当前窗口内user_id的计数值

SELECT user_id,
    COUNT(user_id) OVER (PARTITION BY user_id ORDER BY user_id) AS count
FROM test_src;

+---------+------------+
| user_id | count      |
+---------+------------+
| 1       | 1          |      -- 窗口起始
| 1       | 2          |      -- 到当前行共计两条记录，返回2
| 1       | 3          |
| 2       | 1          |
| 3       | 1          |
+---------+------------+

-- 指定ORDER BY时，返回当前窗口内从开始行到当前行的累计计数值。
AVG

函数声明:

AVG([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC] [,col2[ASC|DESC]…]] [windowing_clause])
用途：计算平均值。

参数说明：
distinct: 当指定DISTINCT关键字时表示取唯一值的平均值。
expr: Double类型，若输入为string，bigint会隐式转换到double类型后参与运算，其它类型抛异常。当值为NULL时，该行不参与计算。Boolean类型不允许参与计算。
partition by col1[,col2]…: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]:不指定ORDER BY时返回当前窗口内所有值的平均值，指定ORDER BY时返回结果以指定的方式排序，并且返回窗口内从开始行到当前行的累计平均值。
返回值：输入参数为Decimal类型返回Decimal类型，否则返回Double类型。

注解 指明DISTINCT关键字时不能写ORDER BY。
MAX

函数声明:

MAX([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算最大值。

参数说明：
expr: 除Boolean以外的任意类型，当值为NULL时，该行不参与计算。当指定DISTINCT关键字时表示取唯一值的最大值（指定该参数与否对结果没有影响）。
partition by col1[,col2…]:指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]:不指定ORDER BY时，返回当前窗口内的最大值。指定ORDER BY时，返回结果以指定的方式排序，并且值为当前窗口内从开始行到当前行的最大值。
返回值：同expr类型

注解 当指定DISTINCT关键字时不能写ORDER BY。
MIN

函数声明:

MIN([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算最小值。

参数说明：
expr: 除boolean以外的任意类型，当值为NULL时，该行不参与计算。当指定distinct关键字时表示取唯一值的最小值（指定该参数与否对结果没有影响）。
partition by col1[,col2..]:指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]:不指定ORDER BY时，返回当前窗口内的最小值。指定ORDER BY时，返回结果以指定的方式排序，并且值为当前窗口内从开始行到当前行的最小值。
返回值：同expr类型。

注解 当指定DISTINCT关键字时不能写ORDER BY。
MEDIAN

函数声明:

DOUBLE MEDIAN(DOUBLE number) OVER(PARTITION BY col1[,col2…])
DECIMAL MEDIAN(DECIMAL number) OVER(PARTITION BY col1[,col2…])
用途：计算中位数。

参数说明：
number: Double类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为null时忽略。
partition by col1[,col2…]:指定开窗口的列
返回值：Double或Decimal类型。

STDDEV

函数声明:

DOUBLE STDDEV([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
DECIMAL STDDEV([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算expr的总体标准差。

参数说明：
expr: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为NULL时忽略该行。当指定distinct关键字时表示计算唯一值的总体标准差。
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 不指定ORDER BY时，返回当前窗口内的总体标准差。指定ORDER BY时，返回结果以指定的方式排序，并且值为当前窗口内从开始行到当前行的总体标准差。
返回值：输入为Decimal类型时返回Decimal类型，否则返回Double类型。

当指定DISTINCT关键字时不能写ORDER BY。
STDDEV返回expr的样本标准偏差。它与STDDEV_SAMP的不同之处在于，当计算的输入数据只有一行时，STDDEV返回0，而STDDEV_SAMP返回NULL。
STDDEV_SAMP

函数声明:

DOUBLE STDDEV_SAMP([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
DECIMAL STDDEV_SAMP([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算expr的样本标准差。

参数说明
expr: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为NULL时忽略该行。当指定DISTINCT关键字时表示计算唯一值的样本标准差。
partition by col1[,col2..]: 指定开窗口的列。
order by col1 [asc|desc],col2[asc|desc]: 不指定ORDER BY时，返回当前窗口内的样本标准差。指定ORDER BY时，返回结果以指定的方式排序，并且值为当前窗口内从开始行到当前行的样本标准差。
返回值：输入为Decimal类型时返回Decimal类型，否则返回Double类型。

注解 当指定DISTINCT关键字时不能写ORDER BY。
SUM

函数声明:

SUM([DISTINCT] expr) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]] [windowing_clause])
用途：计算汇总值。

参数说明：
expr: Double类型，当输入为string, bigint时隐式转换为double参与运算，其它类型报异常。当值为NULL时，该行不参与计算。指定DISTINCT关键字时表示计算唯一值的汇总值。
partition by col1[,col2..]: 指定开窗口的列。
order by col1 [asc|desc],col2[asc|desc]: 不指定order by时，返回当前窗口内expr的汇总值。指定order by时，返回结果以指定的方式排序，并且返回当前窗口从首行至当前行的累计汇总值。
返回值：输入参数是bigint返回bigint,输入参数为decimal类型时返回decimal类型， 输入参数为double或string时，返回double类型。

注解 当指定DISTINCT时不能用ORDER BY。
DENSE_RANK

命令格式：

BIGINT DENSE_RANK() OVER(PARTITION BY col1[,col2…] ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…])
用途：计算连续排名。ORDER BY的列值相同的行数据获得的排名相同。

参数说明:
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定排名依据的值
返回值：Bigint类型

select a, b, dense_rank() over(partition by a order by b) as rank from window_function_tbl;

+---+---+------------+
| a | b | rank       |
+---+---+------------+
| 0 | 0 | 1          |
| 0 | 1 | 2          |
| 0 | 2 | 3          |
| 1 | 0 | 1          |
| 1 | 1 | 2          |
| 1 | 1 | 2          |
| 1 | 2 | 3          |
| 2 | 2 | 1          |
| 2 | 2 | 1          |
+---+---+------------+
RANK

命令格式：

BIGINT RANK() OVER(PARTITION BY col1[,col2…] ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…])
用途：计算排名。ORDER BY的列值相同的行数据获得排名顺序下降。

参数说明:
partition by col2[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定排名依据的值
返回值：Bigint类型

示例：

select a, b, rank() over(partition by a order by b) as rank from window_function_tbl;

+---+---+------------+
| a | b | rank       |
+---+---+------------+
| 0 | 0 | 1          |
| 0 | 1 | 2          |
| 0 | 2 | 3          |
| 1 | 0 | 1          |
| 1 | 1 | 2          |
| 1 | 1 | 2          |
| 1 | 2 | 4          |  -- rank与dense_rank的差别
| 2 | 2 | 1          |
| 2 | 2 | 1          |
+---+---+------------+
LAG

函数声明:

LAG(expr，[BIGINT offset, default]) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]])
用途：按偏移量取当前行之前第几行的值，如当前行号为rn，则取行号为rn-offset的值。

参数说明：
expr: 任意类型。
offset: Bigint类型常量, 输入为string, decimal, double到bigint的隐式转换, offset > 0。可选参数，默认值为1。
default: 当offset指定的范围越界时的缺省值，常量，默认值为NULL。
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定返回结果的排序方式
返回值：同expr类型。

示例：

select seq, lag(seq+100) over (partition by window order by seq) as r from sliding_window;
+------------+------------+
| seq        | r          |
+------------+------------+
| 0          | NULL       |
| 1          | 100        |
| 2          | 101        |
| 3          | 102        |
| 4          | 103        |
| 5          | 104        |
| 6          | 105        |
| 7          | 106        |
| 8          | 107        |
| 9          | 108        |
+------------+------------+
LEAD

函数声明:

LEAD(expr，[BIGINT offset, default]) OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]])
用途：按偏移量取当前行之后第几行的值, 如当前行号为rn则取行号为rn+offset的值。

参数说明：
expr: 任意类型。
offset: Bigint类型常量, 输入为string, decimal, double到bigint的隐式转换, offset > 0。可选参数，默认值为1。
default: 当offset指一的范围越界时的缺省值，常量。
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定返回结果的排序方式
返回值：同expr类型

PERCENT_RANK

函数声明:

PERCENT_RANK() OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]])
用途：计算一组数据中某行的相对排名。

参数说明:
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定排名依据的值
返回值：Double类型，值域为[0,1]，相对排名的计算方式为为：(rank-1)/(number of rows -1)。此处rank同rank()函数，非dense_rank()。

注解 目前限制单个窗口内的行数不超过10,000,000条
ROW_NUMBER

函数声明:

ROW_NUMBER() OVER(PARTITION BY col1[,col2…] [ORDER BY col1 [ASC|DESC][, col2[ASC|DESC]…]])
用途：表示根据PARTITION BY分组，在分组内部根据ORDER BY排序，而此函数计算的值就表示每组内部排序后的连续且唯一的编号。

参数说明：
partition by col1[,col2..]: 指定开窗口的列
order by col1 [asc|desc],col2[asc|desc]: 指定结果返回时的排序的值
返回值：Bigint类型

示例：

select deptid, salary, row_number() over(partition by deptid order by salary) as rank from tbl;

deptid      salary                                  rank
----------- --------------------------------------- --------------------
10          5500.00                                 1
10          4500.00                                 2
20          4800.00                                 1
20          1900.00                                 2
40          44500.00                                1
40          14500.00                                2
40          6500.00                                 3
50          7500.00                                 1
50          6500.00                                 2
CLUSTER_SAMPLE

函数声明:

BOOLEAN CLUSTER_SAMPLE(BIGINT x[, BIGINT y]) OVER(PARTITION BY col1[,col2..])
用途：分组抽样。

参数说明
x: Bigint类型常量, x>=1。若指定参数y, x表示将一个窗口分为x份；否则, x表示在一个窗口中抽取x行记录（即有x行返回值为true）。x为NULL时，返回值为NULL。
y: Bigint类型常量, y>=1, y<=x。表示从一个窗口分的x份中抽取y份记录（即y份记录返回值为true）。y为NULL时，返回值为NULL。
partition by col1[,col2]: 指定开窗口的列
返回值：Boolean类型。

示例, 如表test_tbl中有key,value两列，key为分组字段，值有groupa,groupb两组，value为值，如下

+------------+--------------------+
| key        | value              |
+------------+--------------------+
| groupa     | -1.34764165478145  |
| groupa     | 0.740212609046718  |
| groupa     | 0.167537127858695  |
| groupa     | 0.630314566185241  |
| groupa     | 0.0112401388646925 |
| groupa     | 0.199165745875297  |
| groupa     | -0.320543343353587 |
| groupa     | -0.273930924365012 |
| groupa     | 0.386177958942063  |
| groupa     | -1.09209976687047  |
| groupb     | -1.10847690938643  |
| groupb     | -0.725703978381499 |
| groupb     | 1.05064697475759   |
| groupb     | 0.135751224393789  |
| groupb     | 2.13313102040396   |
| groupb     | -1.11828960785008  |
| groupb     | -0.849235511508911 |
| groupb     | 1.27913806620453   |
| groupb     | -0.330817716670401 |
| groupb     | -0.300156896191195 |
| groupb     | 2.4704244205196    |
| groupb     | -1.28051882084434  |
+------------+--------------------+
想要从每组中抽取约10%的值,可以用以下ODPS SQL完成

SELECT key,value
FROM (
  SELECT key, value, cluster_sample(10, 1) over(partition by key) as flag
  FROM tbl
) sub
WHERE flag = true;

+--------+--------------------+
| key    | value              |
+--------+--------------------+
| groupa | -1.34764165478145  |
| groupb | -0.725703978381499 |
| groupb | 2.4704244205196    |
+-----+-----------------------+
聚合函数
聚合函数，其输入与输出是多对一的关系，即将多条输入记录聚合成一条输出值。可以与SQL中的Group By语句联用。

COUNT

函数声明:

BIGINT COUNT([DISTINCT|ALL] value)
用途：计算记录数

参数说明：
distinct|all，指明在计数时是否去除重复记录，默认是ALL，即计算全部记录，如果指定DISTINCT，则可以只计算唯一值数量
value :可以为任意类型，当value值为NULL时，该行不参与计算, value可以为*，当COUNT(*)时，返回所有行数
返回值：Bigint类型

示例：

-- 如表TBLA有列COL1类型为Bigint
+------+
| COL1 |
+------+
| 1    |
+------+
| 2    |
+------+
| NULL |
+------+

SELECT COUNT(*) FROM tbla;  -- 值为3,
SELECT COUNT(col1) FROM tbla;  -- 值为2
聚合函数可以和GROUP BY一同使用，例如：假设存在表test_src，存在如下两列：key string类型，value double类型，

-- test_src的数据为

+-----+-------+
| key | value |
+-----+-------+
| a   | 2.0   |
+-----+-------+
| a   | 4.0   |
+-----+-------+
| b   | 1.0   |
+-----+-------+
| b   | 3.0   |
+-----+-------+

-- 此时执行如下语句，结果为：

SELECT key, COUNT(value) AS count FROM test_src GROUP BY key;


+-----+-------+
| key | count |
+-----+-------+
| a   | 2     |
+-----+-------+
| b   | 2     |
+-----+-------+

-- 聚合函数将对相同key值得value值做聚合计算。下面介绍的其他聚合函数使用方法均与此例相同，不一一举例。
AVG

函数声明:

DOUBLE AVG(DOUBLE value)
DECIMAL AVG(DECIMAL value)
用途：计算平均值

参数说明： - value: Double或者Decimal类型，若输入为String或Bigint会隐式转换到Double类型后参与运算，其它类型抛异常。当value值为NULL时，该行不参与计算。Boolean类型不允许参与计算。

返回值：若输入Decimal类型，返回Decimal类型，其他合法输入类型返回Double类型

示例：

-- 如表tbla有一列value，类型为bigint

 +-------+
 | value |
 +-------+
 | 1     |
 | 2     |
 | NULL  |
 +-------+

-- 则对该列计算AVG结果为(1+2)/2=1.5

SELECT AVG(value) AS avg FROM tbla;

+------+
| avg  |
+------+
| 1.5  |
+------+
MAX

函数声明:

max(value)
用途：计算最大值

参数说明：
value：可以为任意类型，当列中的值为NULL时，该行不参与计算。Boolean类型不允许参与运算。
返回值：与value类型相同。

示例：

-- 如表tbla有一列col1，类型为bigint
+------+
| col1 |
+------+
| 1    |
+------+
| 2    |
+------+
| NULL |
+------+

SELECT MAX(value) FROM tbla; -- 返回值为2
MIN

命令格式：

MIN(value)
用途：计算最小值

参数说明：
value:可以为任意类型，当列中的值为NULL时，该行不参与计算。Boolean类型不允许参与计算。
示例：

-- 如表tbla有一列value，类型为bigint
+------+
| value|
+------+
| 1    |
+------+
| 2    |
+------+
| NULL |
+------+
SELECT MIN(value) FROM tbla; -- 返回值为1
MEDIAN

函数声明:

DOUBLE MEDIAN(DOUBLE number)
DECIMAL MEDIAN(DECIMAL number)
用途：计算中位数。

参数说明：
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为NULL时忽略。
返回值：Double或Decimal类型。

STDDEV

函数声明:

DOUBLE STDDEV(DOUBLE number)
DECIMAL STDDEV(DECIMAL number)
用途：计算总体标准差。

参数说明：
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为NULL时忽略。
返回值：Double或Decimal类型。

STDDEV_SAMP

命令格式：

DOUBLE STDDEV_SAMP(DOUBLE number)
DECIMAL STDDEV_SAMP(DECIMAL number)
用途：计算样本标准差。

参数说明：
number: Double或Decimal类型。若输入为string类型或bigint类型会隐式转换到double类型后参与运算，其他类型抛异常。当输入值为NULL时忽略。
返回值：Double或Decimal类型。

SUM

函数声明:

SUM(VALUE)
用途：计算汇总值

参数说明：
value: double、decimal或Bigint类型，若输入为string会隐式转换到Double类型后参与运算，当列中的值为NULL时，该行不参与计算。Boolean类型不允许参与计算。
返回值: 输入为bigint时返回bigint, 输入为double/string时返回Double类型, 输入decimal时返回decimal类型。

示例：

-- 如表tbla有一列value，类型为bigint
+------+
| value|
+------+
| 1    |
+------+
| 2    |
+------+
| NULL |
+------+
SELECT SUM(value) FROM tbla; -- 返回值为3
WM_CONCAT

函数声明:

STRING WM_CONCAT(STRING separator, STRING str)
用途：用指定的spearator做分隔符，链接str中的值。

参数说明：
separator: String类型常量，分隔符。其他类型或非常量将引发异常。
str: String类型，若输入为bigint, double, datetime类型会隐式转换为string后参与运算，其它类型报异常。
返回值: STRING类型。

注解 对语句select wm_concat(‘,’,name) from table;若table为空集合，这ODPS SQL条语句返回NULL值。
分词函数

ODPS封装了AliWS的功能， http://tools.search.taobao.com:9999/AliWS/ , 在ODPS中封装实现了四个函数, uniform, normalize, segment及synonym。
注解 这几个函数并不是每个project下都有打开，如果没有这几个函数请联系project owner，必须由project owner创建后才可使用。
string uniform(string)
用途：分词，重组，归一化（小写，半角，简体，去特殊符号）

uniform(‘abcＡ電話’) 返回 ‘abca 电话’
string udf_normalize(string)
用途: 归一化（小写，半角，简体，去特殊符号)

udf_normalize(‘abcＡ電話’) 返回 ‘abca电话’
string segment(string str, bigint grainLevel = 1, boolean posTag = false)
用途: 简单分词后用空格分开，不排序，不重组，不替换，不归一

参数说明：
grainLevel分词粒度，1是最大粒度， 2是最小粒度， 4是中间粒度，其它值抛异常，默认行为是最大粒度。
posTag是否添加词性标注，默认为false 不添加词性标注。注意添加词性标注功能时AliTokenizer.conf中的enable_pos_tagger必须置为true。
segment(‘abcＡ電話’) 返回 ‘abcＡ 電 話’
string synonym(string)
用途：同义词替换，主要包括错别字纠正，品牌中英转换

synonym(‘nokia, 诺基亚, motorola’) 返回 ‘诺基亚, 诺基亚, 摩托罗拉’
其他函数
CAST

函数声明:

CAST(expr AS <TYPE>)
用途：将表达式的结果转换成目标类型，如cast(‘1’ as bigint)将字符串‘1’转为整数类型的1，如果转换不成功或不支持的类型转换会引发异常。

注解
cast(double as bigint)，将Double值转换成Bigint
cast(string as bigint) 在将字符串转为bigint时，如果字符串中是以整型表达的数字，会直接转为bigint类型。如果字符串中是以浮点数或指数形式表达的数字，则会先转为double类型，再转为bigint类型。
cast(string as datetime) 或 cast(datetime as string)时，会采用默认的日期格式yyyy-mm-dd hh:mi:ss。
COALESCE

函数声明:

COALESCE(expr1, expr2,...)
用途：返回列表中第一个非NULL的值，如果列表中所有的值都是NULL则返回NULL。

参数说明:
expri是要测试的值。所有这些值类型必须相同或为NULL，否则会引发异常。
返回值：返回值类型和参数类型相同。

注解 参数至少要有一个，否则引发异常。
DECODE

函数声明:

decode(expression, search, result[, search, result]...[, default])
用途：实现IF-THEN-ELSE分支选择的功能。

参数说明：
expression: 要比较的表达式.
search: 和expression进行比较的搜索项。.
result:search和expression的值匹配时的返回值.
default:可选项，如果所有的搜索项都不匹配，则返回此default值，如果未指定，则会返回NULL。
返回值：返回匹配的search；如果没有匹配，返回default；如果没有指定default，返回NULL。

注解
至少要指定三个参数。
所有的result类型必须一致，或为NULL。不一致的数据类型会引发异常。所有的search和expression类型必须一致，否则报异常。
如果decode中的search选项有重复时且匹配时，会返回第一个值。
示例:

SELECT
    decode(customer_id,
        1, 'Taobao',
        2, 'Alipay',
        3, 'Aliyun',
        'Others') AS result
FROM sale_detail;
上面的decode函数实现了下面IF-THEN-ELSE语句中的功能

IF customer_id = 1 THEN
  result := 'Taobao';
ELSIF customer_id = 2 THEN
  result := 'Alipay';
ELSIF customer_id = 3 THEN
  result := 'Aliyun';
ELSE
  result := 'Others';
END IF;
get_idcard_age

命令格式：

get_idcard_age(idcardno)
用途：根据身份证号返回当前的年龄，当前年份减去身份证中标识的出生年份的差值。

参数说明：
idcardno: String类型， 15位或18位身份证号。在计算时会根据省份代码以及最后一位校验码检查身份证的合法性，如果校验不通过会返回NULL。
返回值：Bigint类型，输入为NULL返回NULL。如果当前年份减去出生年份差值大于100，返回NULL。

get_idcard_birthday

函数声明:

get_idcard_birthday(idcardno)
用途：根据身份证号返回出生日期。

参数说明：
idcardno: String类型， 15位或18位身份证号。在计算时会根据省份代码以及最后一位校验码检查身份证的合法性，如果校验不通过会返回NULL。
返回值：datetime类型，输入为NULL返回NULL。

get_idcard_sex

函数声明:

get_idcard_sex(idcardno)
用途：根据身份证号返回性别，值为M(男)或F(女)。

参数说明
idcardno: String类型， 15位或18位身份证号。在计算时会根据省份代码以及最后一位校验码检查身份证的合法性，如果校验不通过会返回NULL。
返回值：String类型，输入为NULL返回NULL。

GREATEST

函数声明:

GREATEST(var1,var2…)
用途：返回输入参数中最大的一个

参数说明
var1,var2可以为bigint, decimal, double, datetime,string。若所有值都为NULL则返回NULL。
返回值：

输入参数中的最大值，当不存在隐式转换时返回同输入参数类型。
NULL为最小值
当输入参数类型不同时，double, bigint, string之间的比较转为double; string, datetime的比较转为datetime; decimal和double,bigint,string之间比较时转为decimal。 不允许其它的隐式转换。
max_pt

函数声明:

max_pt(table_full_name)
用途：对于分区的表，此函数返回该分区表的一级分区的最大值，按字母排序，且该分区下有对应的数据文件。

参数说明：

table_full_name: String类型，指定表名(必须带上project名，例如：prj.src)，用户必须对此表有读权限。
返回值：最大的一级分区的值。

示例：

如tbl是分区表，该表对应的分区如下，且都有数据文件 pt=‘20120901’ pt=‘20120902’ 则以下语句中max_pt返回值为‘20120902’，ODPS SQL语句读出pt=‘20120902’分区下的数据。
select * from tbl where pt=max_pt('myproject.tbl');
注解 如果只是用alter table 的方式新加了一个分区，但是此分区中并无任何数据文件，则此分区不会做为返回值。
ORDINAL

函数声明:

ORDINAL(BIGINT nth, var1,var2…)
用途：将输入变量按从小到大排序后，返回nth指定的位置的值

参数说明
nth: Bigint类型, 指定要返回的位置，为NULL时返回NULL。
var1,var2，类型可以为bigint, decimal, double, datetime, string。
返回值：
排在第nth位的值，当不存在隐式转换时返回同输入参数类型。
有类型转换时，double, bigint, string之间的转换返回double。string, datetime之间的转换返回datetime;decimal和double,bigint,string之间比较时转为decimal。不允许其它的隐式转换
NULL为最小
示例：

ordinal(3,1,3,2,5,2,4,6) = 2
LEAST

函数声明:

LEAST(var1,var2…)
用途：返回输入参数中最小的一个

参数说明：
var1,var2可以为bigint, decimal, double, datetime, string。若所有值都为NULL则返回NULL。
返回值：
输入参数中的最小值，当不存在隐式转换时返回同输入参数类型。
NULL为最小。
有类型转换时，double, bigint, string之间的转换返回double。string, datetime之间的转换返回datetime; decimal和double,bigint,string之间比较时转为decimal。不允许其它的隐式类型转换。
explode

函数声明:

explde (var)
用途：用于将一行数据转为多行的UDTF，如果var是array,则将列中存储的array转为多行; 如果var是map,则将列中存储的map的每个key-value转换为包含两列的行，其中一列存储key，令一列存储value。

参数说明：
var: array<T>类型或者map<K,V>类型。
返回：
转置后的行
注解 UDTF使用上有一些限制 - 在一个select中只能有一个udtf，不可以再出现其它的列 - 不可以与group by/cluster by/distribute by/sort by一起使用。
示例：

explode(array(null, 'a', 'b', 'c')) col
产生的结果

col
NULL a b c
UUID

命令格式：

STRING UUID()
用途：返回一个随机的唯一id，形式示例：”29347a88-1e57-41ae-bb68-a9edbdd94212”。

SAMPLE

函数声明:

BOOLEAN SAMPLE(x, y, column_name)
用途：对所有读入的column_name的值，sample根据x,y的设置做采样，并过滤掉不满足采样条件的行。

参数说明：
x, y: Bigint类型，表示哈希为x份，取第y份。y可省略，省略时取第一份，如果省略参数中的y，则必须同时省略column_name。x,y为整型常量，大于0，其它类型或小于等于0时抛异常，若y>x也抛异常。x,y任一输入为NULL时返回NULL。
column_name是采样的目标列。column_name可以省略，省略时根据x, y的值随机采样。任意类型，列的值可以为NULL。不做隐式类型转换。如果column_name为常量NULL会报异常。
返回值：Boolean类型。

注解 为了避免NULL值带来的数据倾斜，因此对于column_name中为NULL的值，会在x份中进行均匀哈希。如果不加column_name，则数据量比较少时输出不一定均匀，在这种情况下建议加上column_name，以获得比较好的输出结果。
示例： 假定存在表tbla，表内有列名为cola的列，

select * from tbla where sample (4, 1 , cola) = true;
    -- 表示数值会根据cola hash为4份，取第1份。
select * from tbla where sample (4, 2) = true;
    -- 表示数值会对每行数据做随机哈希分配为4份，取第2份。
UNIQUE_ID

函数声明:

STRING UNIQUE_ID()
用途：返回一个随机的唯一id，形式示例：”29347a88-1e57-41ae-bb68-a9edbdd94212_1”，相对于uuid运行效率比较高。

array

函数声明:

array(var1,var2…)
用途：使用给定元素创建一个array

参数说明
var1,var2，类型可以为bigint,double,string,boolean。
输入参数含有Boolean类型时，要求所有参数类型一致。
当输入参数类型不同时，支持隐式转换，转换的优先级为:bigint > double > string，高优先级的类型优先向低优先级类型转换
返回值：
返回array<T>，有隐式转换时, 其中T为当前输入参数的最低优先级类型
index

函数声明:

Var1[var2]
用途：如果Var1是array类型，函数返回第var2个元素值；如果Var1是map类型，函数返回Var1中key为var2的value

参数说明
Var1为arrray<T>类型或者map<K,V>类型。
如果Var1是array<T>类型，则var2是bigint并且var2 >= 0；如果Var1是map<K,V>类型，var2是K类型；
返回值：
如果Var1是array<T>类型，函数返回T类型, 在var2超出array<T>元素数目范围的情况下返回NULL； 如果Var1是map<K,V>类型，函数返回V类型, 在map<K,V>中不存在key为var2的情况下返回NULL;
size

函数声明:

size(var)
用途：var为复杂类型，该函数返回var中元素个数

参数说明
var为array<T>或者map<K,V>。
返回值：
Bigint类型，输入参数为NULL时，返回NULL
split

函数声明:

split(str, pat)
用途：使用pat分隔str

参数说明
str：String类型，指被分隔的字符串；
pat: String类型，分隔符，支持正则；
返回值：
array<string>, 元素是str被pat分隔后的结果
str_to_map

函数声明:

str_to_map(text [, delimiter1 [, delimiter2]])
用途：使用delimiter1将text分隔成K-V对，然后使用delimiter2分隔每个K-V对。

参数说明
text：String类型，指被分隔的字符串；
delimiter1: String类型，分隔符, 不指定时默认为’,’;
delimiter2：String类型，分隔符, 不指定时默认为’=’;
返回值：
map<string, string>, 元素是text被delimiter1和delimiter2分隔后的K-V结果
array_contains

函数声明:

array_contains(arr, val)
用途：判断arr是否包含val。

参数说明
arr：array类型；
val: 类型和array元素的类型一致;
返回值：
boolean, 如果arr包含val，返回TRUE; 否则返回FALSE；任一输入为NULL，返回NULL。
trans_cols

命令格式：

trans_cols (num_keys, key1,key2,…,col1, col2,col3) as (idx, key1,key2,…,col1, col2)
用途：用于将一行数据转为多行的UDTF，将不同的列转为行。

参数说明：
num_keys: Bigint类型常量，必须>=0。在转为多行时作为转置key的列的个数。
key是指在将一行转为多行时，在多行中重复的列,如要将A,B,C,D转为
A,B,C
A,B,D
则A,B列为key

keys: 转置时作为key的列，由num_keys决定哪些列作为key。
cols: 要转为行的列，类型必须相同。
返回：转置后新的列名由as指定。输出的第一列是转置的下标，下标从1开始。 作为key的列类型保持不变，其余所有的列与原来类型一致。如果num_keys指定所有的列都作为key（即num_keys等于所有列的个数），则只返回一行。

注解 UDTF使用上有一些限制 - 所有作为key的列必须处在前面，而要转置的列必须放在后面。 - 在一个select中只能有一个udtf，不可以再出现其它的列，如不可以写成
select login_id, trans_cols(1, login_id, login_ip1, login_ip2) as(idx, login_id, login_ip)
不可以与group by/cluster by/distribute by/sort by一起使用。

例，表中的数据如下

Login_id	Login_ip1	Login_ip2
wangwangA	192.168.0.1	192.168.0.2
则

trans_cols(1, login_id, login_ip1, login_ip2) as (idx, login_id, login_ip)
的输出为:

idx	Login_id	Login_ip
1	wangwangA	192.168.0.1
2	wangwangA	192.168.0.2
trans_array

函数声明:

trans_array (num_keys, separator, key1,key2,…,col1, col2,col3) as (key1,key2,…,col1, col2)
用途：用于将一行数据转为多行的UDTF，将列中存储的以固定分隔符格式分隔的数组转为多行。

参数说明：
num_keys: Bigint类型常量，必须>=0。在转为多行时作为转置key的列的个数。
Key是指在将一行转为多行时，在多行中重复的列。
separator:String类型常量，用于将字符串拆分成多个元素的分隔符。为空时报异常。
keys:转置时作为key的列， 个数由num_keys指定。如果num_keys指定所有的列都作为key（即num_keys等于所有列的个数），则只返回一行。
cols: 要转为行的数组，keys之后的所有列视为要转置的数组，必须为String类型，存储的内容是字符串格式的数组，如”Hangzhou;Beijing;shanghai”，是以”;”分隔的数组。
返回：
转置后的行，新的列名由as指定。作为key的列类型保持不变，其余所有的列是String类型。拆分成的行数以个数多的数组为准，不足的补NULL。
注解 UDTF使用上有一些限制 - 所有作为key的列必须处在前面，而要转置的列必须放在后面。 - 在一个select中只能有一个udtf，不可以再出现其它的列 - 不可以与group by/cluster by/distribute by/sort by一起使用。
例，表中的数据如

Login_id	LOGIN_IP	LOGIN_TIME
wangwangA	192.168.0.1,192.168.0.2	20120101010000,20120102010000
则

trans_array(1, ",", login_id, login_ip, login_time) as (login_id,login_ip,login_time)
产生的数据是

Login_id	Login_ip	Login_time
wangwangA	192.168.0.1	20120101010000
wangwangA	192.168.0.2	20120102010000
如果表中的数据是

Login_id	LOGIN_IP	LOGIN_TIME
wangwangA	192.168.0.1,192.168.0.2	20120101010000
则对数组中不足的数据补NULL

Login_id	Login_ip	Login_time
wangwangA	192.168.0.1	20120101010000
wangwangA	192.168.0.2	NULL
內容目录
SQL内建函数
数学运算函数
ABS
ACOS
ASIN
ATAN
CEIL
CONV
COS
COSH
COT
EXP
FLOOR
LN
LOG
POW
RAND
ROUND
SIN
SINH
SQRT
TAN
TANH
TRUNC
字符串处理函数
CHAR_MATCHCOUNT
CHR
CONCAT
GET_JSON_OBJECT
INSTR
IS_ENCODING
IP2REGION
KEYVALUE
LENGTH
LENGTHB
MD5
PARSE_URL
REGEXP_EXTRACT
REGEXP_INSTR
REGEXP_REPLACE
REGEXP_SUBSTR
REGEXP_COUNT
SPLIT_PART
SUBSTR
TOLOWER
TOUPPER
TO_CHAR
TRIM
URL_ENCODE
URL_DECODE
日期函数
DATEADD
DATEDIFF
DATEPART
DATETRUNC
FROM_UNIXTIME
GETDATE
ISDATE
LASTDAY
TO_DATE
TO_CHAR
UNIX_TIMESTAMP
WEEKDAY
WEEKOFYEAR
窗口函数
COUNT
AVG
MAX
MIN
MEDIAN
STDDEV
STDDEV_SAMP
SUM
DENSE_RANK
RANK
LAG
LEAD
PERCENT_RANK
ROW_NUMBER
CLUSTER_SAMPLE
聚合函数
COUNT
AVG
MAX
MIN
MEDIAN
STDDEV
STDDEV_SAMP
SUM
WM_CONCAT
分词函数
其他函数
CAST
COALESCE
DECODE
get_idcard_age
get_idcard_birthday
get_idcard_sex
GREATEST
max_pt
ORDINAL
LEAST
explode
UUID
SAMPLE
UNIQUE_ID
array
index
size
split
str_to_map
array_contains
trans_cols
trans_array