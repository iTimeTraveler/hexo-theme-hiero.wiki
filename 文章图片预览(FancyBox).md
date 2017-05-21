Hiero 使用 [Fancybox] 来提供文章图片预览.

``` markdown
![img caption](img url)

{% fancybox img_url [img_thumbnail] [img_caption] %}
```

或者

## 文章图片预览
修改要添加预览图片的Post的Front-matter
``` yaml
---
title: {{ title }}
date: {{ date }}
tags:
# 添加预览图片图片
photo: #自定义图片url
---
