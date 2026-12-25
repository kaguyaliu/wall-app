# 万能墙 Android 客户端

`https://wall.lhuiye.cn` 的 Android 安装包与自动更新清单。

## 下载

最新版本：**2.0.4**（versionCode 13）

- 网盘下载（推荐，手机点开即可转存/下载）：<https://pan.quark.cn/s/2a8409a26761>
- 提取口令：`/~020a3dEkEZ~:/`
- Gitee 直链（备用 / 自动更新源）：<https://gitee.com/kaguyaliu/wall-app/raw/master/apk/wall-2.0.4-release.apk>
- 版本清单：`version.json`

> 网盘里的文件名为「wall-2.0.4 (1)」，内容与 Gitee 直链的 `wall-2.0.4-release.apk` 相同（SHA-256 一致）。

## 2.0.4 更新内容

- 新增「选择浏览内核」：系统 Chrome（TWA）或内置 WebView，首次启动自己选
- 没装 Chrome 也能用：自动选择时直接进入 WebView，不弹安装框
- 明确选择 Chrome 但不可用时，提供「去安装 / 去启用」「已安装，重试」「改用内置 WebView」三个出口
- 长按桌面图标 →「浏览内核」，或站内「设置 → 界面 → 浏览内核」随时切换
- 保留 2.0.3 的自动更新、下载进度、SHA-256 校验、R8 混淆和网站同款图标

## 安装

1. 从上面的网盘链接下载 APK（或在手机浏览器打开 Gitee 直链）。
2. 手机允许“安装未知来源应用”。
3. 安装后打开，登录、发帖、上传、下载都在 App 内完成。

已经安装 2.0.3 及以上的可以直接覆盖安装，签名一致，不会丢登录状态。

## 自动更新

自动更新**始终从 Gitee 读取** `version.json`，不依赖网盘：

- App 启动后读取仓库里的 `version.json`，比较 `versionCode`；
- 有新版本时弹窗显示版本号和更新内容；
- 下载时显示进度；
- 下载完成后校验 SHA-256，再交给系统安装器；
- 同一进程只检查一次，跨启动有 60 秒节流；
- 站点页面里的 `wallapp://check-update` 链接可以手动触发检查。

网盘只作为**手动下载入口**；自动更新不会走网盘，也不会因为网盘链接失效而失效。

## 发新版流程

1. 修改 App 的 `versionCode`（必须递增）和 `versionName`，重新打包。
2. 把新 APK 以带版本号的文件名放到 `apk/` 目录，不要覆盖旧包。
3. 修改 `version.json` 的 `versionCode`、`versionName`、`apkUrl`、`sha256`、`size`、`changelog`、`force`。
4. 如换了网盘分享，同步更新本 README 的「下载」段。
5. 提交并推送。

## 签名

所有 APK 必须使用同一份 `keystore/wall-release.jks` 签名，否则不能覆盖安装。

证书 SHA-256：

```text
04:84:16:38:13:BA:E6:5A:95:EF:3F:43:9B:B4:AF:AD:C9:E3:10:F3:A9:17:90:D4:10:63:A2:94:4A:88:47:F2
```
