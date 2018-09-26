添加一个分类页面，并在菜单中显示页面链接。

新建一个页面，为命名categories命令如下：

 hexo new page categories
编辑刚新建的页面，将页面的类型设置为categories，主题将自动为这个页面显示所有分类。

 title: 分类
 date: 2014-12-22 12:39:04
 type: "categories"
 ---
注意：如果有启用多说或者Disqus评论，默认页面也会带有评论。需要关闭的话，请添加字段comments并将值设置为false，如：

 title: 分类
 date: 2014-12-22 12:39:04
 type: "categories"
 comments: false
 ---
在菜单中添加链接编辑主题的。_config.yml，将menu中的categories: /categories注释。去掉，如下：

 menu:
   home: /
   categories: /categories
   archives: /archives
   tags: /tags