### 强制下线相关配置属性：
```
#是否启用强制用户下线(系统管理员通过session操作迫使指定用户下线),不配置默认不启用
jsets.shiro.force-logout-enable=true
#用户被强制下线后跳转的页面,force-logout-enable=true时此项有用,不配置默认login-url
jsets.shiro.force-logout-url=/force_logout
```
### 在线用户查询：
```
@Controller
@RequestMapping("/online")
public class OnlineAction {
    // jsets-shiro组件提供的， 安全功能聚合服务
    @Autowired
    private ShiroSecurityService shiroSecurityService;
	
    /**
     * 当前在线用户
     */
    @RequestMapping("/list")
    public String list(Model model) {
    	// 当前存活的Session数量
    	int onlineCount = this.shiroSecurityService.getActiveSessionCount();
    	// 当前存活的Session列表
    	List<Session> activeSessions = this.shiroSecurityService.getActiveSessions();
    	// 包装OnlineUserVo
    	List<OnlineUserVo> onlineUsers = Lists.newArrayList();
    	// 包装代码见DEMO
    	model.addAttribute("onlineCount",onlineCount);
    	model.addAttribute("onlineUsers",onlineUsers);
        return "online/online_list";
    }
    
    /**
     * 强制SESSION下线
     */
    @RequestMapping("/do_force_fogout")
    public String doForceLogout(@RequestParam(name="sessionId") String sessionId) {
    	this.shiroSecurityService.forceLogout(sessionId);
        return "redirect:/online/list";
    }
}
```
在线用户列表:

![当前在线用户](http://upload-images.jianshu.io/upload_images/2897315-644e0acc6d165d29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

强制下线效果：

![当前用户被管理员强制下线](http://upload-images.jianshu.io/upload_images/2897315-e975737f4e58bcd5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)