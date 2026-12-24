# 万能墙 Android 客户端

`https://wall.lhuiye.cn` 的 Android 安装包与自动更新清单。

## 下载

最新版本：**1.3.1**

- 安装包：`apk/wall-1.3.1-release.apk`
- 直链：<https://gitee.com/kaguyaliu/wall-app/raw/master/apk/wall-1.3.1-release.apk>
- 发布页：<https://gitee.com/kaguyaliu/wall-app/releases/tag/v1.3.1>
- 版本清单：`version.json`

## 1.3.1 更新内容

- 回到站点原样：恢复网站自己的底部导航、发帖 FAB 和页面动效
- 移除原生底栏及隐藏站点导航的 CSS 覆盖
- 恢复点击高亮与页面滚动回弹
- 保留站点完整功能，仅保留必要的 WebView 壳能力
- 保留自动更新、上传下载、分享打印和 OAuth 回跳

## 安装

1. 下载 APK。
2. 手机允许“安装未知来源应用”。
3. 安装后打开，登录、发帖、上传、下载都在 App 内完成。

已经安装 1.1.0 及以上的可以直接覆盖安装，签名一致，不会丢登录状态。

## 自动更新

App 启动后会读取仓库里的 `version.json`，比较 `versionCode`：

- 有新版本时弹窗显示版本号和更新内容；
- 下载时显示进度；
- 下载完成后校验 SHA-256，再交给系统安装器；
- 6 小时内不重复检查，避免频繁打扰；
- 站点页面里的 `wallapp://check-update` 链接可以手动触发检查。

## 发新版流程

1. 修改 App 的 `versionCode`（必须递增）和 `versionName`，重新打包。
2. 把新 APK 以带版本号的文件名放到 `apk/` 目录，不要覆盖旧包（避免 CDN 继续返回旧文件）。
3. 修改 `version.json`：
   - `versionCode`：新包的 versionCode；
   - `versionName`：新版本名；
   - `apkUrl`：新 APK 的 raw 地址；
   - `sha256`：新 APK 的 SHA-256；
   - `size`：字节数；
   - `changelog`：更新说明；
   - `force`：是否强制更新。
4. 提交并推送。已经安装 1.2.0 及以上的设备会自动收到 1.3.1 更新。

## 签名

所有 APK 必须使用同一份 `keystore/wall-release.jks` 签名，否则不能覆盖安装。

证书 SHA-256：

```text
04:84:16:38:13:BA:E6:5A:95:EF:3F:43:9B:B4:AF:AD:C9:E3:10:F3:A9:17:90:D4:10:63:A2:94:4A:88:47:F2
```
