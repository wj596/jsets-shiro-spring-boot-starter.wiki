组件中提供三种缓存类型，分别是内存缓存(基于ConcurrentHashMap)、ehcache缓存、redis缓存(基于spring-boot-starter-data-redis)，默认使用内存缓存。

### 缓存相关配置属性：
```
#是否启用ehcache缓存，不配置默认不启用
#jsets.shiro.ehcache-enabled=true
#ehcache缓存配置文件，jsets.shiro.ehcache-enabled=true时此项有用
#jsets.shiro.ehcache-config-file=classpath:ehcache.xml
#是否启用redis缓存(依赖spring-boot-starter-data-redis),不配置默认不启用
#jsets.shiro.redis-enabled=true
#是否启用认证\授权数据缓存，不配置默认不启用
jsets.shiro.auth-cache-enabled=true
```

### ehcache
如果启用ehcache缓存需要指定ehcache配置文件ehcache.xml的存储位置ehcache-config-file，ehcache.xml配置如下：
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
如果启用redis缓存，请确保pom中添加了spring-boot-starter-data-redis依赖，redis配置如下：
```
###spring-boot-redis单机配置
spring.redis.database=0  
spring.redis.host=localhost
spring.redis.port=6379  
spring.redis.password= root
spring.redis.pool.max-active=8  
spring.redis.pool.max-wait=-1  
spring.redis.pool.max-idle=8  
spring.redis.pool.min-idle=0  
spring.redis.timeout=0
###spring-boot-redis集群配置
#spring.redis.cluster.nodes=(IP:端口)、(IP:端口)、(IP:端口)、(IP:端口)(IP:端口)、(IP:端口)
#spring.redis.cluster.max-redirects=5 
```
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
	@Autowired
	private ShiroSecurityService shiroSecurityService;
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
			shiroSecurityService.clearAuthCache(user.getAccount());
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
		shiroSecurityService.clearAuthCache(account);
	}

        // 其余操作参见jsets-shiro-demo
}
```


