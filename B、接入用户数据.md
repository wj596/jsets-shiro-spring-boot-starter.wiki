支持从数据库、文件、LDAP、远程服务等渠道获取用户（认证）数据

### 实现Account接口：
```
@TableName("t_user")
public class UserEntity implements Account{
	private static final long serialVersionUID = 1L;
	// 状态-删除
	public final static Short USER_STATUS_OK = 1;
	// 状态-锁定
	public final static Short USER_STATUS_LOCKED = 2;
	// 状态-删除
	private final static Short USER_STATUS_DELETED = 9;

	private String id;// 主键
	private String account; // 账号
	private String password; // 密码
        private String userName; // 用户姓名
        private Integer status;//状态    1:正常、2：锁定、9：删除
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

### 实现ShiroAccountProvider接口：
```
@Service
public class AccountProviderImpl implements ShiroAccountProvider {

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

### 
```
@Configuration
public class ApplicationSecurityConfig extends JsetsShiroConfigurationAdapter{

	// 账号信息提供者实现
	@Autowired
	private AccountProviderImpl accountProviderImpl;
	@Override
	protected void configure(SecurityManagerConfig securityManager) {
		// 设置账号信息提供者实现
		securityManager.setAccountProvider(this.accountProviderImpl);
	}
	@Override
	protected void configure(FilterChainConfig filterChain) {
	}
}
```

您可以自行设置密码的加密方式，相关配置如下：
```
#密码加密算法,不配置默认MD5
jsets.shiro.passwd-alg=MD5
#密码加密HASH盐 ,不配置默认一组乱序数字
jsets.shiro.passwd-salt=ofaffadfev1234567--090swctewst
#密码加密HASH次数,不配置默认2次
jsets.shiro.passwd-iterations=2
```

为了保证认证成功，请保证密码加密存储时的加密口径(算法、HASH盐、HASH次数)和认证时的加密口径一直：
```
@Service
public class UserService {
	@Autowired
	private JdbcEnhance jdbcEnhance;
	
	@Transactional
	public void save(UserEntity user){
		if(Strings.isNullOrEmpty(user.getId())){
			// 密码明文加密存储，使用ShiroUtils工具会使用您在配置文件中设置的加密算法、HASH盐、HASH次数
			user.setPassword(ShiroUtils.password(user.getPassword()));
			jdbcEnhance.insert(user);
		} else {
			jdbcEnhance.update(user);
		}
	}
    // 省略其余方法	
}
```

