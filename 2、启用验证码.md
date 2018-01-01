### 启用验证码验证配置：

```
###jsets-shiro配置
#是否启用验证码验证,不配置默认不启用
jsets.shiro.jcaptcha-enable=true
#登陆页面
jsets.shiro.login-url=/login
#登陆成功页面
jsets.shiro.login-success-url=/index
#无权限页面
jsets.shiro.unauthorized-url=/unauthorized
#基本静态过滤规则
jsets.shiro.filte-rules[0]=/assets/**-->anon
jsets.shiro.filte-rules[1]=/login/**-->authc
jsets.shiro.filte-rules[2]=/logout/**-->logout
jsets.shiro.filte-rules[3]=/**-->user
```

### 修改登陆页面：
```
<form class="login-form" action="${ctx}/login" method="post">
    <div class="form-item">
    用户名：<input type="text" name="username" />
    </div>
    <div class="form-item">
        密码：<input type="password" name="password" />
    </div>
    <div class="form-item">
        验证码：<input type="text" name="jcaptcha" />
        <img alt="点击切换" src="${ctx}/jcaptcha.jpg"			
        onclick="this.src='${ctx}/jcaptcha.jpg?d='+new Date()" />
    </div>
    <div class="form-item">
        <button type="submit">登录</button>
    </div>
</form>
<!-- 认证信息 -->
<font color="red">${Request["shiro_auth_message"]!}</font>
```


验证码效果：

![验证码效果](http://upload-images.jianshu.io/upload_images/2897315-4a25b0eb2adeede9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

验证码错误效果：

![验证码错误提示](http://upload-images.jianshu.io/upload_images/2897315-7dde3d761c294ce6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)