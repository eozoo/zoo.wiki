> 约定一个默认的工程结构，希望在团队开发工作中，能使用统一的风格，减少不必要的沟通成本；

# 工程结构

```text
{artifactId}
   ├─bin                                      
   │  ├─env.properties                        ## 环境变量                   （默认，可覆盖）
   │  ├─setenv.sh                             ## 运行设置                   （默认，可覆盖）
   │  ├─run.sh                                ## 启动脚本                   （默认，可覆盖）
   │  └─install.sh                            ## Tar包安装脚本              （默认，可覆盖）
   ├─src
   │  └─main
   │     ├─java
   │     │  └─{package}                       ## 代码目录
   │     │     ├─...
   │     │     └─Application.java
   │     │      
   │     └─resources
   │        ├─smart-doc.json                  ## smart-doc接口文档描述
   │        ├─logback-spring.xml              ## logback日志配置             （默认，可覆盖）
   │        ├─sql                             ## liquibase数据库版本管理
   │        │  ├─changelog.yml
   │        │  ├─...
   │        ├─config                          ## 应用配置（约定放在config目录中，使用yml格式）
   │        │  ├─application.yml
   │        │  ├─dev
   │        │  │  ├─application.yml
   │        │  │  ├─...
   │        │  └─prod 
   │        │     ├─application.yml
   │        │     ├─...
   │        └─META-INF
   │           ├─zoo.yml                    ## 默认配置
   │           └─i18n                          ## 国际化资源
   │              ├─...
   │
   ├─tar.sh                                    ## Tar构建                   （默认，可覆盖）
   ├─deb.sh                                    ## Deb构建                   （默认，可覆盖）
   ├─rpm.sh                                    ## Rpm构建                   （默认，可覆盖）
   ├─docker.sh                                 ## Docker构建                （默认，可覆盖）
   ├─pom.xml    
   ├─favicon.ico                               ## 网页图标                   （默认，可覆盖）
   └─README.md
```

## 1. pom.xml

- 坐标约定

```xml
<groupId>{公司/组织}.{项目}</groupId>
<artifactId>{项目}-{应用}</artifactId>
```

- parent约定：

如果是springboot应用，使用`commons-parent`作为parent

```xml
<parent>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>commons-parent</artifactId>
    <version>2.7.6</version>
</parent>
```

如果是组件依赖包，使用`commons-dependencies`作为parent

```xml
<parent>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>commons-dependencies</artifactId>
    <version>2.7.6</version>
</parent>
```

- dependency约定：

对于springboot项目应用，使用`commons-framework`作为依赖

```xml
<dependency>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>commons-framework</artifactId>
</dependency>
```

## 2. 打包构建

> 对于默认的打包操作，在执行mvn compile之后，可以在target下面找到对应脚本，拷贝出来修改可以定制打包操作

除了打成springboot jar包之外，其它方式的打包在部署之后的目录结构统一如下所示：

```text
{app_home}                               
   ├─bin                                      
   │  ├─env.properties
   │  ├─run.sh
   │  └─setenv.sh
   ├─lib                                      
   │  └─{app_name}_{app_version}.jar
   └─config
   │  └─...
   └─log                                
      ├─boot.log
      ├─root.log
      └─access.log
```

### 2.1. jar

```text
maven clean install -Dbuild=jar
```

springboot默认的打包方式，整个打成一个jar包（其它的方式默认将config打在jar包之外），自己通过java -jar命令启动

### 2.2. tar

> Java环境设置：env.properties > 用户环境变量 > /etc/profile

```text
maven clean install -Dbuild=tar
```

Tar包方式比较通用，不依赖于包管理器，所以能适用于绝大多数Linux发行版；

默认提供安装脚本install.sh，考虑了覆盖安装、注册系统服务等问题，示例如下：

