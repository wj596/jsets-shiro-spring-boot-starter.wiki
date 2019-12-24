创建springboot应用

### pom.xml中添加：
```
<dependency>
    <groupId>org.jsets</groupId>
    <artifactId>jsets-shiro-spring-boot-starter</artifactId>
    <version>1.1.0</version>
</dependency>
```
由于还没有maven坐标您可以将载源下载到本地或者直接下载jar包然后上传至本地仓库。

#### [jsets-shiro-spring-boot-starter-1.0.0.jar](https://github.com/wj596/packages/blob/master/jsets-shiro-spring-boot-starter-1.1.0.jar?_blank)


### application.properties中添加：
```
###jsets-shiro配置
#登陆页面
jsets.shiro.login-url=/login
#登陆成功页面
jsets.shiro.login-success-url=/index
#忽略拦截的URL,静态资源
jsets.shiro.filte-rules[0]=/assets/**-->anon
#登陆
jsets.shiro.filte-rules[1]=/login/**-->authc
#退出
jsets.shiro.filte-rules[2]=/logout/**-->logout
#所有路径，断言session中存在用户
jsets.shiro.filte-rules[3]=/**-->user
```
### 创建Controller：
```
@Controller
public class IndexAction {
    @RequestMapping("/")
    public String def() {
    	 return "index";
    }
    @RequestMapping("/index")
    public String index() {
    	 return "index";
    }
    @RequestMapping("/login")
    public String login() {
        return "login";
    }
}
```
### 创建登陆页面：
```
<form class="login-form" action="${ctx}/login" method="post">
    <div class="form-item">
	用户名：<input type="text" name="username" />
    </div>
    <div class="form-item">
        密码：<input type="password" name="password" />
    </div>
    <div class="form-item">
        <button type="submit">登录</button>
    </div>
</form>
<!-- 认证信息 -->
<font color="red">${Request["shiro_auth_message"]!}</font>
```
### 创建主页index.html：
```
<div class="body">
欢迎您：${Session.shiro_current_user.account!}
<br>
退出：<a href="${ctx}/logout">退了</a>
</div>
```
### Application启动类中添加@EnableJsetsShiro注解：

```
@SpringBootApplication
@EnableJsetsShiro
public class Application{
	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}
}
```


启动springboot应用，控制台会打印出组件预置的体验账号和密码：

![控制台体验账号](http://upload-images.jianshu.io/upload_images/2897315-801dddfc763851ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

使用这个账号和密码就可以登陆系统了。

