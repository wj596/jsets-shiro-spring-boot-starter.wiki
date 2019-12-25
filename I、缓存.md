组件默认使用基于ConcurrentHashMap的内存缓存。

如果您的项目中使用了Spring缓存(在配置类或者启动类上添加了@EnableCaching注解)，则会使用Spring缓存。

Spring默认的缓存是guava（基于内存的HashMap），如果检测到类路径下有ehcache.xml会自动启用ehcache缓存；
如果类路径下没有ehcache.xml而在application.x(y)ml中有spring.redis的配置则启用redis缓存。

### 缓存相关配置属性：
```
#是否启用认证\授权数据缓存，不配置默认不启用
jsets.shiro.auth-cache-enabled=true
```
auth-cache-enabled启用后会将用户的认证信息、用户的授权信息进行缓存，以后使用这些数据会优先从缓存中获取。比如要访问一个URL，shiro需要判断您是否有权限访问这个URL，此时就行需要查询用户的角色，auth-cache-enabled启用了从缓存中查询角色，没启用则从数据库中查询用户角色。

### ehcache
单机部署的项目建议使用ehcache，简单方便，如果使用ehcache缓存，推荐在ehcache.xml中添加配置如下：
```
<?xml version="1.0" encoding="UTF-8"?>
<ehcache>
	<diskStore path="java.io.tmpdir" />
	

	<!-- ================= jsets-security-shiro相关缓存配置  ====================-->
	<!-- 属性说明-->
	<!-- name:cache的名称，必须是唯一的-->
	<!-- maxEntriesLocalHeap:内存中保持的对象数量 -->
	<!-- overflowToDisk:缓存数据数量超过maxElementsInMemory限制后是否缓存到磁盘上，这里设为true确保数据不丢失 -->
	<!-- eternal:是否是永恒数据，这里设为true确保数据不丢失，清扫任务交由程序逻辑 -->
	<!-- statistics:开启命中统计 -->
	
	<!-- 活跃的SESSION缓存 -->
	<cache 	name="shiro-activeSessionCache" 
			maxEntriesLocalHeap="2000"
			overflowToDisk="true" 
			eternal="true"
			statistics="true">
	</cache>
	<!-- 密码重试次数缓存 -->
	<cache 	name="shiro-passwordRetryCache" 
			maxEntriesLocalHeap="2000"
			overflowToDisk="true" 
			eternal="true"
			statistics="true">
	</cache>
	<!-- 保持账号唯一用户登陆缓存 -->
	<cache 	name="shiro-keepOneUserCache"
			maxEntriesLocalHeap="2000"
			overflowToDisk="true" 
			eternal="true"
			statistics="true">
	</cache>
	<!-- 认证数据缓存 ，最后一次访问后一小时失效 -->
	<cache name="shiro-authenticationCache"
           maxEntriesLocalHeap="2000"
           overflowToDisk="false"
           eternal="false"
           timeToIdleSeconds="3600"
           statistics="true">
    </cache>
    <!-- 授权数据缓存  ，最后一次访问后一小时失效-->
	<cache name="shiro-authorizationCache"
           maxEntriesLocalHeap="2000"
           overflowToDisk="false"
           eternal="false"
           timeToIdleSeconds="3600"
           statistics="true">
    </cache>
    <!-- 已使用过的令牌缓存 ，仅存活一小时-->
    <cache name="shiro-tokenBurnersCache"
           maxEntriesLocalHeap="2000"
           overflowToDisk="true"
           eternal="false"
           timeToLiveSeconds="3600"
           statistics="true">
    </cache>
</ehcache>
```
### redis
集群部署的项目建议使用redis，集群共享方便


### 认证授权信息缓存
如果开启了认证/授权数据缓存jsets.shiro.auth-cache-enabled=true，请确保用户认证相关信息、用户授权相关信息发生改变时要进行缓存刷新，否则这些变更只能等到用户下次登陆时才能在系统中体现。

认证授权信息缓存同步代码：
```
@Service
public class UserService {
	@Autowired
	private JdbcEnhance jdbcEnhance;
	@Autowired
	private UserRoleService userRoleService;
        /**
	 * 保存用户信息
	 */
	@Transactional
	public void save(UserEntity user){
		if(Strings.isNullOrEmpty(user.getId())){
		// 密码明文加密存储
	        user.setPassword(shiroSecurityService.password(user.getPassword()));
			user.setStatus(UserEntity.USER_STATUS_OK);
			jdbcEnhance.insert(user);
		} else {
			userRoleService.deleteByUser(user.getId());
			jdbcEnhance.update(user);
		}
                // 保存用户角色
		if(!Strings.isNullOrEmpty(user.getRoleCodes())){
			for(String roleName:CommonUtil.split(user.getRoleCodes())){
				UserRoleEntity userRole = new UserRoleEntity();
				userRole.setUserId(user.getId());
				userRole.setRoleId(roleName);
				userRoleService.save(userRole);
			}
			// 清除该用户的认证和授权信息缓存
			ShiroUtils.clearAuthCache(user.getAccount());
		}
	}
	/**
	 * 修改用户状态(锁定\解锁\禁用\启用)
	 */
	public void updateStatus(String account,Short status){
		jdbcEnhance.update(SqlBuilder.BUILD()
						.UPDATE("T_USER")
						.SET("STATUS = ?")
						.WHERE("ACCOUNT = ?"), 
					status,account);
		// 清除该用户的认证和授权信息缓存
		ShiroUtils.clearAuthCache(user.getAccount());
	}

        // 其余操作参见jsets-shiro-demo
}
```


