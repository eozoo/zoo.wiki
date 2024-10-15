# 文档目的

主要介绍下commons-framework中做了哪些工作，以及在开发中的一些约定；

限于个人水平和精力，虽然付出了不少时间，但难免还有一些不足或问题，如有更好的想法或意见，可以提出来进行改进；

# 1. 请求处理

## 1.1. 请求信息 Access

针对Restful请求，在Access中封装了一些请求信息，同时提供静态获取接口，方便在处理过程中获取：

```java
Access.accessId();    // 请求id
Access.accessIp();    // 请求ip
Access.accessUrl();   // 请求url
Access.accessTime();  // 请求时间
Access.page();        // mybatis-plus分页对象
Access.pageIndex();   // 分页参数 page
Access.pageSize();    // 分页参数 pageSize
Access.pageOffset();  // 分页offset
Access.accessToken(); // AccessToken实例
Access.userId();      // 用户id
... ...
```

## 1.2. 请求日志 AccessLogger

- 请求日志

请求日志会在`AccessFilter`中拦截和打印，包括请求方法，以及参数（区分body和请求行参数）等信息；

默认会拦截打印所有请求，当然也可以对默认配置进行修改：

```yaml
spring:
  access:
    patterns:
      - /*
```

对于`AccessFilter`没有拦截的请求，也会在Controller接口的入口处尝试拦截打印，不过打印的是方法签名中的参数；

- 响应日志

响应日志在Controller接口返回时打印，这里对不同日志级别做了下区分处理

```yaml
debug   打印请求和响应(附带响应内容)
info    打印请求和响应
warn    只打印非200响应(附带请求信息)
```

## 1.3. 请求响应 Response

- 响应头

对于在`AccessFilter`中拦截到的请求，都会在响应Header中设置`Access-Id`，方便根据响应排查请求处理的过程日志（access.log）

- 响应结构

一般的响应结构：

```json
{
  "code": "",      // 响应码 
  "msg": "",       // 响应描述
  "cause": "",     // 异常堆栈信息
  "data": {}       // 响应内容
}
```

分页请求的响应（关于分页参数的约定：页码可以使用`page`、`pageIndex`、`pageNum`，条目数使用`pageSize`）

```json
{
  "code": "",      // 响应码 
  "msg": "",       // 响应描述
  "cause": "",     // 异常堆栈信息
  "data": {
    "total": 100,  // 分页总数
    "list": []     // 分页条目
  }       
}
```

为了方便，提供了对应的静态构造器：

```java
Response.code(HttpCode code);             // status=200, code=#{code.code}, msg=#{code.msg}, data=null   
Response.data(HttpCode code, V data);     // status=200, code=#{code.code}, msg=#{code.msg}, data=#{data}
Response.msg(HttpCode code, String msg);  // status=200, code=#{code.code}, msg=#{msg}, data=null
Response.success();                   // status=200, code=200, msg="success", data=null
Response.success(V data);             // status=200, code=200, msg="success", data=#{data}
Response.success(V data, String msg); // status=200, code=200, msg=#{msg}, data=#{data}
Response.error();                 // status=200, code=500, msg="Internal Server Error", data=null
Response.error(String msg);       // status=200, code=500, msg=#{msg}, data=null
Response.page(List<E> list);              // status=200, code=200, msg="success", data=#{page}
Response.page(mybatisplus..Page<E> page); // status=200, code=200, msg="success", data=#{page}
```

- 响应码设置：

可以看到，Response的HttpStatus和错误码code都固定为【200】，使用HttpResponse则可以具体指定

```json
HttpResponse.code(HttpCode httpCode);         // status=#{HttpCode.status}, body=#{HttpCode.msg}
HttpResponse.body(HttpCode httpCode, V data); // status=#{HttpCode.status}, body=#{data}
HttpResponse.success();       // status=200, body=null
HttpResponse.success(V data); // status=200, body=#{data}
```

## 1.4. 异常处理 AccessAdvice

针对Restful请求，AccessAdvice会在返回时统一处理异常，根据类型进行不同的提示（支持国际化），默认进行如下转换：

