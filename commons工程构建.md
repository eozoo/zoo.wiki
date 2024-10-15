> 希望在开发工作中，大家能够使用统一的风格，彼此形成一种默认的规范约定，减少后续不必要的沟通成本；

# 工程结构

```text
{项目xx}-{服务xxx}
   ├─bin                                      ## 应用脚本（默认提供，可自定义覆盖）
   │  ├─env.properties
   │  ├─install.sh
   │  ├─run.sh
   │  └─setenv.sh
   ├─src
   │  └─main
   │     ├─java
   │     │  └─com.cowave.{项目名}.{服务名}      ## 代码目录
   │     │     ├─...
   │     │     └─Application.java
   │     │      
   │     └─resources
   │        ├─smart-doc.json                  ## 接口文档描述（约定使用smart-doc）
   │        ├─logback-spring.xml              ## 日志配置（默认提供，可自定义覆盖）
   │        ├─sql                             ## 数据库版本管理（约定使用liquibase）
   │        │  ├─changelog.yml
   │        │  ├─...
   │        ├─config                          ## 应用配置（约定yml配置文件都放到config目录中）
   │        │  ├─application.yml
   │        │  ├─dev
   │        │  │  ├─application.yml
   │        │  │  ├─...
   │        │  └─prod 
   │        │     ├─application.yml
   │        │     ├─...
   │        └─META-INF
   │           ├─common.yml                    ## 默认的配置项（可选）
   │           └─i18n                          ## 国际化资源
   │              ├─...
   │
   ├─docker.sh/tar.sh/deb.sh                   ## 构建脚本（默认提供，可自定义覆盖）
   ├─pom.xml
   └─README.md
```

## 1. pom.xml

- 坐标约定

```xml
<groupId>com.cowave.{项目}</groupId>
<artifactId>{项目}-{应用}</artifactId>
```

- parent约定：

如果是springboot应用，使用`commons-parent`作为parent

```xml
<parent>
    <groupId>com.cowave.commons</groupId>
    <artifactId>commons-parent</artifactId>
    <version>2.7.1</version>
</parent>
```

如果是组件依赖包，使用`commons-dependencies`作为parent

```xml
<parent>
    <groupId>com.cowave.commons</groupId>
    <artifactId>commons-dependencies</artifactId>
    <version>2.7.1</version>
</parent>
```

- dependency约定：

对于springboot项目应用，使用`commons-framework`作为依赖

```xml
<dependency>
    <groupId>com.cowave.commons</groupId>
    <artifactId>commons-framework</artifactId>
</dependency>
```

## 2. 打包构建(jar/tar/deb/docker)

针对springboot应用，在`commons-parent`中定义了四种打包方式：

- jar包

```text
maven clean install -Dbuild=jar
```

springboot默认的打包方式，整个打成一个jar包，使用命令行自行启动；

- tar包

```text
maven clean install -Dbuild=tar
```

针对Linux环境下的裸机安装，提供启动脚本，另外将config目录打在了jar包外面（方便手动修改）      
构建行为定义在脚本tar.sh中（执行`maven compile`后，可以从target目录拷贝到工程根目录下进行修改覆盖）        
默认安装后的内容包括：

```text
{app_home}                               ## 默认：/opt/cowave/{app_name}
   ├─bin                                      
   │  ├─env.properties
   │  ├─run.sh
   │  └─setenv.sh
   ├─lib                                      
   │  └─{app_name}_{app_version}.jar
   └─config
   │  └─...
   └─log                                 ## 运行日志
      ├─boot.log
      ├─root.log
      └─access.log
```

- deb包

```text
maven clean install -Dbuild=deb
```

针对ubuntu环境下的裸机安装，内容与tar包一致，只是添加了systemctl管理；      
类似的，构建行为定义在脚本deb.sh中（执行`maven compile`后，可以从target目录拷贝到工程根目录下进行修改覆盖）

- docker镜像

```text
maven clean install -Dbuild=docker
```

docker镜像的内容也与tar包一致     
构建行为定义在脚本docker.sh中（执行`maven compile`后，可以从target目录拷贝到工程根目录下进行修改覆盖）