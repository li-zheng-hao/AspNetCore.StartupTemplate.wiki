# 快速开始

```
dotnet new --install AspNetCore.StartupTemplate
// 进入项目根目录
dotnet new aspnetcorestartuptemplate -n XXX   //  XXX为项目名
```

1. 进入项目后全局搜索`AspNetCore.StartupTemplate`字符串，全部替换成自己的项目名
2. 打开`appsettings.json`相关配置文件(`appsettings.XXX.json`)，配置自己的环境
3. 打开`Program.cs`启动文件，根据自己的需求，把不需要使用的服务注册代码给删除，删除服务注册代码后需要把对应的controller示例给删除,如果出现报错的话删除对应部分的代码即可
4. 启动项目，点击各个controller示例测试是否存在问题
5. 开始进行自己的业务开发

> 需要注意有些库最好是不要替换，否则改动很大，例如ORM最好用freesql，否则得把仓储、服务、控制器、实体等N个层全都改一遍，会比较麻烦

# 项目结构

```
- 解决方案
|
---- Core : 核心库，包含了AOP、DTM结合spring注解式事务的扩展类等
|
---- Auth ：身份认证相关
|
---- Configuration：全局配置，包含了消息队列的routingkey字典，appsetting配置文件映射类，http业务代码字典
|
---- CoreGeneratorConsole：代码生成器控制台项目，通过提供实体类名一件生成实体、仓储、服务、控制器代码
|
---- DbMigration：数据库版本管理，在项目启动的时候自动比较数据库表版本并进行升级或回滚
|
---- Filter：过滤器相关，如模型验证、全局异常、swagger文件上传
|
---- Mapping：实体类和DTO之间的映射
|
---- MQ：rabbitmq官方sdk的简单封装
|
---- Redis：StackExchange.Redis的简单封装
|
---- SnowFlake：雪花id库，支持自动回收和生成workid(需要redis支持)
|
---- Utility：工具类库，集成了一些通用的扩展方法或帮助类
```

# Spring注解式事务

todo

# 分布式事务

todo

# 身份认证

todo

# 服务注册发现

todo

# 微服务 

todo