```text
root@Java:~/demo-mvc/target/demo-mvc_1.0.0# bash install.sh install
java version "17.0.6" 2023-01-17 LTS
Java(TM) SE Runtime Environment (build 17.0.6+9-LTS-190)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.6+9-LTS-190, mixed mode, sharing)
prepare to install demo-mvc, version: 1.0.0
demo-mvc(1.0.0) was already installed, continue to install [y/n](default: y)?  ## 是否覆盖安装（覆盖lib）
reuse the existing config and scripts [y/n](default: y)?                       ## 是否复用配置脚本
register as a system service [y/n](default: n)?                                ## 是否注册系统服务
demo-mvc 1.0.0 install complete
demo-mvc is running, sure to restart [y/n](default: y)?                        ## 是否重启
waiting for demo-mvc shutdown...
demo-mvc stoped in 0sec, pid=103366
[Effective java]: /home/cowave/dev/java/jdk17.0.6/bin/java
java version "17.0.6" 2023-01-17 LTS
Java(TM) SE Runtime Environment (build 17.0.6+9-LTS-190)
Java HotSpot(TM) 64-Bit Server VM (build 17.0.6+9-LTS-190, mixed mode, sharing)
Linux Java 5.4.0-198-generic #218-Ubuntu SMP Fri Sep 27 20:18:53 UTC ...
[Properties]: app_port=18080
[Arguments]:  -Xms256m -Xmx256m -XX:MetaspaceSize=128m -Duser.dir=/opt/cowave/demo-mvc ..
waiting for demo-mvc startup.....
demo-mvc started in 4sec, pid=105340             ## 如果env.properties配置了app_port，脚本启动时会探测端口
```

### 2.3. deb

> Java环境设置：env.properties > /etc/profile

```text
maven clean install -Dbuild=deb
```

适用于Debian系列的发行版，安装时默认注册为系统服务，也考虑了配置文件的安装覆盖问题

```text
root@Java:~/demo-mvc/target# dpkg -i demo-mvc_1.0.0.deb 
(Reading database ... 119065 files and directories currently installed.)
Preparing to unpack demo-mvc_1.0.0.deb ...
Unpacking demo-mvc (1.0.0) over (1.0.0) ...
Setting up demo-mvc (1.0.0) ...
reuse the existing config and scripts [y/n](default: y)?       ## 是否复用已有配置
demo-mvc is starting, see details with "journalctl -u demo-mvc"
```

### 2.4. rpm

> Java环境设置：env.properties > /etc/profile

```text
maven clean install -Dbuild=rpm
```

适用于Red Hat系列的发行版，安装时默认注册为系统服务，配置文件默认不覆盖（需要强制覆盖参数 --replacefiles）

```text
root@Java:~/demo-mvc/target/# rpm -ivh --nodeps demo-mvc-1.0.0-20241108.162658.x86_64.rpm 
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Updating / installing...
   1:demo-mvc-1.0.0-20241108.162658   ################################# [100%]
```

### 2.5. docker镜像

```text
maven clean install -Dbuild=docker
```

默认构建镜像使用的Dockfile如下，镜像名称：$app_name:$app_version

```text
FROM openjdk:17-oracle

WORKDIR ${app_home}

ADD bin ${app_home}/bin/
ADD classes/config ${app_home}/config/
ADD "$app_name"-"$app_version".jar ${app_home}/lib/

ENTRYPOINT ["bin/run.sh", "up"]
```

## 3. bin目录

bin目录中内容包括一些脚本和环境变量设置，具体如下

### 3.1. env.properties

环境变量设置（应用启动时读取，如果读取时发现环境变量中已经存在，则直接使用已经存在的环境变量），其作用是让开发可以将需要修改的配置统一提取到env.properties中，然后在配置文件中直接引用，这样运维人员不用关心程序具体的配置文件； 

默认内容如下：

```text
####################################################################### Jvm
#### java环境（默认取环境变量，这里可以覆盖）
java_home=
#### 应用启动参数（可分多行）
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
#java_agent=off

####################################################################### App
#### 应用目录（默认/opt/cowave/$app_name，这里可以覆盖）
app_home=
#### 应用名称（默认获取pom.xml中的<artifactId>，这里可以覆盖）
app_name=
#### 应用版本（默认取pom.xml中的<version>，这里可以覆盖）
app_version=
#### 环境Profile
app_profile=

####################################################################### Http
#### run.sh start会使用这个端口进行探测，docker启动可以忽略
#http_port=8080
```

