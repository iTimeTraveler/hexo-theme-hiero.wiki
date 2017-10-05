># 重要信息
>该特性并未在Release [v1.0](https://github.com/iTimeTraveler/hexo-theme-hiero/releases/tag/v1.0) 中提供。<br />想要尝鲜？clone最新的master分支即可！

本组件可在您的文章底部显示打赏按钮。

主题配置文件：

``` yaml
# donation button
donate:
    enable: true #总开关
    message: '如果觉得我的文章对您有用，请随意打赏。您的支持将鼓励我继续创作!' #打赏消息
    wechatImage: #微信支付二维码图片
    alipayImage: #支付宝付款二维码图片
```

- `donate.enable`可以设置是否展示打赏组件，是本功能特性的总开关。`true`为开启，`false`为关闭，若不配置则本主题将无法正常工作。
- `donate.message`可以设置打赏界面的提示语
- `donate.wechatImage`&`donate.alipayImage`付款二维码图片，你懂得。
