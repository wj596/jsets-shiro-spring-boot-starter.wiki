大部分系统的安全模型都是RBAC(Role-Based Access Control 基于角色的权限访问控制)，使用用户--角色--资源(URL)的对应关系来表示并存储。能够访问某个资源可以看成是一种权限，资源(URL)就是这个权限的表示，角色就是权限的集合。当我们访问每一个资源(URL)时候就要检查当前用户是否拥有对应的角色。假如有资源文章删除/article/delete、文章编辑/article/update、文章发布/article/publish，编辑角色(role_editor)拥有编辑的权限，主编角色(role_chief)拥有删除和发布的权限，这样的URL过滤规则在shiro中表示为：
```
article/update=roles[role_editor]
article/delete=roles[role_chief]
article/publish=roles[role_chief]
```
如果系统中存在几十个上百个资源(URL)，都需要这样细粒度的权限控制，静态配置显然是困难的。好在shiro中提供了基于AOP的方式可以进行这样的分散控制，类似于这样：
```
@RequiresRoles("role_editor")
public void update(Article article){
}
```
如果角色-资源的对应关系发生变更，或者添加了角色，那就只能修改配置或者代码了，还得要重新启动系统才能使得这些变更生效。而通过URL进行集中的权限控制，能够根据角色-资源的对应关系动态生成URL过滤规则，支持动态刷新这样规则更为实用。

实现ShiroFilteRulesProvider：
```
@Service
public class ShiroFilteRulesProviderImpl implements ShiroFilteRulesProvider{
	@Autowired
	private JdbcEnhance jdbcEnhance;
	/**
	 * 加载基于角色/资源的过滤规则
	 * RolePermRule包含三个属性(url:资源URL、needRoles:访问需要的角色列表、needPerms:访问需要的权限列表)
	 */
	@Override
	public List<RolePermRule> loadRolePermRules(){
            List<RolePermRule> rolePermRules = this.jdbcEnhance
	            .selector()
                    .SELECT("URL,GROUP_CONCAT(T.ROLE_ID ORDER BY R.URL) NEED_ROLES")
                    .FROM("T_ROLE_RESOURCE T")
	            .JOIN("T_RESOURCE R ON T.RESOURCE_ID = R.ID")
		    .GROUP_BY("R.URL")
		    .entityClass(RolePermRule.class)
		    .list();
		return rolePermRules;
	}
	/**
	 * HMAC数字签名鉴权过滤规则配置
         * 为了展示数据原貌使用了硬编码配置
	 */
	@Override
	public List<RolePermRule> loadHmacRules() {
		// 删除操作需要通过HMAC数字摘要认证并且具有"role_admin"角色
		RolePermRule hmacRule1 = new RolePermRule("/hmac_api/delete","role_admin");
		// 其余操作需要通过HMAC数字摘要认证
		RolePermRule hmacRule2 = new RolePermRule("/hmac_api/**");
		List<RolePermRule> hmacRules = Lists.newLinkedList();
		hmacRules.add(hmacRule1);
		hmacRules.add(hmacRule2);
		return hmacRules;
	}
	/**
	 * JWT令牌鉴权过滤规则配置
         * 为了展示数据原貌使用了硬编码配置
	 */
	@Override
	public List<RolePermRule> loadJwtRules() {
		/// 删除操作需要通过JWT令牌认证并且具有"role_admin"角色
		RolePermRule jwtRule1 = new RolePermRule("/jwt_api/delete","role_admin");
		// 其余操作需要通过JWT令牌认证
		RolePermRule jwtRule2 = new RolePermRule("/jwt_api/**");
		List<RolePermRule> jwtRules = Lists.newLinkedList();
		jwtRules.add(jwtRule1);
		jwtRules.add(jwtRule2);
		return jwtRules;
	}
	/**
	 * JWT令牌鉴权过滤规则配置
         * 为了展示数据原貌使用了硬编码配置
	 */
	@Override
	public List<CustomRule> loadCustomRules() {
		return null;
	}
}
```
loadRolePermRules加载基于角色或者资源的过滤规则，sql语句查询的数据如下：

![rolePermRoles](http://upload-images.jianshu.io/upload_images/2897315-c77b738f2d5904e2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

根据这些数据生成响应的过滤规则。

loadHmacRules、loadJwtRules加载需要HMAC、JWT鉴权的过滤规则，根据上面代码会生成如下shiro过滤规则：
```
/hmac_api/delete=hmacRoles[role_admin]
/hmac_api/**=hmac
/jwt_api/delete=hmacRoles[role_admin]
/jwt_api/**=jwt
```

修改配置适配器DemoShiroConfiguration：
```
@Configuration
public class DemoShiroConfiguration extends JsetsShiroConfigurationAdapter{
    // 账号信息提供者实现
    @Autowired
    private ShiroAccountProviderImpl shiroAccountProvider;
    // 无状态鉴权账号信息提供者实现
    @Autowired
    private StatelessAccountProviderImpl statelessAccountProvider;
    // 密码错误次数超限处理器实现
    @Autowired
    private PasswdRetryLimitHandlerImpl passwdRetryLimitHandler;
    // 动态过滤规则提供者实现
    @Autowired
    private ShiroFilteRulesProviderImpl shiroFilteRulesProvider;
    @Override
    protected void configure(SecurityManagerConfig securityManager) {
        // 设置账号信息提供者实现
        securityManager.setAccountProvider(this.shiroAccountProvider);
        // 设置密码错误次数超限处理器实现
        securityManager.setPasswdRetryLimitHandler(this.passwdRetryLimitHandler);
	// 无状态鉴权账号信息提供者实现，如果不设置此项无状态鉴权默认使用this.shiroAccountProvider
	securityManager.setStatelessAccountProvider(statelessAccountProvider);
    }
    @Override
    protected void configure(FilterChainConfig filterChain) {
        // 设置过滤规则提供者，实现动态URL鉴权过滤
        filterChain.setShiroFilteRulesProvider(this.shiroFilteRulesProvider);
    }
}
```
这样在系统启动的时候会通过shiroFilteRulesProvider将所有的过滤规则从数据库加载到shiro中，如果您在角色管理中为将角色对应的资源做了修改需要进行过滤规则刷新：

```
@Service
public class RoleResourceService {
    @Autowired
    private JdbcEnhance jdbcEnhance;
    // jsets-shiro组件提供的， 安全功能聚合服务
    @Autowired
    private ShiroSecurityService shiroSecurityService;

    @Transactional
    public void save(String roleId, String resourceIds){
        this.deleteResourceByRole(roleId);
        for(String resourceId:CommonUtil.split(resourceIds)){
            RoleResourceEntity roleResource = new RoleResourceEntity();
            roleResource.setRoleId(roleId);
	    roleResource.setResourceId(resourceId);
	    this.save(roleResource);
        }
    }
    public void save(RoleResourceEntity roleResource){
        jdbcEnhance.insert(roleResource);
        // 角色对应的资源改变，要刷新动态过滤规则
        shiroSecurityService.reloadFilterRules();
    }
    public void deleteResourceByRole(String roleId){
        jdbcEnhance.delete(SqlBuilder.BUILD()
	                .DELETE_FROM("T_ROLE_RESOURCE")
	                .WHERE("ROLE_ID = ?")
	, roleId);
        // 角色对应的资源改变，要刷新动态过滤规则
        shiroSecurityService.reloadFilterRules();
    }
}
```







