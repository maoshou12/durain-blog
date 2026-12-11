# Durain 的出走日记

一个单文件的个人旅行博客：所有内容都在 `index.html` 里，不需要安装任何东西。

## 怎么写新文章（最省事）

1. 打开网站，点右下角「✎ 写一篇」（或者在网址后面加 `#write`）。
2. 写好标题、地点、正文，右边会实时预览。
3. 点「下载新网页」，会下载一个已经放好这篇文章的 `index.html`。
4. 到 GitHub 仓库页面点 **Add file → Upload files**，把它拖进去覆盖原来的 `index.html`，点 **Commit changes**。
5. Cloudflare Pages 会自动更新，一两分钟后刷新网站就能看到。

> 「存草稿」只存在当前这台设备的浏览器里，别人看不到。
> 想先藏起一篇文章，在它的配置里加一行 `hidden: true,`。

## 怎么改个人信息

打开 `index.html`，顶部的 `SITE`（名字、简介、社交链接、足迹、愿望清单）和 `POSTS`（文章）就是全部要改的地方，照着里面的注释改就行。

## 怎么加图片

1. 先把照片压缩：宽度 1600 像素以内，每张 300KB 左右（可以用 squoosh.app 或 tinypng.com）。手机上打开会快很多。
2. 文件名用英文或数字，例如 `kathmandu-01.jpg`。
3. 上传到 `images/` 文件夹，然后在文章里写 `![图片说明](images/kathmandu-01.jpg)`，或者把封面写成 `cover: "images/kathmandu-01.jpg"`。

## 怎么部署到 Cloudflare Pages

1. 登录 Cloudflare，进入 **Workers & Pages → Create → Pages → Connect to Git**，选这个仓库。
2. 设置：Framework preset 选 **None**，Build command 留空，Build output directory 填 `/`。
3. 点 **Save and Deploy**。以后每次往 `main` 分支提交，网站都会自动更新。
4. `_headers` 文件会被 Cloudflare 自动读取，给网站加安全和缓存设置，不用管它。

## 上线前检查

- [ ] 删掉 `POSTS` 里的「测试文章」
- [ ] 把 `links` 换成真的小红书 / Instagram 主页和邮箱（不要的删掉）
- [ ] 写好 `bio` 自我介绍，想要的话加头像 `avatar`
- [ ] 想的话把 `showWriteButton` 改成 `false`，访客就看不到「写一篇」按钮（你自己仍可以访问 `网址#write` 写文章）
