**获取 AccessToken**

系统中所提供的接口一般情况是自动获取 AccessToken，不需要用户提供，如果用户需要手动获取，请参考以下代码： 

```java
@Autowired
private AccessTokenService accessTokenService;
public void getAccessToken() throws Exception {
    AccessToken accessToken = accessTokenService.getAccessToken();
}
```

**注：**

> AccessTokenService 已经实现了自动刷新机制，用户无需手动刷新 AccessToken。