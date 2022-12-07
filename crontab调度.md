# 支持配置调度来执行etl-engine任务

1. 支持通过crontab表达式配置并执行周期性etl-engine任务
2. 支持将调度执行日志输出到数据库中
3. 日志支持适配输出到mysql或postgre或oracle
4. 支持将执行失败情况发送预警通知

# 功能特性

1. run_crontab支持启动http/https服务（整合etl-designer和etl-crontab功能）。
2. run_crontab服务端暴露接口支持https双向认证，支持Basic Auth认证、支持Token认证功能。
3. run_crontab支持执行过程中，失败情况通过http/https协议发送预警功能（根据用户需求提供sms发送预警）。
4. run_crontab支持集中模式部署和分离模式部署两种场景，方便用户根据实际场景进行集成。
5. run_crontab为实现高可用，支持自动向consul进行服务注册。

# 配置文件sys.properties

该配置文件与run_crontab在一个目录下。

```shell
db.type=mysql
db.url=127.0.0.1:3306
db.database=db1
db.username=root
db.password=123456

auth.type=file
auth.username=u1
auth.password=paI+Td8SvwQtpZwOsIyO6Q==
auth.key=hskj_123456_hskj

```

1. db.参数是日志数据输出的数据库配置相关信息

- db.url 连接数据库URL信息
- db.database 连接数据库DB信息
- db.username 连接数据库用户名称
- db.password 连接数据库用户口令

2. auth.参数是登录认证配置相关信息
- auth.type 支持file和db类型
- auth.username 登录用户名称
- auth.password 登录口令（密文）paI+Td8SvwQtpZwOsIyO6Q==是123456
- auth.key 加密盐值（不可修改）

# 执行方式
run_crontab.exe -fileUrl conf.cron

# 访问方式
访问管理后台，默认浏览http://127.0.0.1:11100/pro_3 
<br>登录用户名称u1，登录用户口令123456
