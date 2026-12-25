# 万能墙 Android 客户端

`https://wall.lhuiye.cn` 的 Android 安装包与自动更新清单。

## 下载

最新版本：**2.0.6**（versionCode 15）

- Gitee 直链（推荐 / 自动更新源）：<https://gitee.com/kaguyaliu/wall-app/raw/master/apk/wall-2.0.6-release.apk>
- 夸克网盘备用（需登录夸克）：<https://pan.quark.cn/s/2a8409a26761>，提取口令 `/~020a3dEkEZ~:/`
- 版本清单：`version.json`

> 网盘仍为 2.0.4 旧包；2.0.6 请优先用 Gitee 直链。若网盘提示分享异常，请直接使用 Gitee 直链。

## 2.0.6 更新内容

- 全站顶栏新增「切换内核」按钮：客户端内任意有顶栏的页面都能直接切换
- Chrome（TWA）模式也能从「设置 → 界面 → 浏览内核」进入，不再只在 WebView 里显示
- 切换时携带当前页面地址与明暗主题，保存后回到刚才的位置，不再一律回首页
- 内核选择页重做为深色 / 亮色液态玻璃，和站内主题统一；不再是白底原生页
- 目标内核与当前一致时直接返回，不重启任务
- 选择页明确提示 Chrome 与 WebView 的 Cookie 独立，切换后可能需要重新登录
- 保留 2.0.5 的自动更新、下载进度、SHA-256 校验、R8 混淆和 WebView 兜底

## 安装

1. 用手机浏览器打开 Gitee 直链下载 APK；网盘链接作为备用。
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

网盘只作为**手动下载备用入口**；自动更新不会走网盘，也不会因为网盘链接失效而失效。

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