```
HttpRequestMethodNotSupportedException   ##【400】不支持的请求方法
HttpMessageConversionException           ##【400】请求参数转换失败
AccessDeniedException                    ##【403】权限不足
IllegalArgumentException                 ##【400】非法参数:{0}
SQLException                             ##【500】数据操作失败
DuplicateKeyException                    ##【500】数据主键冲突
DataAccessException                      ##【500】数据访问失败
Exception                                ##【500】系统错误
BindException                            ##【400】Validation注解内容
ConstraintViolationException             ##【400】Validation注解内容
MethodArgumentNotValidException          ##【400】Validation注解内容
RemoteException                          ##【500】远程调用失败

RemoteAssertsException                   ##【500】异常msg
AssertsException                         ##【597】异常msg
HttpException                            ##【指定】异常msg
```

- 响应吗设置

对应异常场景，默认返回的Http状态码是由对应`HttpCode`定义的，不过在Java开发中，很多时候都习惯将HttpStatus固定为【200】，然后通过错误码code来区分，这种情况可以修改如下默认配置：

```yaml
spring:
  access:
    always-success: false  ## 改成true，httpStatus永远返回200
```

- 自定义异常提示

如果希望自定义异常提示，建议使用AssertsException或HttpException

```java
public class AssertsException extends RuntimeException {

    public AssertsException(String message, Object... args) {
        super(Messages.translateIfNeed(message, args));
    }

    // 异常放在前面，避免方法签名混淆
    public AssertsException(Throwable cause, String message, Object... args) { 
        super(Messages.translateIfNeed(message, args), cause);
    }
}
```

类似的，AssertsException的HttpStatus和错误码code都固定为【597】，使用HttpException则可以具体指定

```java
public class HttpException extends RuntimeException {

    private final int status;

    private final String code;

    public HttpException(HttpCode httpCode) {
        super(httpCode.getMsg());
        this.code = httpCode.getCode();
        this.status = httpCode.getStatus();
    }

    public HttpException(HttpCode httpCode, String message, Object... args) {
        super(Messages.translateIfNeed(message, args));
        this.code = httpCode.getCode();
        this.status = httpCode.getStatus();
    }

    public HttpException(int status, String code, String message, Object... args) {
        super(Messages.translateIfNeed(message, args));
        this.code = code;
        this.status = status;
    }

    // 异常放在前面，避免方法签名混淆
    public HttpException(Throwable cause, int status, String code, String message, Object... args) {
        super(Messages.translateIfNeed(message, args), cause);
        this.code = code;
        this.status = status;
    }
}
```

为了方便使用，也提供了对应的断言类`Asserts` 和 `HttpAsserts`

```java
public class Asserts {
    
    public static void isTrue(boolean expression, String message, Object... args) {
        if (!expression) {
            throw new AssertsException(message, args);
        }
    }
  
  ...
}

public class HttpAsserts {

    public static void isTrue(boolean expression, int status, String code, String message, Object... args) {
        if (!expression) {
            throw new HttpException(status, code, message, args);
        }
    }
  
    ...
}
```

- 定义异常处理

如果需要根据异常做一些处理，比如生成告警之类，可以声明一个AccessExceptionHandler实例

```java
public interface AccessExceptionHandler {

    void handler(Exception e, int status, Response<Void> response);
}
```

## 1.5. 国际化 Accept-Language

对于国际化参数，约定在Http Header中通过Accept-Language来传递，默认取值为：`Locale.CHINA`

- 国际化资源

在《工程构建》中已有描述，一般资源文件配置为：`META-INF/i18n/messages`

```yaml
## framework中定义了一个国际化资源文件：META-INF/i18n/messages-frame，不要重名就行
spring:
  messages:
    basename: META-INF/i18n/messages
```

- 国际化操作

对于国际化翻译，可以使用工具类`Messages`

```java
public class Messages {

    public static String msg(String key, Object... args) {
        return messageSource.getMessage(key, args, "not Support Key: " + key, getLanguage());
    }

    public static String msgWithDefault(String key, String defaultMessage, Object... args) {
        return messageSource.getMessage(key, args, defaultMessage, getLanguage());
    }  
}
```

- 异常提示国际化

对于Validation注解声明的校验，可以按照spring的默认约定，使用`{}`进行标识就会进行国际化翻译，比如：

```java
@NotBlank(message = "{user.notnull.account}")
private String userAccount;
```

但是Validation注解的message无法传递参数，参照它的形式，在AssertsException和HttpException中，我们也通过`{}`来表示提示信息是否需要国际化翻译，并支持传递占位符参数，比如：

```java
throw new AssertsException("{user.notnull.account}", args);
throw new HttpException(400, "400", "{user.notnull.account}", args);
 
或者
Asserts.notNull(userAccount, "{user.notnull.account}", args);
HttpAsserts.notNull(userAccount, 400, "400", "{user.notnull.account}", args);
```

