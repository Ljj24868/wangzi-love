# 3D 手势互动圣诞树

## 发布到 GitHub Pages
1. 解压 `christmas-tree-site.zip`。
2. 登录 GitHub，创建一个 **Public** 仓库，例如 `christmas-tree`。
3. 进入仓库，选择 **Add file → Upload files**。
4. 上传本文件夹中的 `index.html` 和 `README.md`（不要上传 zip 本身）。
5. 点击 **Commit changes**。
6. 进入 **Settings → Pages**。
7. 在 **Build and deployment** 中选择 **Deploy from a branch**。
8. Branch 选 `main`，目录选 `/(root)`，点击 **Save**。
9. 等待发布完成，在 Pages 页面点击 **Visit site**。

网页会加载 Three.js 和 MediaPipe CDN，因此访问时需要联网。摄像头手势功能要求 HTTPS（GitHub Pages 默认提供 HTTPS）并由访问者主动授权。手机端也可以使用底部按钮，不开摄像头也能体验。
