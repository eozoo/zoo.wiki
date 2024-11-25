- commons结构

```text
commons
   ├─commons-dependencies    ## 依赖管理（一些常用的依赖和插件版本声明）；
   ├─commons-parent          ## 工程parent（针对springboot工程，进一步声明的插件和配置，比如构建打包之类）
   ├─commons-build           ## 构建定义（提供的默认构建脚本，在maven compile后可以在target下看到）
   ├─commons-archetype       ## 工程模板（定义了mvc和ddd两个工程模板，可以通过命令创建工程）
   ├─commons-response        ## 响应规范
   ├─commons-tools           ## 工具类
   ├─commons-framework       ## 工程framework（针对springboot web工程的框架依赖，具体内容可以见《开发文档》）
```

- 依赖关系

![](https://github.com/cowave5/public/blob/master/img/commons.jpg)

- 其它说明

commons-dependencies中定义了代码检查插件maven-pmd-plugin，使用的《阿里代码规范》，默认会在编译之前检查代码规范；

> 我们添加代码规范检查并不是要妨碍大家写代码，而是希望通过提前代码检查能避免掉一些不必要的错误，可能有时在一些场景中不得不违背一些规范，那么对于这些文件，可以进行排除（如下所示），或者也可以在properties中配置`<skip.pmd>true</skip.pmd>`，直接跳过检查（但是不建议）

有的场景中可能不得不违背一些规范，那么对于这些文件，可以进行排除（也可以直接设置skip.pmd，但是不建议）

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-pmd-plugin</artifactId>
            <configuration>
                <excludes>
                    <exclude>**/logging/*.java</exclude>
                </excludes>
            </configuration>
        </plugin>
    </plugins>
</build>
```