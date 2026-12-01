DocBox GitHub Pages 更新源配置

一、需要上传的文件

把本目录下三个文件上传到 GitHub 仓库 OfflineDocumentReader 的默认分支根目录：

1. docbox-1.9.0-release.apk
2. latest.json
3. APK-SHA256.txt（可选）

上传后确认以下地址可访问：

https://prinpea.github.io/OfflineDocumentReader/latest.json

https://prinpea.github.io/OfflineDocumentReader/docbox-1.9.0-release.apk

https://prinpea.github.io/OfflineDocumentReader/privacy-policy.html

二、如果 APK 放在 GitHub Releases

如果不想把 14MB APK 放进仓库，可以把 APK 上传到 Releases，
然后修改 latest.json 的 apkUrl 为 Release 资源地址，例如：

https://github.com/PrinPea/OfflineDocumentReader/releases/download/v1.9.0/docbox-1.9.0-release.apk

三、测试更新提示

当前 latest.json 的 versionCode 是 61，与 1.9.0 相同，所以不会提示更新。

要测试弹窗，可以临时把 latest.json 改成：

{
  "versionCode": 62,
  "versionName": "1.9.1 测试",
  "apkUrl": "https://prinpea.github.io/OfflineDocumentReader/docbox-1.9.0-release.apk",
  "changelog": "这是一次更新提示测试",
  "force": false
}

然后：

1. 打开 DocBox 1.9.0
2. 等待约 6 秒，或进入 ALL → 检查更新
3. 应出现“发现新版本 1.9.1 测试”
4. 点“去下载”应打开下载地址

测试完成后把 versionCode 改回 61，避免用户一直收到提示。

四、以后发布新版本

1. 每次版本递增 versionCode
2. 上传新的 APK
3. 修改 latest.json 的 versionCode、versionName、apkUrl、changelog
4. 用户打开旧版 DocBox 时，每天检查一次更新

五、注意

- latest.json 必须是公开可访问的静态文件
- 更新检查不经过 DocBox 服务器
- 如果 GitHub Pages 访问慢，用户检查更新可能失败，但不影响正常使用
- 强制更新可以把 force 设为 true，但用户仍可能通过返回键退出
