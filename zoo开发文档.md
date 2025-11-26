# 文档目的

主要说明下zoo-framework中做了哪些工作，以及在开发中的一些约定；

限于水平和精力，虽然已经付出了不少时间，但还是有很多需要完善和改进的地方，如果有更好的想法或意见，请留言issues；

# 版本信息

> 这里考虑的问题是程序部署之后如何查看版本信息，比如应用版本、构建时间、以及Git提交信息；

zoo默认提供的打包方式会将这些信息记录到打包内容中，可以通过以下三种方式查看：

- Http端点

访问端点`/actuator/info`，可以看到如下信息：

```json
{
  "application": {
    "name": "demo-mvc",
    "version": "1.0.0",
    "build": "2024-10-06 20:37:00"
  },
  "commit": {
    "commit-id": "master 60309e4",
    "commit-msg": "测试",
    "Author": "shanhm1991@163.com",
    "Time": "2024-10-05 16:39:40"
  }
}
```

访问端点`/actuator/git`，看到的信息会更全一些：

```json
{
  "app.name": "demo-mvc",
  "app.version": "1.0.0",
  "build.time": "2024-10-06 20:37:00",
  "git.branch": "master",
  "git.build.host": "MacBook-Air.local",
  "git.build.time": "2024-10-06 20:36:54",
  "git.build.user.email": "shanhm1991@163.com",
  "git.build.user.name": "shanhm1991",
  "git.build.version": "1.0.0",
  "git.closest.tag.commit.count": "",
  "git.closest.tag.name": "",
  "git.commit.author.time": "2024-10-05 16:39:40",
  "git.commit.committer.time": "2024-10-05 16:39:40",
  "git.commit.id": "60309e47d6fa47be1dc85735020a3518431ddbba",
  "git.commit.id.abbrev": "60309e4",
  "git.commit.id.describe": "60309e4-dirty",
  "git.commit.id.describe-short": "60309e4-dirty",
  "git.commit.message.full": "测试",
  "git.commit.message.short": "测试",
  "git.commit.time": "2024-10-05 16:39:40",
  "git.commit.user.email": "shanhm1991@163.com",
  "git.commit.user.name": "shanhm1991",
  "git.dirty": "true",
  "git.local.branch.ahead": "0",
  "git.local.branch.behind": "0",
  "git.remote.origin.url": "https://gitlab.cowave.com/java/demo.git",
  "git.tags": "",
  "git.total.commit.count": "24"
}
```

- 启动日志

启动日志在默认的Banner下面会打印一行程序版本信息（构建时间 分支 提交id）

```text
...
:: Spring Boot 2.7.0 :: demo-mvc 1.0.0 :: build(2024-11-06 20:37:00 master 60309e47d6fa47be1dc85735020a3518431ddbba)
...
```

- 脚本命令

如果以上两种方式都不方便的情况下，也可以通过脚本命令查看：

```text
## ./bin/run.sh version

demo-mvc: 1.0.0
commit: remotes/origin/master 60309e47d6fa47be1dc85735020a3518431ddbba
build: 2024-10-06 20:37:00
install: 2024-10-06 20:37:21
```

# 1. 请求处理

## 1.1. 请求信息 Access

针对Restful请求，在Access中封装了一些请求信息，同时提供静态获取接口，方便在处理过程中获取：

```java
Access.accessId();    // 请求id，对应Header中的X-Request-ID
Access.accessIp();    // 请求ip
Access.accessUrl();   // 请求url
Access.accessTime();  // 请求时间
Access.page();        // mybatis-plus分页对象
Access.pageIndex();   // 分页参数 page
Access.pageSize();    // 分页参数 pageSize
Access.pageOffset();  // 分页offset
Access.userDetails(); // AccessUserDetails信息
Access.userId();      // 用户id
... ...
```

## 1.2. 请求日志 AccessLogger

- 请求日志

请求日志会在 AccessFilter 中拦截和打印，包括请求方法，以及参数信息；

默认会拦截打印所有请求，也可以配置拦截指定的Url（规则参照servelet的路径匹配）：

```yaml
spring:
  access:
    urlPatterns:
      - /*
```

- 响应日志

响应日志在Controller接口返回时打印，并对不同日志级别做了如下区分处理

```yaml
debug   打印请求和响应(附带响应内容)
info    打印请求和响应
warn    只打印非200响应(附带请求信息)
```

关于access.log的日志级别，可以如下设置：

```xml
<logger name="com.cowave.zoo.framework.access.AccessLogger" level="warn"/>
```

## 1.3. 请求响应 Response

- 响应头

AccessFilter 默认会在响应Header中设置一个`X-Request-ID`，方便根据响应排查日志（access.log）

其它也支持一些响应头设置，比如防XSS攻击的CSP白名单，以及跨域限制，对应如下默认配置：

```yaml
spring:
  access:
    content-security-policy:
    cross:
      allow-origin: "*"
      allow-methods: "*"
      allow-headers: "*"
      allow-credentials: true
```

- 响应结构

一般的响应结构：

```text
{
  "code": "",      // 响应码 
  "msg": "",       // 响应描述
  "cause": "",     // 异常堆栈信息
  "data": {}       // 响应内容
}
```

分页响应（关于分页请求的参数约定：页码可以使用`page`、`pageIndex`、`pageNum`，条目数使用`pageSize`）

