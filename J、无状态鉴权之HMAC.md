### HMAC鉴权
HMAC运算利用哈希算法，以一个密钥和一个消息为输入，生成一个消息摘要作为输出,使用HMAC作为rest api的安全验证协议最显著的两个特点就是防止密码在网络上传递和防止请求信息被篡改。

HMAC请求流程：

![HMAC认证请求流程](http://upload-images.jianshu.io/upload_images/2897315-166cef68a598ada5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

服务端接收到请求，也按照和请求发送时一样的摘要生成方式和密码生成服务端摘要，如果请求的摘要和服务端摘要不同则说明是非法请求。

从流程中可以发现一个安全隐患就是重放攻击，所谓重放攻击是指攻击者发送一个目的主机已接收过的包，来达到欺骗系统的目的，主要用于身份认证过程，破坏认证的正确。处理方式：

一是基于时间戳，由于在生成摘要时混入了时间戳(毫秒精度)即使请求的内容一样，每次生成的摘要也不一样，可以设定了一个摘要有效期(默认是60秒)，根据时间戳计算如果请求中携带的摘要是60秒之前生成的将视为无效摘要，这样将重放攻击的时间限定在60秒之内。

二是基于缓存，每次认证完成后将摘要放入缓存，再有请求到来先到缓存中查看是否存在相同的摘要，如果存在则不予认证通过，这种处理的方式显然比第一种要安全多了，但是对缓存的负载会加大。如果不是对安全性有较高的要求还是推荐使用第一种。

HMAC鉴权相关配置属性：
```
#是否启用HMAC鉴权，不配置默认不启用
jsets.shiro.hmac-enabled=true
#HMAC签名算法,不配置默认HmacMD5,hmac-enabled=true时此项有用
#jsets.shiro.hmac-alg=HmacMD5
#HMAC签名全局秘钥,hmac-enabled=true时此项有用
jsets.shiro.hmac-secret-key=ofaffadfev1234567--090swctewst
#HMAC签名有效期,不配置默认1分钟,hmac-enabled=true时此项有用
#jsets.shiro.hmac-period=60000
```
URL过滤规则(过滤器)配置：
```
#匹配此路径的URL,需要通过hmac认证并具有admin角色
jsets.shiro.filte-rules[3]=/restApi/delete*-->hmacRoles[admin]
#匹配此路径的URL,需要通过hmac认证
jsets.shiro.filte-rules[4]=/restApi/**-->hmac
```

推荐使用HMAC进行鉴权场景：

![HMAC鉴权推荐使用场景](http://upload-images.jianshu.io/upload_images/2897315-0644cadce4fc3587.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
