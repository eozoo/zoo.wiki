- commons结构

```text
commons
   ├─commons-dependencies    ## 依赖管理，定义了一下常用的依赖和插件版本，针对maven工程；
   ├─commons-parent          ## 工程parent，定义了一些构建打包的插件设置，针对springboot工程；
   ├─commons-build           ## 构建定义，一些默认的构建脚本定义，执行maven compile后会拷贝到target目录下；
   ├─commons-archetype       ## 工程模板，定义mvc和ddd两个工程模板，方便工程初始化创建；
   ├─commons-tools           ## 常用工具类；
   ├─commons-framework       ## 工程framework，针对springboot-web工程的一个框架依赖；具体内容可以见《开发文档》；
```

- 依赖关系

![commons](https://github.com/user-attachments/assets/a90a30f9-eef6-4421-a078-118e4d2fd888)

- 其它说明

commons-dependencies中定义了代码检查插件maven-pmd-plugin，使用的《阿里代码规范》，默认会在编译之前检查代码规范，有的场景中可能不得不违背一些规范，那么对于这些文件，可以进行排除（也可以直接设置skip.pmd，但是不建议）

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