```text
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

为了方便，定义了对应的静态构造器：

```text
Response.code(ResponseCode responseCode);             // status=200, code=#{responseCode.code}, msg=#{responseCode.msg}, data=null   
Response.data(ResponseCode responseCode);             // status=200, code=#{responseCode.code}, msg=#{responseCode.msg}, data=#{data}
Response.msg(ResponseCode responseCode, String msg);  // status=200, code=#{responseCode.code}, msg=#{msg}, data=null
Response.success();                                   // status=200, code=200, msg="success", data=null
Response.success(V data);                             // status=200, code=200, msg="success", data=#{data}
Response.success(V data, String msg);                 // status=200, code=200, msg=#{msg}, data=#{data}
Response.error();                                     // status=200, code=500, msg="Internal Server Error", data=null
Response.error(String msg);                           // status=200, code=500, msg=#{msg}, data=null
Response.page(List<E> list);                          // status=200, code=200, msg="success", data=#{page}
Response.page(mybatisplus..Page<E> page);             // status=200, code=200, msg="success", data=#{page}
```

- 响应码设置：

可以看到，上面Response的Http状态永远固定为[200]，但如果使用HttpResponse，则可以自己指定

```text
HttpResponse.code(ResponseCode responseCode);         // status=#{responseCode.status}, body=#{responseCode.msg}
HttpResponse.body(ResponseCode responseCode, V data); // status=#{responseCode.status}, body=#{data}
HttpResponse.success();                               // status=200, body=null
HttpResponse.success(V data);                         // status=200, body=#{data}
```

## 1.4. 异常处理 AccessAdvice

> 请优先使用标准异常，如果要定义新的异常类型，先评估下能否复用已经定义的 AssertsException 或 HttpException

针对Restful请求，AccessAdvice会在返回时处理异常，根据类型进行不同的提示（支持国际化），默认进行如下转换：

```
IllegalArgumentException                 ##【500】非法参数
SQLException                             ##【500】数据操作失败
DuplicateKeyException                    ##【500】数据主键冲突
DataAccessException                      ##【500】数据访问失败
Exception                                ##【500】系统错误
AccessDeniedException                    ##【403】权限不足
BindException                            ##【400】Validation注解内容
ConstraintViolationException             ##【400】Validation注解内容
MethodArgumentNotValidException          ##【400】Validation注解内容
HttpRequestMethodNotSupportedException   ##【400】不支持的请求方法
HttpMessageConversionException           ##【400】请求参数转换失败

AssertsException                         ##【597】异常msg
HttpException                            ##【指定】异常msg
HttpWarnException                        ##【指定】异常msg（异常日志只打印e.message）
HttpHintException                        ##【指定】异常msg（不打印异常日志）
```

- 响应码设置

对于异常响应，Http状态默认根据异常确定，不过在Java开发中，很多习惯将Http状态固定为[200]，然后通过错误码code区分，这种情况可以修改如下配置：

```yaml
spring:
  access:
    always-success: false  ## 改成true，Http响应的状态永远200
```

- 自定义异常提示

如果希望自定义异常提示，请使用`AssertsException`或`HttpException`（其它异常的提示会被转化）

```java
public class AssertsException extends RuntimeException {

    public AssertsException(String message, Object... args) {
        super(Messages.translateIfNeed(message, args));
    }

    public AssertsException(Throwable cause, String message, Object... args) { 
        super(Messages.translateIfNeed(message, args), cause);
    }
}
```

`AssertsException`的Http状态和错误码code固定为[597]，如果希望自己指定，可以使用`HttpException`

```java
public class HttpException extends RuntimeException {

    private final int status;

    private final String code;
    
    // ... ...
}
```

为了使用方便，framework中也提供了对应的断言类`Asserts` 和 `HttpAsserts`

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

如果需要对请求拦截的异常做进一步处理，比如生成告警之类，可以自己实现一个AccessExceptionHandler实例

```java
public interface AccessExceptionHandler {

    void handler(Exception e, int status, Response<Void> response);
}
```

## 1.5. 国际化 Accept-Language

对于国际化参数，约定在Http Header中通过Accept-Language来传递，默认取值为：`Locale.CHINA`

- 国际化资源

在《工程构建》中已有描述，一般资源文件约定如下配置：

```yaml
## framework中已经定义了一个国际化资源文件：META-INF/i18n/messages-frame，注意不要重名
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

对于Validation注解声明的校验，可以按照spring的约定，使用`{}`进行标识就会进行国际化翻译，比如：

```java
@NotBlank(message = "{user.notnull.account}")
private String userAccount;
```

参照上面的处理，在`AssertsException`和`HttpException`中也通过`{}`来表示提示信息是否需要国际化翻译，并支持了传递占位符参数，比如：

```java
throw new AssertsException("{user.notnull.account}", args);
throw new HttpException(400, "400", "{user.notnull.account}", args);
```

或者可以更简洁一点，通过断言来判断

```java
Asserts.notNull(userAccount, "{user.notnull.account}", args);
HttpAsserts.notNull(userAccount, 400, "400", "{user.notnull.account}", args);
```

## 1.6. 请求鉴权 Authorization

鉴权是基于spring-security实现，需要声明依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

framework中默认定义了如下三种认证方式，如果不能满足，也可以自己定义SecurityFilterChain进行覆盖

### 1.6.1. Basic鉴权

```java
@ConditionalOnMissingBean(value = {SecurityFilterChain.class, WebSecurityConfigurerAdapter.class})
@ConditionalOnProperty(name = "spring.access.auth.mode", havingValue = "basic", matchIfMissing = true)
@Bean
public SecurityFilterChain basicSecurityFilterChain(HttpSecurity httpSecurity) throws Exception {
    if (ArrayUtils.isNotEmpty(accessProperties.authUrls())) {
        httpSecurity.requestMatchers(requestMatchers ->
                requestMatchers.antMatchers(accessProperties.authUrls())
        );
    }
    // 允许跨域
    httpSecurity.csrf().disable();
    // 无状态会话
    httpSecurity.sessionManagement().sessionCreationPolicy(SessionCreationPolicy.STATELESS);
    // 取消X-Frame-Options，允许嵌入到<iframe>
    httpSecurity.headers().frameOptions().disable();
    // username:password Base64编码
    httpSecurity.httpBasic();
    if (accessProperties.authEnable()) {
        if (ArrayUtils.isNotEmpty(accessProperties.ignoreUrls())) {
            httpSecurity.authorizeRequests().antMatchers(accessProperties.ignoreUrls()).permitAll().anyRequest().authenticated();
        } else {
            httpSecurity.authorizeRequests().anyRequest().authenticated();
        }
    } else {
        httpSecurity.authorizeRequests().anyRequest().permitAll();
    }
    return httpSecurity.build();
}
```

