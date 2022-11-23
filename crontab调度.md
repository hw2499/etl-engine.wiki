# 支持配置调度来执行etl-engine任务
1. 支持通过crontab表达式配置并执行周期性etl-engine任务
2. 支持将调度执行日志输出到数据库中
3. 日志支持适配输出到mysql或postgre或oracle
4. 支持将执行失败情况发送预警通知
# 功能特性
1. run_crontab支持启动http/https服务（整合etl-designer和etl-crontab功能）。
1. run_crontab服务端暴露接口支持https双向认证，支持Basic Auth认证、支持Token认证功能。
1. run_crontab支持执行过程中，失败情况通过http/https协议发送预警功能（根据用户需求提供sms发送预警）。
1. run_crontab支持集中模式部署和分离模式部署两种场景，方便用户根据实际场景进行集成。
# 执行方式
run_crontab.exe -fileUrl conf.cron
# 访问方式
访问管理后台，默认浏览http://127.0.0.1:11100/pro_3 登录用户名称u1，登录用户口令123456