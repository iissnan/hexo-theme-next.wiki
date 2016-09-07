添加 多说 或者 Disqus 第三方评论系统。当同时设置了 多说 和 Disqus 时，优先选择多说。建议选择使用多说，因为通过chrome debug分析，目前（2016-09-07）Disque设置之后要加载很长时间，即使在本地都要加载几分钟直至超时。

> NexT 主题为多说提供了一套自定义的样式。

## 使用多说

1. 使用多说前需要先在 [多说](http://duoshuo.com/) 创建一个站点。具体步骤如下：

    1. 登录后在首页选择 “我要安装”。
    1. 创建站点，填写站点相关信息。注意，_多说域名_ 这一栏填写的即是你的 `duoshuo_shortname`。

1. 编辑**站点和主题的** `_config.yml` 添加 `duoshuo_shortname` 字段（先搜索，如果有就不用），设置如下

    ```
    duoshuo_shortname: your-duoshuo-shortname
    ```
    （注）duoshuo short name: 你的多说二级域名去掉 .duoshuo.com 部分,如下：
![duoshuo comment](http://od3p9hvyr.bkt.clouddn.com/duoshuo_comment.jpg)



***

## 使用 [Disqus](https://disqus.com)

编辑**站点和主题的**的 `_config.yml` ，添加 `disqus_shortname` 字段（先搜索，如果有就不用），设置如下

```
disqus_shortname: your-disqus-shortname
```
如需取消某个页面的评论，在md文件的front-matter中增加
```
comments: false
```