- 对应如下默认配置

```yaml
spring:
  access:
    auth:
      enable: true                  ## 请求是否进行认证
      mode: basic                   ## 认证方式
      authUrls:                     ## 需要认证的url（默认所有url）
      ignoreUrls:                   ## 需要认证的url中进行忽略的
      users:                        ## 用户配置（如果自己定义了UserDetailsService，则此配置被忽略）
        - username: cowave
          password: Cowave@123
          roles:
            - sysAdmin
```

### 1.6.2 AccessToken鉴权

- 在spring-security的基础上，还需要添加Jwt依赖

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt</artifactId>
</dependency>
```

- 对应如下默认配置

```yaml
spring:
  access:
    auth:
      enable: true                       ## 请求是否进行认证
      mode: accessToken                  ## 认证方式（需要自己配置）
      tokenStore: header                 ## Token存储方式：header/cookie
      tokenKey: Authorization            ## Token存储key
      accessExpire: 86400                ## accessToken超时，默认一天
      accessSecret: access@cowave.com    ## accessToken密钥
      authUrls:                          ## 需要认证的url
      ignoreUrls:                        ## 需要认证的url中进行忽略的
      basicUrls:                         ## 保持basic认证的url（这些url会合并到ignoreUrls中）
      users:                             ## 用户配置（如果自己定义了UserDetailsService，则此配置被忽略）
        - username: cowave
          password: Cowave@123
          userNick: cowave
          userId: 1
          userCode: 1
          userProperties:
            p1: test
          roles:
            - sysAdmin
          permissions:
            - '*'
          deptId: 1
          deptCode: 1
          deptName: cowave
```

- 鉴权流程：

服务端不做任何存储，由客户端自己保证在AccessToken超时之前向服务端请求刷新

![](https://github.com/cowave5/public/blob/master/img/accessToken.jpg)

- 示例：

如果作为鉴权服务需要提供Token的授权和刷新，可以简单如下实现：

```java
private final AuthenticationManager authenticationManager;

private final BearerTokenService bearerTokenService;

@GetMapping("/login")
public Response<AccessUserDetails> login(String account, String passwd) {
    Authentication authentication =
            authenticationManager.authenticate(new UsernamePasswordAuthenticationToken(account, passwd));
    return Response.success((AccessUserDetails) authentication.getPrincipal());
}

@GetMapping("/refresh")
public Response<String> refresh() throws Exception {
    return Response.success(bearerTokenService.refreshAccessToken());
}
```

### 1.6.3 RefreshToken鉴权

- 在spring-security和Jwt的基础上，还需要添加Redis依赖（服务端需要存储）

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

- 对应配置

```yaml
spring:
  access:
    auth:
      enable: true                       ## 请求是否进行认证
      mode: refreshToken                 ## 认证方式（需要自己配置）
      tokenStore: header                 ## Token存储方式：header/cookie
      tokenKey: Authorization            ## Token存储key
      accessExpire: 86400                ## accessToken超时，默认一天
      accessSecret: access@cowave.com    ## accessToken密钥
      refreshExpire: 604800              ## refreshExpire超时，默认7天
      refreshSecret: refresh@cowave.com. ## refreshExpire密钥
      authUrls:                          ## 需要认证的url
      ignoreUrls:                        ## 需要认证的url中进行忽略的
      basicUrls:                         ## 保持basic认证的url（这些url会合并到ignoreUrls中）
      users:                             ## 用户配置（如果自己定义了UserDetailsService，则此配置被忽略）
        - username: cowave
          password: Cowave@123
          userNick: cowave
          userId: 1
          userCode: 1
          userProperties:
            p1: test
          roles:
            - sysAdmin
          permissions:
            - '*'
          deptId: 1
          deptCode: 1
          deptName: cowave
```

- 鉴权流程：

RefreshToken的密钥由鉴权服务单独保存，AccessToken的密钥与资源服务共享

![](https://github.com/cowave5/public/blob/master/img/token.jpg)

> 构造Token信息时可以设置属性accessUnique：是否限制同一账号的登录设备
>        
> 资源服务在验证accessToken时，除了验证是否过期，还会验证客户端ip（鉴权服务在创建accessToken时会写入一些客户端信息，比如ip、设备标识或区域信息），如果不一致，资源服务会返回498，要求刷新accessToken；       
>        
> 鉴权服务在刷新refreshToken时，会比较id（创建Token时生成的一个随机id)，如果刷新时发现客户端refreshToken与服务端中的id不一致，那么证明此时的客户端与当初申请refreshToken的客户端不一致，说明有其它设备刷新过Token，鉴权服务会返回401，拒绝刷新；

- 示例：

类似的，如果作为鉴权服务需要提供Token的授权和刷新，可以如下实现：

```java
private final AuthenticationManager authenticationManager;

private final BearerTokenService bearerTokenService;

@GetMapping("/login")
public Response<AccessUserDetails> login(String account, String passwd) {
    Authentication authentication =
            authenticationManager.authenticate(new UsernamePasswordAuthenticationToken(account, passwd));
    return Response.success((AccessUserDetails) authentication.getPrincipal());
}

