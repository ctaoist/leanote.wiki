**修改了 leanote 的分类页面的逻辑**，使之贴近 Hexo，Jekyll，Hugo 等静态博客，具体描述如下：

1. 原先 Leanote 的逻辑：要整个笔记本被设置成 Blog，才把整个笔记本看成一个分类，子笔记本也是同样的逻辑，而且也没有所有分类的页面
2. 修改后的逻辑：添加了一个**所有分类页面**，类似[这种](https://blog.ctaoist.cn/blog/cates/ctaoist)；不需要把整个笔记本设置成 Blog，只需要该笔记本下有笔记被设置成 Blog，在所有分类页面中就能看到这个分类
3. 每篇博客也能看到自己的分类

增加的功能：

1. Mermaid, Chartjs, Emoji 等支持
2. 博文置顶功能
3. 添加 RSS 功能
4. **支持七牛云图床**，不同的前缀看成不同的相册：`prefix/image-name.png`，[使用方法](https://github.com/ctaoist/leanote/wiki/Configuration#%E5%9B%BE%E5%BA%8A%E9%85%8D%E7%BD%AE)。
5. Ace 中英文混排优化
6. 升级 Ace, 并且 **Ace Editor 中的代码块也能高亮**，支持大部分常用语法
7. 增加 SiteMap，地址为 `SiteUrl + /blog/sitemap.xml` 或者 `SiteUrl + /blog/sitemap/:userIdOrEmail`
8. 禁用 Demo 账号，屏蔽 Demo 路由，未匹配路由重定向

修复的功能：

1. 导入主题时，如果zip包不是由Leanote导出的，而是普通压缩程序创建的包，则会出错，已修复
2. 博客后台更改排序方式，在归档页面无效，已修复
3. 存配置是可能会保存多个相同的配置，已修复
4. 退出功能和 SiteUrl 配置强关联，已修复