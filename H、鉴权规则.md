权限泛指能否操作资源，角色是权限的集合。

安全模型RBAC(Role-Based Access Control 基于角色的权限访问控制)，使用用户--角色--资源(URL)的对应关系来表示权限，这个对应关系通常都是持久化保存的。

提供给jsets-shiro-spring-boot-starter的权限数据，为如下格式：

![权限数据](https://github.com/wj596/shares/blob/master/jsets-shiro-spring-boot-starter/jqgz1.png)




权限验证需要两种数据权限数据和验证规则数据，使用ShiroAccountProvider接口为鉴权操作提供权限(角色)数据，这个接口在"接入用户数据"一章有说明。

如果没有规则就不存在判断，权限验证也就无从谈起，在shiro中规则表示成这样：
```
article/update=roles[role_editor]
article/delete=roles[role_chief]
article/publish=roles[role_chief]
```
这组规则表示，编辑角色(role_editor)拥有编辑的权限、主编角色(role_chief)拥有删除和发布的权限，"article/update"就是操作的资源，"roles[role_editor]"是判断标准即断言用户的角色列表中包含"role_editor"角色，操作加上判断标准就是规则。

在shiro中您也可以这样表示权限验证规则
```
@RequiresRoles("role_editor")
public void update(Article article){
}
```
这两种方式是有局限的，比如角色-资源的对应关系发生变更，比如新增了一种角色，那就只能修改配置或者代码然后重启动系统才能使得这些变更生效。实际开发中则更希望通数据库查询出角色-资源的对应数据，动态生成URL规则，当角色-资源的对应关系发生变更时能刷新并立即应用这些规则。

jsets-shiro-spring-boot-starter使用ShiroFilteRulesProvider接口为鉴权操作提供权限验证规则数据，支持实时刷新规则。

实现ShiroFilteRulesProvider：
```
@Service
public class FilteRulesProviderImpl implements ShiroFilteRulesProvider{
	@Autowired
	private JdbcEnhance jdbcEnhance;
	/**
	 * 加载基于角色/资源的权限验证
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
	 * HMAC数字签名权限验证规则配置
         * 为了展示数据原貌使用了硬编码配置
         * 真实场景中可以通过界面配置，比如做一个"接口管理"功能
	 */
	@Override
	public List<RolePermRule> loadHmacRules() {
		// 删除操作需要通过HMAC数字摘要认证并且具有"role_admin"角色
                RolePermRule hmacRule1 = new RolePermRule();
		hmacRule1.setUrl("/hmac_api/delete");
		hmacRule1.setNeedRoles("role_admin");
		/// 其余操作需要通过HMAC数字摘要认证
		RolePermRule hmacRule2 = new RolePermRule();
		hmacRule2.setUrl("/hmac_api/**");
		List<RolePermRule> hmacRules = Lists.newLinkedList();
		hmacRules.add(hmacRule1);
		hmacRules.add(hmacRule2);
		return hmacRules;
	}
	/**
	 * JWT令牌权限验证规则配置
         * 为了展示数据原貌使用了硬编码配置
         * 真实场景中可以通过界面配置，比如做一个"接口管理"功能
	 */
	@Override
	public List<RolePermRule> loadJwtRules() {
		/// 删除操作需要通过JWT令牌认证并且具有"role_admin"角色
		RolePermRule jwtRule1 = new RolePermRule();
		jwtRule1.setUrl("/jwt_api/delete");
		jwtRule1.setNeedRoles("role_admin");
		/// 其余操作需要通过JWT令牌认证
		RolePermRule jwtRule2 = new RolePermRule();
		jwtRule2.setUrl("/jwt_api/**");
		List<RolePermRule> jwtRules = Lists.newLinkedList();
		jwtRules.add(jwtRule1);
		jwtRules.add(jwtRule2);
                return jwtRules;
	}
	/**
	 * 自定义权限验证规则，如果您熟悉shiro的规则表达式，可自定义规则以便定制更简洁有效的规则
         * 如果你扩展了shiro的Filter,通过这个方法为扩展的Filter指定规则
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

修改配置适配器ApplicationSecurityConfig：
```
@Configuration
public class ApplicationSecurityConfig extends JsetsShiroConfigurationAdapter{
    // 账号信息提供者实现
    @Autowired
    private ShiroAccountProviderImpl accountProviderImpl;
    // 无状态鉴权账号信息提供者实现
    @Autowired
    private StatelessAccountProviderImpl statelessAccountProvider;
    // 密码错误次数超限处理器实现
    @Autowired
    private PasswdRetryLimitHandlerImpl passwdRetryLimitHandler;
    // 动态过滤规则提供者实现
    @Autowired
    private FilteRulesProviderImpl filteRulesProviderImpl;
    @Override
    protected void configure(SecurityManagerConfig securityManager) {
        // 设置账号信息提供者实现
        securityManager.setAccountProvider(this.accountProviderImpl);
        // 设置密码错误次数超限处理器实现
        securityManager.setPasswdRetryLimitHandler(this.passwdRetryLimitHandler);
	// 无状态鉴权账号信息提供者实现，如果不设置此项无状态鉴权默认使用this.shiroAccountProvider
	securityManager.setStatelessAccountProvider(statelessAccountProvider);
    }
    @Override
    protected void configure(FilterChainConfig filterChain) {
        // 设置过滤规则提供者，实现动态URL鉴权过滤
        filterChain.setShiroFilteRulesProvider(this.filteRulesProviderImpl);
    }
}
```
这样在系统启动的时候会通过shiroFilteRulesProvider将所有的过滤规则从数据库加载到shiro中，如果您在角色管理中将角色对应的资源做了修改需要进行过滤规则刷新：

```
@Service
public class RoleResourceService {
    @Autowired
    private JdbcEnhance jdbcEnhance;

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
	// 角色对应的资源改变，要刷新动态过滤规则，以便及时应用更新
	ShiroUtils.reloadFilterRules();
    }
    public void deleteResourceByRole(String roleId){
        jdbcEnhance.delete(SqlBuilder.BUILD()
	                .DELETE_FROM("T_ROLE_RESOURCE")
	                .WHERE("ROLE_ID = ?")
	, roleId);
	// 角色对应的资源改变，要刷新动态过滤规则，以便及时应用更新
	ShiroUtils.reloadFilterRules();
    }
}
```







