# 关于 nanami

你好，我是 **nanami**。欢迎来到我的个人博客。

## 友链申请

欢迎交换友链！你可以通过以下任意一种方式在 GitHub 仓库 [nanami233333/Shirone](https://github.com/nanami233333/Shirone) 中申请添加友链：

- **提交 Issue**：前往 [GitHub Issues](https://github.com/nanami233333/Shirone/issues/new) 新建 Issue，附上你的站点信息。
- **提交 PR**：Fork 仓库后，在 [`src/data/friends.ts`](https://github.com/nanami233333/Shirone/blob/main/src/data/friends.ts) 的 `friendsData` 数组中追加你的站点条目，并发起 [Pull Request](https://github.com/nanami233333/Shirone/pulls)。

### 申请信息格式

提交 Issue 时请提供以下信息（提交 PR 请按此结构追加到 `friendsData`）：

- **站点名称**（`title`）：你的博客或站点名称
- **站点链接**（`siteurl`）：站点地址（`https://...`）
- **站点简介**（`desc`）：一句话介绍
- **头像 / 图标**（`imgurl`）：可访问的图片链接
- **标签**（`tags`，可选）：用于分类筛选的标签数组

```ts
{
	id: 2,
	title: "你的站点名称",
	imgurl: "https://example.com/avatar.png",
	desc: "一句话简介",
	siteurl: "https://example.com/",
	tags: [],
}
```

### 本站信息

- **站点名称**：nanami
- **站点链接**：https://nanami233.com/
- **站点简介**：nanami 的个人博客
- **头像 / 图标**：https://nanami233.com/logo/icon.webp
- **RSS**：https://nanami233.com/rss.xml
