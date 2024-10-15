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

# 1. pom.xml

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

# 2. 打包构建(jar/tar/deb/docker)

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

# 3. bin脚本

bin目录是默认提供的一套脚本（同样的，执行`maven compile`后，可以从target目录拷贝到工程根目录下进行修改覆盖）

- env.properties

环境变量设置（应用启动时读取生效，如果对应环境变量已经存在，则使用已经存在的环境变量值）

默认有下面配置（具体解释可见注释，不再赘述）：

```text
####################################################################### Jvm
#### java环境（默认取环境变量，这里可以覆盖）
java_home=
#### 应用启动参数
jvm_option=-Xms256m -Xmx256m -XX:MetaspaceSize=128m -XX:+HeapDumpOnOutOfMemoryError
#### jvm参数：JMX端口
#jvm_option=-Djava.rmi.server.hostname=0.0.0.0
#jvm_option=-Dcom.sun.management.jmxremote
#jvm_option=-Dcom.sun.management.jmxremote.port=29999
#jvm_option=-Dcom.sun.management.jmxremote.ssl=false
#jvm_option=-Dcom.sun.management.jmxremote.authenticate=false
#### jvm参数：debug端口
#jvm_option=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=0.0.0.0:19999
#### 启用加密包Agent(on/off)
java_agent=off

####################################################################### App
## 应用端口（HTTP)，tar包和deb包启动时检测，docker忽略
app_port=8080
## 应用目录（默认放在/opt/cowave/，这里可以覆盖）
app_home=
## 应用名称（默认取pom.xml，这里可以覆盖）
app_name=
## 应用版本（默认取pom.xml，这里可以覆盖）
app_version=
```

好处是让开发可以将需要修改的配置项统一提取到env.properties中，让运维工程人员不再需要关心具体的配置文件；

- setenv.sh

setenv.sh中定义了一些方法行为，可以修改覆盖来改变安装或启动的行为，比如：

```text
config()方法，可以在启动前做一些操作，比如根据环境变量（包含env.properties中的定义），来修改配置文件；

install_copy()方法，可以修改tar包安装时所拷贝的文件；
```

- run.sh

启动脚本run.sh固定不需要修改，提供了一些常用方法：

```text
./run.sh version    ## 打印应用版本
./run.sh status     ## 打印应用状态
./run.sh config     ## 重新应用配置（比如修改了setenv.sh的config()方法，可以根据环境变量重新修改配置文件）
./run.sh start      ## 启动应用（会尝试检测Http端口判断是否启动成功，端口见上面说明在env.properties中定义）
./run.sh stop       ## 停止应用
./run.sh restart    ## 重新启动（stop然后start）
./run.sh up         ## 容器中启动使用
```

说明一下默认的启动参数：

```text
jvm_option="$jvm_option -Duser.dir=$app_home -Dspring.config.location=$app_home/config/"

如果检测到${app_home}/config/prod 目录，则追加参数
jvm_option="$jvm_option -Dspring.profiles.active=prod"

如果java_agent设置为on（jar包加密），则追加参数
jvm_option="$jvm_option -javaagent:$app_home/lib/$app_name-$app_version.jar"
```

- install.sh

tar包的安装脚本，固定不需要修改

# 4. src/main/resources/config

配置文件的**格式约定：.yml**；     

配置文件的**目录约定：/resources/config**；     

如果启用profile，那么约定以dev和prod两个子目录进行区分，然后在`resources/config/application.yml`中引用，比如：

```text
## 避免单个配置文件中的配置过多而显得臃肿，建议使用多个文件来对不同领域的配置进行划分；
spring:
  config:
    activate:
      on-profile: dev
    import:
      - dev\application.yml     
      - dev\application-datasource.yml
      - dev\application-kafka.yml
      - dev\application-redis.yml
---
spring:
  config:
    activate:
      on-profile: prod
    import:
      - prod\application.yml
      - prod\application-datasource.yml
      - prod\application-kafka.yml
      - prod\application-redis.yml
```

# 5. src/main/resources/logback-spring.xml