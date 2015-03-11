设置 [Google站点管理工具](https://www.google.com/webmasters/tools/) 的验证字符串，用于提交 sitemap

## 获取 google site verification code

登录 Google Webmaster Tools，导航到验证方法，并选择 `HTML Tag`。将会获取到一段代码： 

```
<meta name="google-site-verification" content="XXXXXXXXXXXXXXXXXXXXXXX" />
```

将 `content` 里面的 `XXXXXXXXXXXXXXXXXXXXXXX` 复制出来。

## 设置主题

编辑**站点**的 `_config.yml`，新增字段 `google_site_verification`

```
google_site_verification: XXXXXXXXXXXXXXXXXXXXXXX
```