### 密码错误重试次数相关配置属性：
```
#密码错误最大重试次数,不配置默认无限次
jsets.shiro.passwd-max-retries=5
```
### 实现PasswdRetryLimitHandler：
```
public class PasswdRetryLimitHandlerImpl implements PasswdRetryLimitHandler{

	private static final Logger LOGGER = 
                LoggerFactory.getLogger(PasswdRetryLimitHandlerImpl.class);

	@Autowired
	private UserService userService;
	
	@Override
	public void handle(String account) {
		//锁定账号
		userService.lockUser(account);
		LOGGER.warn("账号："+account+"密码错误超过5次，已锁定");
	}
}
```
PasswdRetryLimitHandler是一个回调接口，如果密码输入错误次数到达passwd-max-retries设置的阈值，将会调用这个接口的实现类，如果应用系统没有实现或者注入这个接口，则passwd-max-retries的设置无效。

### 修改配置适配器ApplicationSecurityConfig：
```
@Configuration
public class ApplicationSecurityConfig extends JsetsShiroConfigurationAdapter{
    // 账号信息提供者实现
    @Autowired
    private AccountProviderImpl accountProviderImpl;
    // 密码错误次数超限处理器实现
    @Autowired
    private PasswdRetryLimitHandlerImpl passwdRetryLimitHandlerImpl;
    @Override
    protected void configure(SecurityManagerConfig securityManager) {
        // 设置账号信息提供者实现
        securityManager.setAccountProvider(this.accountProviderImpl);
        // 设置密码错误次数超限处理器实现
        securityManager.setPasswdRetryLimitHandler(this.passwdRetryLimitHandlerImpl);
    }
    @Override
    protected void configure(FilterChainConfig filterChain) {}
}
```
当用户密码输入错误时会出现如下效果：

![错误提示效果](http://upload-images.jianshu.io/upload_images/2897315-c10400eef60f458a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

密码输入错误次数超过5次用户账号将被锁定：

![超限锁定效果](http://upload-images.jianshu.io/upload_images/2897315-c1499a8ab62a08fa.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)