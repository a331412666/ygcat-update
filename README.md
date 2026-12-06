# YGCat 更新源

客户端：**设置 → 检查更新** 读取这里的 `remote.json`。

```
https://raw.githubusercontent.com/a331412666/ygcat-update/main/remote.json
```

APK 放在本仓库的 Releases 里，`remote.json` 的 `apkUrl` 指向对应直链。

## 字段

```json
{
  "notice": "公告（可选）",
  "update": {
    "versionCode": 2,
    "versionName": "1.0.1",
    "apkUrl": "https://github.com/.../releases/download/1.0.1/YGCat_1.0.1.apk",
    "changelog": "这次改了什么",
    "sha256": "下载后校验用，与 apk 一致",
    "force": false,
    "mirrors": ["备用下载地址，可选"]
  }
}
```

- `versionCode` 必须大于客户端当前版本才会提示更新
- `sha256` 留空则跳过校验
- `force: true` 只是标记，客户端仍由用户确认安装

## 发布

在手机或任一带 token 的环境：

```bash
# 1. 建 release 并上传 APK
# 2. 算 sha256
sha256sum YGCat_1.0.1.apk
# 3. 更新本文件 versionCode/versionName/apkUrl/sha256
# 4. 提交
```

`raw.githubusercontent.com` 有 CDN 缓存，改完约 1~5 分钟生效。