## 1.6. 请求鉴权 Authorization

鉴权是基于spring-security实现，依赖需要自己声明：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
</dependency>
```

- 默认配置

```yaml
spring:
  access:
    token:
      header: Authorization
      salt: admin@cowave.com  ## 认证秘钥，要与Token发放服务保持一致，否则无法通过
      conflict: false         ## 是否检测登录冲突，（设置为true，那么除了超时，其它ip变化也会触发刷新accessToken)
      accessExpire: 3600      ## accessToken超时
      refreshExpire: 6400     ## refreshToken超时
      ignoreUrls:
```

关于Token鉴权的流程：

![token](https://github.com/user-attachments/assets/24f3611b-4a42-4aeb-9d91-27a574c0414c)

- Api

如果引入了security依赖，默认会对所有的请求进行鉴权，可以自己对鉴权行为进行一些设置

```java
@EnableGlobalMethodSecurity(prePostEnabled = true, securedEnabled = true)
@RequiredArgsConstructor
public class SecurityConfiguration {
    
    private final AccessConfiguration accessConfiguration;

    private final TokenService tokenService;

    private String[] permitAll(){
            List<String> list = new ArrayList<>(PERMIT_ALL);
            list.addAll(accessConfiguration.tokenIgnoreUrls());
            return list.toArray(new String[0]);
      }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
        httpSecurity.csrf().disable();
        httpSecurity.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);
        httpSecurity.headers().frameOptions().disable();
        httpSecurity.authorizeRequests().antMatchers(permitAll()).permitAll().anyRequest().authenticated();
        TokenAuthenticationFilter tokenAuthenticationFilter = new TokenAuthenticationFilter(tokenService);
        httpSecurity.addFilterBefore(tokenAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return httpSecurity.build();
    }

    // 对于permitAll的url，仍然会走TokenAuthenticationFilter，如下声明可以彻底忽略掉鉴权校验
    @Bean
    public WebSecurityCustomizer webSecurityCustomizer(){
        return (web) -> web.ignoring().antMatchers(permitAll());
    }
}
```

- 操作权限 / 数据权限【403】

上面讨论的是针对访问鉴权，要求用户在访问之前先进行登录，在登录之后可能还要限制操作权限或数据权限；

对于【操作权限】，默认定义的"permit"提供了一些常见的鉴权判断（不满足，可以再自行定义）：

```java
@Component("permit")
public class Permission {
    public boolean isAdmin();                     // 是否管理员
    public boolean hasRole(String role);          // 是否拥有角色
    public boolean hasPermit(String permission);  // 是否拥有权限/菜单
    public boolean isCurrentCluster();            // 是否登录的当前集群
}
```

这样在Controller接口上可以通过`@PreAuthorize`对接口操作进行一些鉴权判断

```java
@PreAuthorize("@permit.hasRole('sysAdmin')")
@GetMapping("/list")
public Response<Page<SysConfig>> list(SysConfig config){
   return Response.page(configService.selectConfigList(config));
}
```

类似的，对于增删改之类的【数据权限】（查询类的数据权限过滤这里做不到），也可以自行定义一些判断处理，比如：

```java
@Component("scope")
public class ScopeHandler {
    public boolean isDataOwner(Oplog oplog){
        return Objects.equals(oplog.getId(), Access.userId());
    }
}
```

然后在接口上添加数据权限判断：

```java
@PreAuthorize("@scope.isDataOwner(#oplog)")
@PostMapping("/post")
public Response<Void> post(@RequestBody Oplog oplog) {
    testService.post(oplog);
    return Response.success();
}
```

## 1.7. 操作日志 Operation

对于操作日志，定义了如下注解：

```java
public @interface Operation {

  /**
   * 操作类型
   */
  String type() default "";

  /**
   * 操作动作
   */
  String action() default "";

  /**
   * 操作描述，支持SPEL，可用参数
   * <p> 1.方法入参
   * <p> 2.resp: 返回值
   * <p> 3.exception: 异常对象
   */
  String summary() default "";

  /**
   * 操作处理，支持SPEL，可用参数：
   * <p> 1.opHandler: 处理类
   * <p> 2.方法入参
   * <p> 3.resp: 返回值
   * <p> 4.exception: 异常对象
   * <p> 5.opInfo: 操作信息（类型 OperationInfo）
   * <p>
   * <p> 示例：opHandler.handle(opInfo, resp, exception, ...)
   */
  String expr();