@GetMapping("/refresh")
public Response<AccessUserDetails> refresh(String refreshJwt){
    return Response.success(bearerTokenService.refreshAccessRefreshToken(refreshJwt));
}
```

### 1.6.4 操作权限 PreAuthorize

上面讨论的是针对访问鉴权，要求用户在访问之前先进行登录，而在登录之后可能还要进一步限制操作权限或数据权限；

默认定义了一个"permit"，提供一些常见的鉴权判断（如果不能满足，可以自己另外定义）：

```java
@Component("permit")
public class Permission {
    public boolean isAdmin();                     // 是否管理员
    public boolean hasRole(String role);          // 是否拥有角色
    public boolean hasPermit(String permission);  // 是否拥有权限/菜单（英文":"分隔，最左匹配，支持"*"通配）
    public boolean isCurrentCluster();            // 是否登录的当前集群
}
```

这样在Controller接口上可以通过`@PreAuthorize`进行一些鉴权判断，不通过会返回[403]

```java
@PreAuthorize("@permit.hasRole('sysAdmin')")
@GetMapping("/list")
public Response<Page<SysConfig>> list(SysConfig config){
   return Response.page(configService.selectConfigList(config));
}
```

### 1.6.5 数据权限

对于数据权限，如果是增删改之类的操作，比较容易实现，可以类似操作权限一样判断，直接返回true/false，比如：

```java
@Component("scope")
public class ScopeHandler {
    public boolean isDataOwner(Oplog oplog){
        return Objects.equals(oplog.getId(), Access.userId());
    }
}
```

```java
@PreAuthorize("@scope.isDataOwner(#oplog)")
@PostMapping("/post")
public Response<Void> update(@RequestBody Oplog oplog) {
    // ...
    return Response.success();
}
```

如果是查询范围限制之类的数据权限，可以在返回true之前在上下文中设置一些限制条件，后面查询时再转化为sql条件之类：

```java
@Component("scope")
public class ScopeHandler {
    public boolean isDataOwner(Oplog oplog){
        if({是否不允许查询}){
            return false;
        }

        // 上下文中设置一些查询限制条件，后面具体查询操作时进行过滤

        return true;
    }
}
```

## 1.7. 请求限制 AccessLimit

对于请求限流，定义了如下注解

```java
public @interface AccessLimit {

    /**
     * 滑动窗口时间(ms)
     */
    long period() default 1000;

    /**
     * 请求限制次数
     */
    long limits() default 1;

    /**
     * 提示消息
     */
    String message() default "{frame.access.limit}";

    /**
     * 区分ip
     */
    boolean limitWithIp() default false;

    /**
     * 区分用户
     */
    boolean limitWithUser() default false;

    /**
     * 区分key（SPEL）
     */
    String limitWithKey() default "";
}
```

默认基于Redis的Zset实现，思路如下图所示（如果没有引入Redis依赖，则本地调用Guava的RateLimit Api实现，先将限制转换成每秒请求数，然后调用Api，效果略微区别）；

![](https://github.com/cowave5/public/blob/master/img/limit_redis.jpg)

另外，基于RateLimit Api，在内部方法调用中，也提供了一个注解来限制调用频次

```java
public @interface CallerLimit {

    /**
     * 默认（类名 + 方法名）
     */
    String name() default "";

    /**
     * 每秒次数限制
     */
    double permitsPerSecond();

    /**
     * 等待时间（-1表示一直阻塞）
     */
    long waitTime() default 0;

    /**
     * 时间单位
     */
    TimeUnit timeUnit() default TimeUnit.SECONDS;
}
```

但是注解在超过限制时会抛出异常，很多时候可能更希望静默处理，所以也定义了一个 LimitHelper

```java
public class LimitHelper {
    public static void acquire(String name, double permitsPerSecond);
    public static boolean tryAcquire(String name, double permitsPerSecond);
    public static boolean tryAcquire(String name, double permitsPerSecond, long waitTime, TimeUnit timeUnit);
}
```

## 1.8. 操作日志 Operation

对于操作日志，定义了如下注解：

```java
public @interface Operation {

    /**
     * 操作模块
     */
    String module() default "";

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
    String desc() default "";

    /**
     * 操作处理，支持SPEL，可用参数：
     * <p> 1.方法入参
     * <p> 2.resp: 返回值
     * <p> 3.exception: 异常对象
     * <p> 4.opInfo: 操作信息（类型 OperationInfo）
     * <p>
     * <p> 示例：xxxHandler.doSomething(opInfo, resp, exception, ...)
     */
    String expr() default "";

    /**
     * 处理标识
     */
    String flag() default "";

    /**
     * 是否异步处理
     */
    boolean isAsync() default false;
}
```

- 全局处理

可以实现以下接口，声明一个全局操作日志处理（只能声明一个实例）

```java
public interface OperationHandler {

    void handle(OperationInfo operationInfo, Map<String, Object> args, Object resp, Exception e);
}
```

- 指定处理

expr支持通过SPEL表达式来描述处理，处理类可以是任何的springBean，其优先级会高于上面的OperationHandler

```java
@Operation(type = "test", action = "get", desc = "获取：#{#id}", expr = "#opHandler.xxx(#id, #opInfo, #resp, #exception)")
@GetMapping("/get")
public Response<String> get(String id) {
    return Response.success(testService.get(id));
}

@Operation(type = "test", action = "add", desc = "新增：#{#oplog.name}", expr = "#opHandler.xxx(#oplog, #opInfo, #resp, #exception)")
@PostMapping("/post")
public Response<Void> post(@RequestBody Oplog oplog) {
    testService.post(oplog);
    return Response.success();
}
```

# 2. 数据库操作

## 2.1. 依赖声明

- spring-jdbc

对于spring应用如果进行数据库操作，至少需要引入spring-jdbc依赖，以及对应的数据库驱动：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
```

- mybatis

不过一般不会直接引用spring-jdbc，而是会引用一些持久化框架（比如mybatis），也就间接引入了jdbc依赖

```xml
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
</dependency>
```

- pageHelper

或者更进一步，直接引入pageHelper，其简化了mybatis的分页操作

```xml
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
</dependency>
```

framework中会检测分页条件，如果传了分页参数默认会进行分页处理，对应在Controller中可以简单如下：

```java
@PostMapping("/list")
public Response<Response.Page<SysUser>> list(@RequestBody SysUser sysUser) {
    return Response.page(sysUserService.list(sysUser));
}
```

- mybatis-plus

