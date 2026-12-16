# SleepyLiquid · 抖音液态玻璃

为抖音 Android 标准版的顶栏、底部导航、头像和评论区加入 Glasmio 液态玻璃。右侧点赞、评论、收藏和分享采用半透明轮廓，点击、计数和选中状态继续由抖音处理。

- 底栏支持图文、仅图标、仅文字和分组样式，可按住横拖切换标签。
- 可独立设置玻璃底色、选中强调色和玻璃更新频率。
- 无法确认原生控件时保留抖音界面。设置内可手动导出诊断包，模块不自动上传。

## 安装

- Android 13+、arm64-v8a、支持 libxposed API 102 的 LSPosed。
- 支持核验抖音标准版 41.0.x–41.3.x；接入能力以模块首页的实际提示为准，不支持极速版。
- 安装签名 APK，在 LSPosed 中启用模块，作用域只选 `com.ss.android.ugc.aweme`，再完全退出并重新打开抖音。

## 源码与反馈

- [Cold577/Douyin-Sleepy-Glass](https://github.com/Cold577/Douyin-Sleepy-Glass) · GPL-3.0，[第三方许可](https://github.com/Cold577/Douyin-Sleepy-Glass/blob/main/NOTICE.md)
- [反馈问题](https://github.com/Cold577/Douyin-Sleepy-Glass/issues)。如遇底栏消失或闪退，请附版本、复现步骤和大概时间；诊断包建议通过私下渠道提供，不要直接贴到公开 Issue。

独立模块，与抖音、字节跳动无隶属关系。