  /**
   * 日志处理类（spring bean）
   */
  Class<?> handler();

  /**
   * 是否异步处理
   */
  boolean isAsync() default false;
}
```

- 示例

summary和expr支持SPEL表达式，可以通过handler指定一个自定义的springBean，然后在expr中通过#opHandler引用其方法处理

```java
@Operation(type = "test", action = "get", summary = "获取：#{#id}", expr = "#opHandler.xxx(#id, #opInfo, #resp, #exception)", handler = OplogHandler.class)
@GetMapping("/get")
public Response<String> get(String id) {
    return Response.success(testService.get(id));
}

@Operation(type = "test", action = "get", summary = "新增：#{#oplog.name}", expr = "#opHandler.xxx(#oplog, #opInfo, #resp, #exception)", handler = OplogHandler.class)
@PostMapping("/post")
public Response<Void> post(@RequestBody Oplog oplog) {
    testService.post(oplog);
    return Response.success();
}
```

# 2. 数据库操作

## 2.1. 依赖声明

对于spring应用如果需要进行数据库操作，那么需要引入对应的数据库驱动，以及spring-jdbc依赖，：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
```

- mybatis

不过一般我们都是基于mybatis进行操作的，所以只需要引入mybatis，就间接引入了jdbc依赖

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
</dependency>
```

- pageHelper

也可以引入pageHelper，其对mybatis分页操作进行了简化，只要检测到分页参数，就会自动进行分页查询

```xml
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
</dependency>
```

这样在Controller中进行分页查询时，可以如下：

```java
@PostMapping("/list")
public Response<Response.Page<SysUser>> list(@RequestBody SysUser sysUser) {
    return Response.page(sysUserService.list(sysUser));
}
```

- mybatis-plus

如果引入mybatis-plus，可以进一步简化sql操作，对于其分页操作，也可以通过Response.page构造响应

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
</dependency>
```

## 2.2. 多数据源配置

对于单个数据源，按照默认的配置就行；如果有多个数据源，那么可以如下配置dynamic：（要求有且仅有一个primary数据源）

```yaml
spring:
  datasource:
    dynamic:
      primary:
        driverClassName: com.oscar.Driver
        url: jdbc:oscar://10.64.193.52:2003/osrdb
        username: db_xx1
        password: 12345678
      db_xx2:，
        driverClassName: com.oscar.Driver
        url: jdbc:oscar://10.64.193.52:2003/osrdb
        username: db_xx2
        password: 12345678
```

默认都是对primary数据源进行操作，如果想对指定的数据源进行操作，可以如下方式指定（不支持跨数据源的事务）：

```java
@DataSource("db_xx2")
public SysConfig selectConfigById(Long configId){
    return configMapper.selectConfig(config);
}
```

spring默认使用的数据源是HikariDataSource，当然也可以使用阿里的DruidDataSource，多数据源也作了支持

```xml
<dependency>
    <groupId>com.alibaba</groupId> 
    <artifactId>druid-spring-boot-starter</artifactId>
</dependency>
```

## 2.3. 数据库方言兼容

可能存在这样的场景：同一个应用需要兼容不同数据库的sql，那么可以使用mybatis提供的databaseId来标记区分，

```xml
<update id="updateTransponderUsage" databaseId="mysql">
    ...   
</update>

<update id="updateUpBeamUsage" databaseId="postgres">
    ...
</update>
```

提供了DatabaseIdProvider实现，约定了对以下4种系列的数据库支持

```java
// DB_PRODUCT.put("OSCAR", "oscar");
// DB_PRODUCT.put("MySQL", "mysql");
// DB_PRODUCT.put("Oracle", "oracle");
// DB_PRODUCT.put("PostgreSQL", "postgres");
        
@Override
public String getDatabaseId(DataSource dataSource) throws SQLException {
    try(Connection connection = dataSource.getConnection()){
        String product = connection.getMetaData().getDatabaseProductName();
        return DB_PRODUCT.get(product);
    }
}
```

## 2.4. 数据库版本管理

对于业务数据库的版本，约定使用liquibase来进行管理《工程构建》，方便以增量的形式来升级应用数据库，需要自行声明依赖：

```xml
<dependency>
    <groupId>org.liquibase</groupId>
    <artifactId>liquibase-core</artifactId>
</dependency>
```

- 配置

对于changelog.yml的文件路径，约定如下配置：

```yaml
spring:
  liquibase:
    enabled: true
    change-log: sql/changelog.yml
```

