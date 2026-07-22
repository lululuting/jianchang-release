# jianchang-release

见长（meiri_pai）发版与检查更新清单。

App 内读取：

```text
https://raw.githubusercontent.com/lululuting/jianchang-release/main/release/version.json
```

## 发版

1. 上传 APK 到本仓 GitHub Release（建议文件名 `jianchang.apk`）
2. 更新 `release/version.json` 的 `versionCode` / `versionName` / `androidUrl` / `changelog`
3. push 后可用 raw 地址验证

`versionCode` 必须与 App `pubspec.yaml` 的 `+N` 对齐并递增。
