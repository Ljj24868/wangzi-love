方案一风格的个人定制版（基于其公开 README 所描述的 TREE / SCATTER / FOCUS 交互模式重新实现）
文件：
- index.html：Three.js 3D 粒子树、交互与动画
- photos/photo-1.jpg ... photo-4.jpg：用户提供的四张照片
- media/christmas-music.mp3：用户提供的音乐

交互：
- TREE：粒子聚合成圣诞树
- SCATTER：粒子散开，照片分布在树周围
- FOCUS：聚焦当前照片
- 鼠标拖动旋转、滚轮缩放
- 点击照片查看大图
- ← / → 切换聚焦照片
- 1 / 2 / 3 切换 TREE / SCATTER / FOCUS
- H 隐藏/显示标题与控制区
- 音乐需用户点击播放（浏览器自动播放限制）

部署：
将 index.html、photos/、media/ 上传到 GitHub 仓库根目录。GitHub Pages 选择 main 分支 / (root)。
注意：Three.js 通过 jsDelivr CDN 加载，需要联网。此版本没有启用摄像头手势权限。
源项目：https://github.com/TpppT/merry-christmas-tree