### 3.2. setenv.sh

setenv.sh通常不用修改，如果修改如下方法可以改变安装启动过程中的一些行为；

- config

```text
# 启动时配置，可以根据env.properties中的变量做一些配置文件修改等操作
config(){
    return 0
}
```

- install_copy（仅针对Tar包）

```text
# 安装时拷贝（工作目录为安装包解压目录，默认已拷贝内容：bin、lib、config）
install_copy(){
    ## 示例：cp static $app_home
    return 0
}
```

### 3.3. run.sh

启动脚本run.sh默认不需要修改，提供了一些常用方法：

```text
./run.sh version    ## 打印应用版本
./run.sh status     ## 打印应用状态
./run.sh config     ## 重新应用配置（比如修改了setenv.sh的config()方法，可以根据环境变量重新修改配置文件）
./run.sh start      ## 启动应用（会尝试检测Http端口判断是否启动成功，端口见上面说明在env.properties中定义）
./run.sh stop       ## 停止应用
./run.sh restart    ## 重新启动（stop然后start）
./run.sh up         ## 容器中启动使用
```

- 说明一下默认的启动参数：

```text
jvm_option="$jvm_option -Duser.dir=$app_home -Dspring.config.location=$app_home/config/"

如果检测到${app_home}/config/prod 目录，则追加参数
jvm_option="$jvm_option -Dspring.profiles.active=prod"

如果java_agent设置为on（jar包加密），则追加参数
jvm_option="$jvm_option -javaagent:$app_home/lib/$app_name-$app_version.jar"
```

### 3.4. install.sh

针对Tar包的安装脚本，默认不需要修改，`bash install.sh {install|uninstall|reinstall}`

## 4. config

**文件格式约定：** .yml     

**文件路径约定：** src/main/resources/config     

如果启用profile，约定prod作为生产配置，通过子目录进行区分，然后在`resources/config/application.yml`中引用：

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

## 5. logback-spring.xml

**文件路径约定：** src/main/resources/logback-spring.xml

默认的logback-spring.xml配置会打印如下三个日志：

```text
access.log  ## restful接口日志，包括请求响应、以及处理过程；
root.log    ## 根日志，除去access之外的其它日志；
boot.log    ## 控制台日志
```

## 6. sql

对于应用数据库的版本，约定使用liquibase管理，sql文件目录：src/main/resources/sql

配置约定：（需要添加maven依赖）：

```yaml
spring:
  liquibase:
    enabled: true
    change-log: sql/changelog.yml
```

参考示例：https://github.com/cowave5/sys/blob/master/sys-admin/src/main/resources/sql/changelog.yml

## 7. smart-doc.json

对于接口文档，约定使用smart-doc管理，配置文件：src/main/resources/smart-doc.json

参考示例：https://github.com/cowave5/sys/blob/master/sys-admin/src/main/resources/smart-doc.json

## 8. zoo.yml

对于一些不用修改，但又需要显式配置的配置项，可以放到zoo.yml中，commons-framework会在应用启动时尝试加载；

目的是让config下的配置文件可以更简洁一些，约定文件路径：src/main/resources/META-INF/zoo.yml

## 9. i18n

对于国际化资源文件目录，一般约定如下配置：

```yaml
spring:
  messages:
    basename: META-INF/i18n/messages
```

## 10. src/main/java

对于代码package结构，不做过多的要求限制，提供了mvc和ddd两种工程模板，具体README中已有说明；

## 11. src/test

单元测试很多时候都需要依赖一些环境，比如各种数据库存储或消息中间件。推荐使用[testcontainers](https://java.testcontainers.org/)，它会基于docker拉起一个测试环境，并负责管理容器的生命周期，这样如果再结合liquibase数据库版本管理，那么每次测试都可以有一个干净的环境，而且不需要依赖任何已有的环境。

对于外部服务的Feign调用，可以手动创建接口实例并声明为`@Primary`，这样就可以在测试中模拟接口响应了

参考示例：https://github.com/eozoo/hub/tree/master/hub-admin/hub-admin-app/src/test