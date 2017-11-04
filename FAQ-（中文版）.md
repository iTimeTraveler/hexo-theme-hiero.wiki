如果您有好的使用经验和使用技巧，可以自由添加在下面，写累了就直接睡觉，没关系的。

***

## 如何修改站点语言？
修改博客的`_config.yml`(不是主题的_config.yml！), 更改以下字段:

```diff
- language: en
+ language: zh-CN
```

你可以在 `hiero/languages` 文件夹找到本主题支持的语言。

## 如何添加文章摘要？
在你要添加文章摘要的文章中添加`<!-- more -->`标签，本主题会自动生成文章摘要。

## 如何添加关于页面？
1. 前往博客的`source`文件夹
1. 新建一个名为`about`的文件夹
1. 在`about`文件夹中新建`index.md`
1. 在`index.md`的Front-matter中设置`layout: about`，title自便。
1. 按照正常博文的格式书写你自己（谢绝自我出道）

## 如何添加表格？
请参考教程：[单元格和表头](http://xianbai.me/learn-md/article/extension/table.html)