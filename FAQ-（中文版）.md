### 如何修改站点语言？
修改博客的`_config.yml`(不是主题的_config.yml！), 更改以下字段:

```diff
- language: en
+ language: zh-CN
```

你可以在 `hiero/languages` 文件夹找到本主题支持的语言。

### 如何添加文章摘要？
在你要添加文章摘要的文章中添加`<!-- more -->`标签，在此标签之前的一切内容都将成为文章摘要。