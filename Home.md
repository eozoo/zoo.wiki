![commons](https://github.com/user-attachments/assets/a90a30f9-eef6-4421-a078-118e4d2fd888)

- commons-dependencies

针对maven工程，定义了一下常用的依赖和插件版本；

比如对代码检查定义了maven-pmd-plugin，默认会在编译之前检查代码规范，有的场景中可能不得不违背一些规范，那么对于这些文件，可以进行排除（也可以设置skip.pmd，但是不建议）

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-pmd-plugin</artifactId>
            <configuration>
                <excludes>
                    <exclude>**/access/AccessLogger.java</exclude>
                </excludes>
            </configuration>
        </plugin>
    </plugins>
</build>
```

- commons-parent

针对springboot应用，进一步定义了一些打包插件，以及配置（比如打jar包排除哪些文件）；

- commons-build

构建脚本定义，在maven构建开始时会拷贝到对应工程的target目录下；

- commons-tools

一些常用的java工具类归类收集；

- commons-framework

针对springboot-web应用的一个通用依赖，具体内容可以见《开发文档》；