引入mybatis-plus，可以进一步简化sql操作，对于其分页操作，也可以通过Response.page构造响应

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
</dependency>
```

## 2.2. 多数据源

> mybatis-plus中提供了一个处理多数据源问题的依赖，可以参考：https://baomidou.com/guides/dynamic-datasource

以下是framework中的实现，不用额外引入依赖，关于配置按如下约定（要求有且仅有一个primary数据源）：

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

默认都是对primary数据源进行操作，如果想对指定的数据源进行操作，可以如下方式指定（没有支持跨数据源的事务）：

```java
@DataSource("db_xx2")
public SysConfig selectConfigById(Long configId){
    return configMapper.selectConfig(config);
}
```

默认使用的数据源是HikariDataSource，也支持阿里的DruidDataSource

```xml
<dependency>
    <groupId>com.alibaba</groupId> 
    <artifactId>druid-spring-boot-starter</artifactId>
</dependency>
```

- 如果本身已经在事务中，如果要切换数据源，对于被调用的操作要指定下事务方式，否则会失败

```text
REQUIRED        无事务新建事务，有则加入这个事务（默认）；
SUPPORTS        支持当前事务，无事务就以非事务方式执行；注意，如有外部存在事务，加入事务，无则省略；
MANDATORY       支持当前事务，当前不存在事务，则抛出异常；
REQUIRES_NEW    存在事务则挂起，重新创建新事物执行，直至事务提交或回滚，原来的事务才会恢复执行；（切换数据源要指定下）
NOT_SUPPORTED   以非事务方式执行，如操作在一个事务中，事务挂起，操作完成后才会恢复事务的执行；
NEVER           以非事务方式执行，存在事务则抛出异常；
```

## 2.3. 数据库方言

> 可能出于一些原因，同一个业务的sql操作要支持不同厂商的数据库

如果纯使用mybatis-plus无sql进行操作，那么可以不用考虑数据库适配的问题；如果要自行编写sql，或者只使用mybatis的话，那么可以借助mybatis提供的databaseIdProvider，参考文档：https://www.mybatis.cn/archives/872.html

```xml
<update id="updateTransponderUsage" databaseId="mysql">
    ...   
</update>

<update id="updateUpBeamUsage" databaseId="postgres">
    ...
</update>
```

framework中约定了以下4种数据库databaseId名称，至于信息来源是从对应驱动的连接中获取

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

## 2.4. 数据库版本 liquibase

> 官方文档：https://docs.liquibase.com/concepts/changelogs/sql-format.html      
> 参考示例：https://github.com/cowave5/sys/blob/master/sys-admin/src/main/resources/sql/changelog.yml

- 需要添加依赖：

```xml
<dependency>
    <groupId>org.liquibase</groupId>
    <artifactId>liquibase-core</artifactId>
</dependency>
```

- 配置约定

对于changelog.yml的文件路径配置，如下约定：

```yaml
spring:
  liquibase:
    enabled: true
    change-log: sql/changelog.yml
```

## 2.5. 分布式事务

### 2.5.1. Dtm

- 声明依赖

```xml
<dependency>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>dtm-client</artifactId>
</dependency>
```

dtm-client使用说明：https://github.com/eozoo/dtm-client/wiki/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E

> 官方文档：https://dtm.pub/guide/start.html

Dtm是Go语言实现的一款分布式事务管理器，在一些与其它异构语言程序对接的事务场景中可以使用，dtm-client是参照文档实现的一个简单Java客户端

### 2.5.2. Seata

- 声明依赖

```xml
<dependency>
    <groupId>org.apache.seata</groupId>
    <artifactId>seata-spring-boot-starter</artifactId>
</dependency>
```

> 官方文档：https://seata.apache.org/zh-cn/docs/user/quickstart/

seata是Java中提供的一款分布式事务解决方案，framework中并没有做什么工作，只是在rest请求接收和发送的过程中，在Header中传递一下事务id

# 3. Redis操作

- 声明依赖：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

- 配置

按照spring默认配置，如果需要连接两套Redis环境，另外约定了一组zoo配置（如果有更多环境，可以参照zoo进行实现）：

```yaml
spring:
  redis:
    host: 10.64.4.74
    port: 6379
    database: 1

zoo:
  redis:
    host: 10.64.4.74
    port: 6379
    database: 2
```

使用时默认注入的是spring配置的环境，如果要操作zoo环境，注入时需要指定beanName，比如：

```java
private final RedisTemplate<Object, Object> redisTemplate;
private final StringRedisTemplate stringRedisTemplate;

private final RedisHelper redisHelper;
private final StringRedisHelper stringRedisHelper;

@Qualifier("zooRedisHelper")
@Autowired
private RedisHelper zooRedisHelper;

@Qualifier("zooStringRedisHelper")
@Autowired
private StringRedisHelper zooStringRedisHelper;

@Qualifier("zooRedisTemplate")
@Autowired
private RedisTemplate<Object, Object> zooRedisTemplate;

@Qualifier("zooStringRedisTemplate")
@Autowired
private StringRedisTemplate zooStringRedisTemplate;
```

- RedisHelper操作

为了方便操作Redis，framework在RedisHelper中收集了一些常用的操作（如果不能满足需求，也可以使用默认的的RedisTemplate），主要是设置了一下序列化，说明如下

```tex
RedisTemplate<Object, Object> 和 RedisHelper，使用jackson，序列化时会将类型信息写入redis；
好处是读取时可以直接反序列化成接收类型，但是也限制了接收类型必须要与写入时类型完全一致；

StringRedisTemplate 和 StringRedisHelper，也是使用jackson，序列化时不会将类型信息写入redis；
读取时默认只返回String，要读取成对象需要自己提供类型信息，不过好处是不再限制读取类型了；
```

## 3.1. 缓存操作 Cache

spring缓存框架默认使用的caffeine，这里只是加了一层Redis作为二级缓存

- 声明依赖

```xml
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

- 配置

