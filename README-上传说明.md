# GitHub 上传说明

这是已经构建完成的网站，不需要安装软件，也不需要运行命令。

1. 解压 ZIP。
2. 在 GitHub 新建一个 **Public（公开）** 仓库。
3. 进入仓库，点击 **Add file → Upload files**。
4. 把解压后的 `index.html`、`assets`、`.nojekyll` 和本说明文件全部拖进去。
5. 点击 **Commit changes**。
6. 打开 **Settings → Pages**。
7. Source 选择 **Deploy from a branch**。
8. Branch 选择 `main`，文件夹选择 `/(root)`，点击 **Save**。
9. 等待几分钟后刷新 Pages 页面，即可看到公开网址。

注意：不要直接上传 ZIP 文件，必须先解压。

绑定 `.site` 域名时，在 **Settings → Pages → Custom domain** 填写完整域名，然后根据 GitHub 提示去腾讯云添加 DNS 记录。
