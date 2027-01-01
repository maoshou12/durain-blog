# Durain 的出走日记

一个单文件的个人旅行博客：所有内容都在 `index.html` 里，不需要安装任何东西。

## 调整动效

打开系统「减少动态效果」即可使用静态版，日夜切换、筛选和阅读仍可正常使用。动效都在 `index.html` 内，不需要联网加载动画库。

- 首页：搜索 `.mesh::after` 调整渐变漂移周期（18 秒），离开首屏暂停；`.flight .plane` 控制纸飞机入场（0.9 秒）。两者只在宽度至少 1000px、支持鼠标悬停的设备上播放。搜索 `.brand:hover` 可关闭标志扫光。
- 卡片：照片优先，没填封面或图片加载失败时用文章 ID 和主题色生成山景。搜索 `function cover` 调整插画；搜索 `.card:hover .cover` 把 `scale(1.035)` 改成 `scale(1)` 可关闭悬停放大。单篇在宽屏横排，多篇自动分栏。
- 筛选：搜索 `id: "shuffle"` 修改换位时长（200 毫秒），或把 `const animate = filtering ...` 整行改成 `const animate = false;`。不会改变文章顺序。
- 泼墨：搜索 `function spill` 修改黑白墨色及分叉，想直接切换主题可在 `const ctx = inkLayer.getContext` 前加 `return apply();`。

## 怎么写新文章（最省事）

1. 打开网站，点右上角的铅笔按钮「写一篇」（或者在网址后面加 `#write`）。
2. 写好标题、地点、正文，右边会实时预览。
3. 点「下载新网页」，会下载一个已经放好这篇文章的 `index.html`。
4. 到 GitHub 仓库页面点 **Add file → Upload files**，把它拖进去覆盖原来的 `index.html`，点 **Commit changes**。
5. Cloudflare 会自动重新部署，一两分钟后刷新网站就能看到。

> 「存草稿」只存在当前这台设备的浏览器里，别人看不到。
> 想先藏起一篇文章，在它的配置里加一行 `hidden: true,`。

## 怎么改个人信息

打开 `index.html`，顶部的 `SITE`（名字、简介、社交链接、足迹、愿望清单）和 `POSTS`（文章）就是全部要改的地方，照着里面的注释改就行。

## 怎么加图片

1. 先把照片压缩：宽度 1600 像素以内，每张 300KB 左右（可以用 squoosh.app 或 tinypng.com）。手机上打开会快很多。
2. 文件名用英文或数字，例如 `kathmandu-01.jpg`。
3. 上传到 `images/` 文件夹，然后在文章里写 `![图片说明](images/kathmandu-01.jpg)`，或者把封面写成 `cover: "images/kathmandu-01.jpg"`。

## 网站在 Cloudflare 上是怎么跑的

这个仓库已经接到 Cloudflare 上了（用的是 Cloudflare 的 **Workers** 静态网站方式，项目名 `durain-blog`）。
每次往 `main` 分支提交，Cloudflare 会自动重新部署，一两分钟后网站就是最新的。
在 GitHub 上每次提交旁边会出现一个「Workers Builds: durain-blog」的勾，绿色就是部署成功。

### 找到网站地址

1. 登录 Cloudflare，进入 **Workers & Pages**，点 `durain-blog`。
2. 打开 **Domains**（或 **Settings → Domains & Routes**）页，能看到 `durain-blog.<你的子域名>.workers.dev` 这个免费地址，点开就是网站。

### 国内访问：建议绑一个自己的域名

`workers.dev`（以及 `pages.dev`）这类 Cloudflare 免费地址在中国大陆常常打不开。Durain 和国内的朋友要能看，最好绑一个自己的域名：

1. 准备一个域名（可以在 Cloudflare 的 **Domains** 页直接买，也可以用别处买的）。用别处买的，要先在 Cloudflare 里 **Add a domain**，再按提示到原注册商那里把 nameserver 改成 Cloudflare 给的两个。
2. 回到 **Workers & Pages → durain-blog → Domains**（或 **Settings → Domains & Routes**），点 **Add → Custom domain**，填比如 `blog.你的域名.com`，确认。
3. Cloudflare 会自动加好 DNS 和证书，几分钟后就能用新地址打开。

> 绑了自己的域名后国内一般能打开，但 Cloudflare 免费版在国内的速度不算快，图片记得压缩。

### 如果以后想换成 Cloudflare Pages

也可以：**Workers & Pages → Create → Pages → Connect to Git** 选这个仓库，Framework preset 选 **None**，Build command 留空，Build output directory 填 `/`。不过现在的 Workers 方式已经能自动部署，没必要换。

`_headers` 文件两种方式都会自动读取，给网站加安全和缓存设置，不用管它。

## 上线前检查

- [ ] 删掉 `POSTS` 里的「测试文章」
- [ ] 把 `links` 换成真的小红书 / Instagram 主页和邮箱（不要的删掉）
- [ ] 写好 `bio` 自我介绍，想要的话加头像 `avatar`
- [ ] 想的话把 `showWriteButton` 改成 `false`，访客就看不到「写一篇」按钮（你自己仍可以访问 `网址#write` 写文章）
