### 账号唯一用户登陆相关配置属性：
```
#是否启用验证码验证,不配置默认不启用
jsets.shiro.jcaptcha-enable=true
#记住我有效期(单位为毫秒),不配置默认7天(604800000毫秒)
jsets.shiro.rememberme-max-age=604800000
#记住我 cookie加密秘钥(长度需要为8的倍数),不配置默认一组乱序数字
jsets.shiro.rememberme-secret-key=123456789abcdefh
#是否启用账号唯一用户登陆(一个账号只允许一个用户登陆，后面登陆的用户踢出前面登陆的用户)
#不配置默认不启用
jsets.shiro.keep-one-enabled=true
#用户被踢出后跳转的页面,keep-one-enabled=true时此项有用,不配置默认login-url
jsets.shiro.kickout-url=/kickout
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

用户被踢出后的效果：

![当前用户被踢出](http://upload-images.jianshu.io/upload_images/2897315-d69f602130230457.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)