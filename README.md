# 万能墙 Android 客户端

`https://wall.lhuiye.cn` 的 Android 安装包与自动更新清单。

## 下载

最新版本：**2.0.3**

- 安装包：`apk/wall-2.0.3-release.apk`
- 直链：<https://gitee.com/kaguyaliu/wall-app/raw/master/apk/wall-2.0.3-release.apk>
- 发布页：<https://gitee.com/kaguyaliu/wall-app/releases/tag/v2.0.3>
- 版本清单：`version.json`

## 2.0.3 更新内容

- TWA 启动页先检查更新：2.5 秒超时，不卡进入网站
- 更新弹窗显示版本、更新内容和 APK 大小；下载失败可重试
- 下载完成校验 SHA-256 与文件大小后再交给系统安装器
- 支持 `force` / `minVersionCode` 强制更新与安装权限回跳
- 开启 R8 混淆和资源裁剪，移除未使用的震动、旧存储权限
- 启动图标换成网站同款薄荷绿对话气泡，含圆形、自适应和 Android 13 单色图标
- 保留 Chrome 检测、TWA/Custom Tabs/WebView 回退和站内完整功能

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
- 同一进程只检查一次，跨启动有 60 秒节流；
- 站点页面里的 `wallapp://check-update` 链接可以手动触发检查。

## 发新版流程

1. 修改 App 的 `versionCode`（必须递增）和 `versionName`，重新打包。
2. 把新 APK 以带版本号的文件名放到 `apk/` 目录，不要覆盖旧包。
3. 修改 `version.json` 的 `versionCode`、`versionName`、`apkUrl`、`sha256`、`size`、`changelog`、`force`。
4. 提交并推送。

## 签名

所有 APK 必须使用同一份 `keystore/wall-release.jks` 签名，否则不能覆盖安装。

证书 SHA-256：

```text
04:84:16:38:13:BA:E6:5A:95:EF:3F:43:9B:B4:AF:AD:C9:E3:10:F3:A9:17:90:D4:10:63:A2:94:4A:88:47:F2
```

## 已知限制

- TWA 全屏依赖线上 `https://wall.lhuiye.cn/.well-known/assetlinks.json` 返回 200。2026-12-25 复查已返回 200，包名和签名指纹一致；若以后校验失效，App 会自动回退 Custom Tabs（会显示浏览器地址栏），不会白屏。
- 2.0.2 的 TWA 路径还没有自动更新入口；2.0.2 用户需要手动安装一次 2.0.3，之后版本可自动更新。
- `REQUEST_INSTALL_PACKAGES` 是自更新 APK 拉起系统安装器所必需；部分手机安全软件仍可能提示“可安装应用”，这是自更新机制本身的限制。
