### 实现Account接口：
```
@Entity
@Table(name="t_user")
public class UserEntity implements Account{

	private static final long serialVersionUID = 1L;

	// 状态-删除
	public final static Short USER_STATUS_OK = 1;
	// 状态-锁定
	public final static Short USER_STATUS_LOCKED = 2;
	// 状态-删除
	private final static Short USER_STATUS_DELETED = 9;
	
	@Id
	@GeneratedValue(generator=IdGenerators.UUID)
	private String id;// 主键 uuid
	private String account; // 账号
	private String password; // 密码
        private String userName; // 用户姓名
        private Short status;//状态    1:正常、2：锁定、9：删除

        @Override
	public String getAccount() {
		return account;
	}
        @Override
	public String getPassword() {
		return password;
	} 

        //省略其余 getters and setters ... ...
}
```
org.jsets.shiro.model.Account是组件的账号接口，只有两个方法getAccount获取用户账号，getPassword获取用户密码。

### 实现ShiroAccountProvider接口：
```
@Service
public class ShiroAccountProviderImpl implements ShiroAccountProvider {

	@Autowired
	private UserService userService;
	@Autowired
	private UserRoleService userRoleService;
        /** 
         * 加载用户信息
         */
	@Override
	public Account loadAccount(String account) throws AuthenticationException {
		UserEntity user = userService.getByAccount(account);
		// 用户不存在
		if(null == user){
			throw new AuthenticationException("账号或密码错误");
		}
		// 对账号做检查
		// 当账号异常，如账号被锁定、被禁用等等需要限制登陆，直接抛出AuthenticationException即可
		if(UserEntity.USER_STATUS_LOCKED == user.getStatus()){
			throw new AuthenticationException("账号已被锁定，请联系系统管理员");
		}
		return user;
	}
	
	/** 
	 * 加载用户持有的角色列表
	 */
	@Override
	public Set<String> loadRoles(String account) {
		return Sets.newHashSet(userRoleService.listUserRoles(account));
	}
	
	/**
	 * 加载用户的权限列表
	 * 系统安全策略是基于角色的权限访问控制(RBAC),故权限列表为空
	 */ 
	@Override
	public Set<String> loadPermissions(String account) {
		return null;
	}
}
```
org.jsets.shiro.service.ShiroAccountProvider为账号信息提供者接口，将应用系统的鉴权数据提供给安全组件使用。

### 继承JsetsShiroConfigurationAdapter：

```
@Configuration
public class DemoShiroConfiguration extends JsetsShiroConfigurationAdapter{

	// 账号信息提供者实现
	@Autowired
	private ShiroAccountProviderImpl shiroAccountProvider;
	@Override
	protected void configure(SecurityManagerConfig securityManager) {
		// 设置账号信息提供者实现
		securityManager.setAccountProvider(this.shiroAccountProvider);
	}
	@Override
	protected void configure(FilterChainConfig filterChain) {
	}
}
```
org.jsets.shiro.config.JsetsShiroConfigurationAdapter为ShiroConfiguration的适配器，提供给应用系统进行各种设置的适配和扩展。
配置密码相关属性：
```
#密码加密算法,不配置默认MD5
jsets.shiro.passwd-alg=MD5
#密码加密HASH盐 ,不配置默认一组乱序数字
jsets.shiro.passwd-salt=ofaffadfev1234567--090swctewst
#密码加密HASH次数,不配置默认2次
jsets.shiro.passwd-iterations=2
```
### 账号密码加密存储：

```
@Service
public class UserService {
	@Autowired
	private JdbcEnhance jdbcEnhance;
        // jsets-shiro组件提供的安全功能聚合服务
	@Autowired
	private ShiroSecurityService shiroSecurityService;
	
	@Transactional
	public void save(UserEntity user){
		if(Strings.isNullOrEmpty(user.getId())){
			// 密码明文加密存储
			user.setPassword(shiroSecurityService.password(user.getPassword()));
			jdbcEnhance.insert(user);
		} else {
			jdbcEnhance.update(user);
		}
	}
    // 省略其余方法	
}
```

使用shiroSecurityService.password()方法将明文密码加密后存储，保证存储用户密码时使用的加密口径(HASH算法、HASH盐值、HASH次数)与认证时使用的加密口径一致。

