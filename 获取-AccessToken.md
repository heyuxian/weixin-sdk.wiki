如果用户需要获取 AccessToken，请参考以下代码： 

```java
@Autowired
private AccessTokenService accessTokenService;
public void getAccessToken() {
    AccessToken accessToken = accessTokenService.getAccessToken();
}
```

**注：**

> AccessTokenService 已经实现了自动刷新机制，用户无需手动刷新 AccessToken。