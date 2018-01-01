通常shiro的URL过滤规则都是在配置文件中配置：
```
#基本静态过滤规则
jsets.shiro.filte-rules[0]=/assets/**-->anon
jsets.shiro.filte-rules[1]=/login/**-->authc
jsets.shiro.filte-rules[2]=/logout/**-->logout
jsets.shiro.filte-rules[3]=/restApi/delete*-->hmacRoles[admin]
jsets.shiro.filte-rules[4]=/restApi/**-->hmac
jsets.shiro.filte-rules[5]=/restApi2/delete*-->jwtRoles[admin]
jsets.shiro.filte-rules[6]=/restApi2/**-->jwt
jsets.shiro.filte-rules[7]=/**-->user,keepOne,forceLogout
```

如果系统中存在几十个上百个资源(菜单)，静态配置显然是困难的。如果再把权限拦截的粒度细化到功能级别(按钮）,那就根本没法通过属性进行配置了，shiro中提供了基于AOP的方式可以将权限的粒度控制到功能级别，但是无法实现动态变更。解决这一局限可以使用组件中的动态过滤规则提供者接口ShiroFilteRulesProvider。

实现ShiroFilteRulesProvider：
```
@Service
public class ShiroFilteRulesProviderImpl implements ShiroFilteRulesProvider{
	
	@Autowired
	private JdbcEnhance jdbcEnhance;
	
	/**
	 * 加载基于角色/资源的过滤规则
	 * <br>大部分系统的安全体系都是RBAC(基于角色的权限访问控制)授权模型。
	 * <br>即：用户--角色--资源(URL),对应关系可配并且存储在数据库中。
	 * <br>此方法提供的数据为：RolePermRule{url资源地址、needRoles需要的角色列表}
	 * <br>在shiro中生成的过滤器链为：url=roles[角色1、角色2、角色n]
	 * <br>当用户持有[角色1、角色2、角色n]中的任何一个角色，则给予访问，否则不予访问
	 * 
	 * <br>权限指用户能操作资源的统称、角色则说权限的集合。
	 * <br>权限授权模型直接表示为：用户--资源(URL)。
	 * <br>此方法提供的数据格为：PermRule{url资源地址、needPerms需要的权限列表}
	 * <br>在shiro中生成的过滤器链为：url=perms[权限编码1、权限编码2、权限编码n]
	 * <br>当用户持有[权限编码1、权限编码2、权限编码n]中的任何一个权限，则给予访问，否则不予访问
	 * 
	 * @return  @see org.jsets.shiro.model.RolePermRule
	 *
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
		return rolePermRules;
	}

	@Override
	public List<HmacRule> loadHmacRules() {
		/// HMAC数字签名鉴权过滤规则配置
		/// 为了展示数据原貌使用了编码配置
		/// 真实场景中可以通过界面配置，比如做一个"接口管理"功能
		/// 或者放到"资源管理"中和菜单、按钮一块管理
		// 删除操作需要通过HMAC数字摘要认证并且具有"role_admin"角色
		HmacRule hmacRule1 = new HmacRule("/hmac_api/delete","role_admin");
		// 其余操作需要通过HMAC数字摘要认证
		HmacRule hmacRule2 = new HmacRule("/hmac_api/**");
		List<HmacRule> hmacRules = Lists.newLinkedList();
		hmacRules.add(hmacRule1);
		hmacRules.add(hmacRule2);
		return hmacRules;
	}

	@Override
	public List<JwtRule> loadJwtRules() {
		/// JWT令牌鉴权过滤规则配置
		/// 为了展示数据原貌使用了编码配置
		/// 真实场景中可以通过界面配置，比如做一个"接口管理"功能
		/// 或者放到"资源管理"中和菜单、按钮一块管理
		/// 删除操作需要通过JWT令牌认证并且具有"role_admin"角色
		JwtRule jwtRule1 = new JwtRule("/jwt_api/delete","role_admin");
		// 其余操作需要通过JWT令牌认证
		JwtRule jwtRule2 = new JwtRule("/jwt_api/**");
		List<JwtRule> jwtRules = Lists.newLinkedList();
		jwtRules.add(jwtRule1);
		jwtRules.add(jwtRule2);
		return jwtRules;
	}

	@Override
	public List<CustomRule> loadCustomRules() {
        /// 加载自定义的规则
		return null;
	}
	
}
```