```yaml
spring:
  cache:
    l1Enable: true                ## 启用L1 本地缓存
    l2Enable: true                ## 启用L2 Redis缓存
    l2First: false                ## 是否优先使用L2缓存
    l1:
      expireAfterAccess: -1       ## 访问后过期时间，单位秒
      expireAfterWrite: -1        ## 写入后过期时间，单位秒
      refreshAfterWrite: -1       ## 写入后刷新时间，单位秒
      initialCapacity: -1         ## 初始化大小
      maximumSize: -1             ## 最大缓存对象个数，超过此数量时之前放入的缓存将失效
    l2:
      test:                       ## 区分key进行配置              
        enable: true              ## 启用Redis缓存（生效高于l2Enable）
        first: false              ## 是否优先使用Redis缓存（生效高于l2First）
        expireAfterAccess: 60     ## 访问后过期时间，单位秒
        expireAfterWrite: 60      ## 写入后过期时间，单位秒
```

- 示例

```java
@Cacheable(value = "test", key = "'id:' + #id")
public Oplog getCache(int id) {
    Oplog oplog = new Oplog();
    oplog.setId(id);
    return oplog;
}

@CachePut(value = "test", key = "'id:' + #oplog.id")
public Oplog putCache(Oplog oplog) {
    return oplog;
}

@CacheEvict(value = "test", key = "'id:' + #id")
public void evictCache(int id) {

}
```

## 3.2. 字典操作 Dict

基于Redis，约定了一组字典操作接口，以及DictHelper，具体字典实现示例可以参考：sys-admin

- 字典接口 Dict

字典的具体字段交给应用自由定义，但是要能提供以下信息：

```java
public interface Dict {
    String getGroupCode();               // 字典分组
    String getTypeCode();                // 字典类型
    String getDictCode();                // 字典码
    String getDictName();                // 字典名称
    Object getDictValue();               // 字典值
    Integer getDictOrder();              // 字典排序
    void setDictValue(Object dictValue); // 设置字典值
    String getValueType();               // 值类型
    String getValueParser();             // 值转换器
}
```

- 缓存操作 DictHelper

```java    
public void clear(String... prefixes);                                          // 清空字典
public void put(Dict dict, String... prefixes);                                 // 存入字典缓存
public <T extends Dict> List<T> getGroup(String groupCode, String... prefixes); // 获取某个分组字典
public <T extends Dict> List<T> getType(String typeCode, String... prefixes);   // 获取某个类型字典
public <T extends Dict> T getDict(String dictCode, String... prefixes);         // 获取字典
public String getDictName(String dictCode, String... prefixes);                 // 获取字典Label
public <T> T getDictValue(String dictCode, String... prefixes);                 // 获取字典值
public void removeDict(String dictCode, String... prefixes);                    // 删除字典
public void removeType(String typeCode, String... prefixes);                    // 删除类型
public void removeGroup(String groupCode, String... prefixes);                  // 删除分组
```

- 字典值转换 CustomValueParser

可以指定值转换器，使用时从缓存中直接获取到期望的类型

```java
public interface CustomValueParser {

    /**
     * 转换值
     */
    T parse(Object value);

    static Object getValue(Object value, String valueType, String valueParser){
        if(valueType == null || value == null) {
            return value;
        }
        return switch (valueType) {
            case "int32" -> Integer.valueOf(String.valueOf(value));
            case "int64" -> Long.valueOf(String.valueOf(value));
            case "bool" -> Boolean.valueOf(String.valueOf(value));
            case "float" -> Float.valueOf(String.valueOf(value));
            case "double" -> Double.valueOf(String.valueOf(value));
            case "decimal" -> new BigDecimal(String.valueOf(value));
            case "datetime" -> DateUtils.parse(String.valueOf(value));
            case "custom" -> getCustomValue(value, valueParser);
            default -> value;
        };
    }

    static Object getCustomValue(Object value, String valueParser){
        if(valueParser == null) {
            return null;
        }
        try {
            CustomValueParser parser = (CustomValueParser) Class.forName(valueParser).getDeclaredConstructor().newInstance();
            return parser.parse(value);
        } catch (Exception e) {
            throw new HttpHintException(BAD_REQUEST, "{frame.parse.failed}", value);
        }
    }
}
```

## 3.3. 分布式锁 Redisson

- 声明依赖：

```xml
<dependency>
    <groupId>org.redisson</groupId>
    <artifactId>redisson-spring-boot-starter</artifactId>
</dependency>
```

- 操作

在redisson的基础上提供了一个帮助类`RedissonLockHelper`

```java
public boolean tryLock(long awaitTime, TimeUnit timeUnit, String name, String... keys);
public boolean tryLock(long awaitTime, long leaseTime, TimeUnit timeUnit, String name, String... keys);
public void releaseLock(String name, String... keys);
```

- 注解

以及一个方法注解`@RedissonLock`

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface RedissonLock {

    /**
     * 锁名称
     */
    String name();

    /**
     * 锁标识信息
     */
    String[] keys() default {};

    /**
     * 等待时间
     */
    long await() default 3;

    /**
     * 存续时间
     */
    long lease() default -1;

    /**
     * 时间单位
     */
    TimeUnit timeUnit() default TimeUnit.SECONDS;
}
```

# 4. Kafka操作

- 声明依赖：

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

- 配置

按照spring默认配置，类似Redis，如果需要连接两套Kafka环境，也另外约定了一组zoo配置，比如：

```yaml
spring:
  kafka:
    bootstrap-servers: 127.0.0.1:9092,127.0.0.1:9093,127.0.0.1:9094
    ...
    
zoo:
  kafka:
    bootstrap-servers: 127.0.0.1:9192,127.0.0.1:9193,127.0.0.1:9194
    ...
