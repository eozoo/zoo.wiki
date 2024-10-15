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
    <version>2.8.2</version>
</parent>
```

如果是组件依赖包，使用`commons-dependencies`作为parent

```xml
<parent>
    <groupId>com.cowave.commons</groupId>
    <artifactId>commons-dependencies</artifactId>
    <version>2.8.2</version>
</parent>
```