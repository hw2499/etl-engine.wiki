# 如何使用
命令行格式：
<br>etl-engine -fileUrl <配置文件位置>
```shell
./etl-engine -fileUrl ./db_to_db.grf
```
# 读数据表 -> 写数据表
配置文件db_to_db.grf内容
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
          insert into db1.T_T_1 (C1,C2,C3,C4) values (?,?,?,?)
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

# 读数据表 -> 写excel文件
**通过命令行向配置文件传递外部变量,实现动态替换配置文件内容的能力** 
<br>命令行执行：
<br>.\etl_engine.exe -fileUrl e:\example\db_to_excel.xml `arg2=1000` `arg1=e:\tmp\t_u_info.xlsx`
<br>配置文件db_to_excel.xml内容
```shell
<?xml version="1.0" encoding="UTF-8"?>
<Graph runMode="2">
  
    <Node id="DB_INPUT_01" dbConnection="CONNECT_01" type="DB_INPUT_TABLE" desc="节点1" fetchSize="500">
     <Script name="sqlScript"><![CDATA[
				 SELECT * FROM ( SELECT f1,f2,f3,f4 FROM t_s_1 LIMIT ${arg2}) t
]]></Script>
    </Node>

    <Node id="XLS_WRITER_01"   type="XLS_WRITER" desc="输出节点2" 
	appendRow="true"   
	fileURL="${arg1}" 
	metadataRow="2" 
	startRow="3" 
	sheetName="人员信息" 
	outputFields="f1;f2;f3;f4"  
	renameOutputFields="序号=B;姓名=C;身高=D;时间=E"  >
       
    </Node>

  <Line id="LINE_01" type="STANDARD" from="DB_INPUT_01" to="XLS_WRITER_01" order="0" metadata="METADATA_01"></Line>

  <Metadata id="METADATA_01">

    <Field name="序号" type="int" default="0" nullable="false"/>
    <Field name="姓名" type="string" default="" nullable="false"/>
    <Field name="身高" type="float" default="0" nullable="false"/>
    <Field name="时间" type="string" default="" nullable="false"/>
   
  </Metadata>
    <Connection id="CONNECT_01" dbURL="127.0.0.1:3306" database="db1" username="root" password="******" batchSize="10000" type="MYSQL"/>
</Graph>

```

# HTTP_INPUT_SERVICE  -> 数据表
**etl-engine运行后，根据HTTP_INPUT_SERVICE的配置生成一个监听8081端口的阻塞式HTTP服务,服务将接收的数据写到数据表**
<br>命令行执行：
<br>./etl-engine -fileUrl ./http_to_db.xml 
<br>配置文件http_to_db.xml内容
```shell

<?xml version="1.0" encoding="UTF-8"?>

<Graph fileName="" desc="" runMode="2">

   <Node id="HTTP_INPUT_SERVICE_01" type="HTTP_INPUT_SERVICE"  
      servicePort="8081" serviceName="etlEngineService"  />
    

     <Node id="DB_OUTPUT_TABLE_01" type="DB_OUTPUT_TABLE" desc="写mysql节点1" 
        dbConnection="CONNECT_01" 
        outputFields="device;time;value;writetime"  
        renameOutputFields="device;time;value;writetime"  
        batchSize="1000" >

        <Script name="sqlScript"><![CDATA[
          insert into t_device_info1 (device,time,value,writetime) values (?,?,?,?)
    ]]></Script>

 <BeforeOut>
            <![CDATA[
package ext
import (
	"errors"
	"fmt"
	"strconv"
	"time"
	"github.com/tidwall/gjson"
	"github.com/tidwall/sjson"
	"etl-engine/etl/tool/extlibs/common"
)
func RunScript(dataValue string) (result string, topErr error) {
	 

	newRows := ""
	rows := gjson.Get(dataValue, "rows")
	for _, row := range rows.Array() {
  
		tmpRow2 :=""
		device := gjson.Get(row.String(),"device").String()
		value := gjson.Get(row.String(),"value").String()
		time := gjson.Get(row.String(),"time").String()

		writetime:= common.GetSystemTimeFormatExt("YYYY-MM-DD hh:mm:ss")//调用系统函数

		tmpRow2, _ = sjson.Set(tmpRow2, "device", device) //解析device内容并增加字段
		tmpRow2, _ = sjson.Set(tmpRow2, "value", value)         //解析value内容并增加字段
		tmpRow2, _ = sjson.Set(tmpRow2, "time", time)           //解析time内容并增加字段
		tmpRow2, _ = sjson.Set(tmpRow2, "writetime", writetime) //调用系统函数增加字段
		newRows, _ = sjson.SetRaw(newRows, "rows.-1", tmpRow2)
		
	}

	fmt.Println(newRows)
	return newRows, nil
}

                   ]]>
        </BeforeOut>

    </Node>

 
	<Line from="HTTP_INPUT_SERVICE_01" to="DB_OUTPUT_TABLE_01" type="STANDARD" order="0" metadata="METADATA_01"  id="LINE_STANDARD_01"/>

     <Metadata id="METADATA_01">
        <Field name="device" type="int" default="0" nullable="false"/> 
        <Field name="value" type="float" default="0" nullable="false"/> 
        <Field name="time" type="string" default="0" nullable="false"/> 
	<Field name="writetime" type="string" default="0" nullable="false"/> 
    </Metadata>

    <Connection sortId="1" id="CONNECT_01" type="MYSQL" dbURL="127.0.0.1:3306" database="db1" username="root" password="******" token="" org=""/>
</Graph>

```




