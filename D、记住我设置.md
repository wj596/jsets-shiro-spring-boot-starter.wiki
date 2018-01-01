### 记住我相关配置属性：
```
#是否启用验证码验证,不配置默认不启用
jsets.shiro.jcaptcha-enable=true
#记住我有效期(单位为毫秒),不配置默认7天(604800000毫秒)
jsets.shiro.rememberme-max-age=604800000
#记住我 cookie加密秘钥(长度需要为8的倍数),不配置默认一组乱序数字
jsets.shiro.rememberme-secret-key=123456789abcdefh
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
        记住我：<input name="rememberMe" type="checkbox" />
    </div>
    <div class="form-item">
        <button type="submit">登录</button>
    </div>
</form>
<!-- 认证信息 -->
<font color="red">${Request["shiro_auth_message"]!}</font>
```

选中"记住我"复选框， 关闭浏览器，下次系统将会自动登陆。

![记住我效果](http://upload-images.jianshu.io/upload_images/2897315-c5bafc62b9e75972.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
