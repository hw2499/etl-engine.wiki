# 如何使用
命令行格式：<br>
etl-engine -fileUrl <配置文件位置>
```shell
./etl-engine -fileUrl ./db_to_db.grf
```
# 读数据表 -> 写数据表

```shell

<?xml version="1.0" encoding="UTF-8"?>
<Graph runMode="2" desc="db to db">
  
  <Node id="DB_INPUT_01" dbConnection="CONNECT_01" type="DB_INPUT_TABLE" desc="读mysql节点1" fetchSize="500">
    <Script name="sqlScript"><![CDATA[
		         select * from (select f1,f2,f3,f4 from db1.t_s_1 limit 1000) t1
]]></Script>
  </Node>
  <Node id="DB_OUTPUT_01" type="DB_OUTPUT_TABLE" desc="写oracle节点1" dbConnection="CONNECT_02" outputFields="f1;f2;f3;f4"  renameOutputFields="C1;C2;C3;C4"  batchSize="1000" >
        <Script name="sqlScript"><![CDATA[
          insert into HW_U1.T_T_1 (C1,C2,C3,C4) values (:1,:2,:3,:4)
    ]]></Script>
  </Node>

<!-- 
  <Node id="DB_OUTPUT_01" type="DB_OUTPUT_TABLE" desc="写mysql节点1" dbConnection="CONNECT_02" outputFields="f1;f2;f3;f4"  renameOutputFields="C1;C2;C3;C4"  batchSize="1000" >
        <Script name="sqlScript"><![CDATA[
          insert into HW_U1.T_T_1 (C1,C2,C3,C4) values (?,?,?,?)
    ]]></Script>
  </Node>
-->

  <Line id="LINE_01" type="STANDARD" from="DB_INPUT_01" to="DB_OUTPUT_01" order="0" metadata="METADATA_01"></Line>
  <Metadata id="METADATA_01">

    <Field name="C1" type="int" default="0" nullable="false"/>
    <Field name="C2" type="string" default="" nullable="false"/>
      <Field name="C3" type="float" default="0" nullable="false"/>
      <Field name="C4" type="string" default="" nullable="false"/>

  </Metadata>


    <Connection id="CONNECT_01" dbURL="127.0.0.1:3306" database="db1" username="root" password="******" batchSize="1000" type="MYSQL"/>

    <Connection id="CONNECT_02"  dbURL="127.0.0.1:1521" database="orcl" username="HW_U1" password="******"  batchSize="1000" type="ORACLE"/>
</Graph>


```