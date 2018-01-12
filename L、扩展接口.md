组件的扩展是通过JsetsShiroConfigurationAdapter实现的，这是一个适配类。

实现JsetsShiroConfigurationAdapter：
```
@Configuration
public class ApplicationSecurityConfig extends JsetsShiroConfigurationAdapter{
    @Override
    protected void configure(SecurityManagerConfig securityManager) {
        // 设置账号信息提供者
        securityManager.setAccountProvider(ShiroAccountProvider的实现);
        // 设置密码错误次数超限处理器
        securityManager.setPasswdRetryLimitHandler(PasswdRetryLimitHandler的实现);
        // 设置无状态鉴权(HMAC)账号信息提供者
        securityManager.setStatelessAccountProvider(StatelessAccountProvider的实现);
        // 设置RememberMe  Cookie的模板
        // 如需要定制RememberMe Cookie的name、domain、httpOnly可设置此项
        securityManager.setRememberMeCookie(SimpleCookie);
        // 设置SessionDAO
        // 如果组件提供的session缓存方式(内存、ehcache、redis)无法满足需求，可设置此项定制session持久化
        securityManager.setSessionDAO(SessionDAO);
	// 如果组件提供的缓存方式(内存、ehcache、redis)无法满足需求，可设置此项定制缓存实现
        securityManager.setCacheManager(CacheManager);
        // 添加鉴权控制域
        // 组件中提供三个控制域
        // AccountPasswdRealm:有状态用户名,密码鉴权控制域
        // HmacRealm:无状态hmac签名鉴权控制域
        // JwtRealm:无状态jwt令牌鉴权控制域
        // 如果无法满足需求，可设置此项添加鉴权控制域
        securityManager.addRealm(Realm);
    }
    @Override
    protected void configure(FilterChainConfig filterChain) {
        // 设置过滤规则提供者，实现动态URL鉴权过滤
        filterChain.setShiroFilteRulesProvider(ShiroAccountProvider的实现);
        // 添加鉴权过滤
        // 组件中提供的过滤器：
        // authc:基于表单的登陆过滤器
        // roles:基于角色的验证过滤器
        // perms:基于权限的验证过滤器
        // user:断言seesion中存在用户的过滤器
        // keepOne:账号唯一用户登陆过滤器
        // forceLogout:强制用户下线过滤器
        // hmac:hmac数字签名认证过滤器
        // hmacRoles:hmac数字签名角色验证过滤器
        // hmacPerms:hmac数字签名权限验证过滤器
        // jwt:jwt令牌认证过滤器
        // jwtRoles:jwt令牌角色验证过滤器
        // jwtPerms:jwt令牌权限验证过滤器
        // 如果无法满足需求，可设置此项覆盖或者添加过滤器
        filterChain.addFilter(filterName, Filter);
    }
}
```