```

- 操作

如果是作为produce发送消息，那么可以使用KafkaTemplate

```java
@Resource(name = "zooKafkaTemplate")
private KafkaTemplate<String, Object> publicKafkaTemplate;
```

如果是作为consumer接收消息，可以使用KafkaListener

```java
@KafkaListener(topics = "testTopic", containerFactory = "zooKafkaListenerContainerFactory")
public void consume(ConsumerRecord<?, ?> record) {
    // ...
}
```

# 5. 文件操作

对于常见的文件操作，比如上传下载删除等

## 5.1. 本地操作 FileHelper

```java
/**
  * 上传本地文件
  * @param multipartFile 上传文件
  * @param dirPath       本地目录
  */
public String upload(MultipartFile multipartFile, String dirPath) throws Exception;

/**
  * 下载本地文件
  * @param filename 文件名称
  * @param filePath 本地路径
  */
public void download(HttpServletResponse resp, String filename, String filePath) throws IOException;
```

## 5.2. minio操作 MinioHelper

- 声明依赖：

```xml
<dependency>
    <groupId>io.minio</groupId>
    <artifactId>minio</artifactId>
</dependency>
```

- 配置

```yaml
spring:
  minio:
    endpoint: http://127.0.0.1:9000
    accessKey: admin
    secretKey: admin123
    bucket: sys-admin
```

- 操作

```java
// 上传Minio文件
public void upload(MultipartFile multipartFile, String bucket, String filePath, boolean isPublic) throws Exception;

// 下载Minio文件
public void download(HttpServletResponse resp, String bucket, String filePath, String fileName) throws Exception;

// 预览Minio文件
public String preview(String bucket, String filePath) throws Exception;

// 删除Minio文件
public void delete(String bucket, String filePath) throws Exception;

// minio获取InputStream
public InputStream minioInputStream(String bucket, String filePath) throws Exception;

// ... ...
```

# 6. Excel操作 easy-excel

对于Excel操作，约定使用easy-excel，需要声明下依赖

```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>easyexcel</artifactId>
</dependency>
```

# 7. Elasticsearch操作

- 待完善

# 8. 线程池/异步任务 @Async

- 注解 @Async

一般对于请求过程中的异步处理，直接通过Spring注解比较方便（springboot默认线程池）

```java
@Async
public void test() {
    remoteTestService.test();
}
```

- 注入 TaskExecutor

如果要注入线程池，springboot中默认有一个线程池实例，可以优先复用

```java
@Slf4j
@RequiredArgsConstructor
@Component
public class DemoExecutor {
  
    private final TaskExecutor taskExecutor;
  
    public void exec(){
        taskExecutor.execute(() -> log.info(DateUtils.format("HH:mm:ss")));
    }
}
```

也可以引入一些三方依赖，比如dynamic-tp，可以通过配置进行创建管理，具体配置参考相关文档，对应提供了一个静态创建工厂DynamicExecutors

```yaml
spring:
  dynamic:
    tp:
      enabled: true                               # 是否启用 dynamictp，默认true
      enabledCollect: true                        # 是否开启监控指标采集，默认true
      executors:                               # 动态线程池配置，都有默认值，采用默认值的可以不配置该项，减少配置量
        - threadPoolName: dtpExecutor1         # 线程池名称，必填
          threadPoolAliasName: 测试线程池        # 线程池别名，可选
          executorType: common                 # 线程池类型 common、eager、ordered、scheduled、priority
          corePoolSize: 6                      # 核心线程数，默认1
          maximumPoolSize: 8                   # 最大线程数，默认cpu核数
          queueCapacity: 2000                  # 队列容量，默认1024
          queueType: VariableLinkedBlockingQueue         # 任务队列，默认VariableLinkedBlockingQueue
          rejectedHandlerType: CallerRunsPolicy          # 拒绝策略，查看RejectedTypeEnum枚举类，默认AbortPolicy
          keepAliveTime: 60                              # 空闲线程等待超时时间，默认60
          threadNamePrefix: test                         # 线程名前缀，默认dtp
          allowCoreThreadTimeOut: false                  # 是否允许核心线程池超时，默认false
          waitForTasksToCompleteOnShutdown: true         # 参考spring线程池设计，优雅关闭线程池，默认true
          awaitTerminationSeconds: 5                     # 关闭线程池时，阻塞等待线程池中任务执行时间，默认3s
          preStartAllCoreThreads: false                  # 是否预热所有核心线程，默认false
          runTimeout: 200                                # 任务执行超时阈值，单位（ms），默认0（不统计）
          queueTimeout: 100                              # 任务在队列等待超时阈值，单位（ms），默认0（不统计）
          taskWrapperNames: ["ttl", "mdc"]               # 任务包装器名称，继承TaskWrapper接口
          notifyEnabled: true                            # 是否开启报警，默认true
```

# 9. 定时任务

## 9.1. spring-scheduled

spring默认提供的定时Api，比较常用，这里不多赘述；

## 9.2. schedule-fom

schedule-fom是自定义的一个轻量任务管理，相对spring-scheduled做了一些应用场景的扩展，具体使用文档见：https://github.com/eozoo/schedule-fom

需要声明一下依赖（关于自动配置在framework中已经设置好了）

```xml
<dependency>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>schedule-fom</artifactId>
</dependency>
```

# 10. 服务调用

## 10.1. restTemplate

framework中默认定义了一个restTemplate实例，使用的apache-httpclient作为连接，对于https连接，默认忽略证书

- 对应默认配置：

```yaml
spring:
  rest:
    connectTimeout: 10000  # 连接超时
    socketTimeout: 120000  # 响应超时
    poolConnections: 100   # 连接池最大连接数
    poolTimeout: 30000     # 连接池获取连接超时
    retryMax: 3            # 重试最大次数
    retryInterval: 1000    # 重试间隔
```

## 10.2. http-client

http-client是自定义的一个服务调用声明，能够满足大多数调用场景（如果无法满足需求也可以自己引入其它客户端），具体使用见文档：https://github.com/eocoo/http-client

- 需要声明依赖（framework中默认已添加依赖）

```xml
<dependency>
    <groupId>com.cowave.zoo</groupId>
    <artifactId>http-client</artifactId>
</dependency>
```

- 在framework中默认定义了RequestInterceptor，会尝试传递一些请求Header，包括：

```text
X-Request-ID    请求id
Accept-Language 国际化语言
Authorization   鉴权Token（如果存在的话）
TX_XID          seata事务的id（如果存在的话）
```

# 11. 服务注册

## 11.1 Eureka注册

- 声明依赖：

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

- 配置

```yaml
eureka:
  instance:
    prefer-ip-address: true
    instance-id: ${spring.cloud.client.ip-address}:${server.port}
    lease-renewal-interval-in-seconds: 30
    lease-expiration-duration-in-seconds: 90
    metadata-map:
      management.context-path: ${server.servlet.context-path}/actuator
  client:
    service-url:
      defaultZone: http://127.0.0.1:19001/eureka   ## Eureka服务的地址
    register-with-eureka: false   ## 是否注册到Eureka
    fetch-registry: false         ## 是否从Eureka拉取注册的服务信息
```

- 配置管理中心

Eureka本身并不提供配置管理功能，因此需要额外部署Apollo环境，对应需要声明相关依赖：

```xml
<dependency>
    <groupId>com.ctrip.framework.apollo</groupId>
    <artifactId>apollo-client</artifactId>
</dependency>
```

以及进行对应的配置：

```yaml
app:
  id: sys-admin     ## 应用Id

apollo:
  meta: http://127.0.0.1:19001
  cluster: default                    ## 应用集群，默认default
  cache-dir: ./apollo                 ## 本地缓存目录
  bootstrap:
    enabled: true
    namespaces: application,common    ## 命名空间，application是应用默认的私有命名空间
    eagerLoad:
      enabled: true                   ## 使Apollo的加载顺序放到日志系统加载之前
```

## 11.2 Nacos注册

需要声明依赖：

```xml
<dependency>
    <groupId>com.alibaba.cloud</groupId>
    <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

- 配置

```yaml
spring:
  cloud:
    nacos:
      discovery:
        server-addr: 10.64.4.96:8848
        metadata:
          management:
            context-path: ${server.servlet.context-path}/actuator
```

- 配置管理中心

nacos可以进行配置管理，但是依赖也需要自己声明（以下是nacos-discovery中可选的三个依赖）

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-loadbalancer</artifactId>
</dependency>
```

# 12. 服务健康 spring-boot-admin

在Eureka或Nacos的服务中，我们集成了spring-boot-admin-server，所以访问服务的http://{ip}:{port}/health可以看到所有注册的服务健康情况，对于常见的数据库/Redis/Kafka健康检查，我们进行一些重写，方便获取信息或定位问题。另外，对于info面板信息，也追加了一些信息，此外，通过服务脚本命令也可以获取：./run.sh version

一般默认会放开Actuator端点，并忽略Token校验（如果对于安全有比较高的要求，可以根据实际情况调整）

```yaml
management:
  info:
    env:
      enabled: true
  endpoints:
    web:
      exposure:
        include: '*'
  endpoint:
    health:
      show-details: ALWAYS
```

# 13. socket-io

java服务端的socketio依赖版本比较旧，这限制了前端所选择的socket-io版本

需要声明依赖：

```xml
<dependency>
    <groupId>com.corundumstudio.socketio</groupId>
    <artifactId>netty-socketio</artifactId>
</dependency>
```

- 配置

```yaml
spring:
  socket-io:
    host: 
    port: 19011
    maxFramePayloadLength: 1048576
    maxHttpContentLength: 1048576
    bossCount: 1
    workCount: 100
    allowCustomRequests: true
    upgradeTimeout: 1000000
    pingTimeout: 6000000
    pingInterval: 25000
```

- socket连接参数

如果应用启用了鉴权，那么要求客户端建立socket连接时，必须传参`Authorization`，否则拒绝；另外还要传递参数`userId`，服务会使用这个值来标记已经建立的连接；

- 服务发送消息

可以注入SocketServer，其提供了以下方法：

```java
public <T> void sendSingle(String event, T data, Long userId);         // 私聊
public <T> void sendGroup(String event, T data, List<Long> userIds);   // 群发
public <T> void sendAll(String event, T data);                         // 广播
```

- 接收客户端消息

实现下面接口，可以接收指定事件的消息

```java
public interface ClientMsgHandler {

    String getEvent();

    void onMsg(Long userId, String data);
}
```

- 连接事件

如果在客户端连接后，需要立即发送相关消息，可以实现接口

```java
public interface ConnectedHandler {

    void onConnected(Long userId, SocketServer socketServer);
}
```

# 14. 地理区域关系

区域覆盖在我们的产品中是一个比较常见的场景，比如判断波束是否覆盖了某一指定区域

需要声明相关依赖：

```xml
<dependency>
    <groupId>org.locationtech.jts</groupId>
    <artifactId>jts-core</artifactId>
</dependency>
<dependency>
    <groupId>org.osgeo</groupId>
    <artifactId>proj4j</artifactId>
</dependency>
<dependency>
    <groupId>com.vividsolutions</groupId>
    <artifactId>jts</artifactId>
</dependency>
```

在`GeometryHelper`中提供了一些常见区域判断的静态方法

```java
public static Geometry unionArea(List<GeoArea> list);                          // 联合区域
public static Geometry createGeometry(GeoArea geoArea);                        // 创建区域
public static Point createPoint(GeoPoint point);                               // 创建位置
public static Geometry createPolygon(List<GeoPoint> points, boolean original); // 创建多边形区域
public static Geometry createCircle(GeoPoint center);                          // 创建圆形区域
public static boolean containsPoint(GeoArea area, GeoPoint point);             // 区域是否包含位置
public static boolean containsArea(GeoArea src, GeoArea target);               // 区域是否包含区域
```

# 15. zoo-tools

不要随意定义Util工具类，请优先使用zoo-tools中收集的定义或收集的通用工具类，比如Hutool或apacha commons；

如果希望在zoo-tools中新增Util类，请注意限制一下依赖的scope，避免让别人引入不需要的依赖；
