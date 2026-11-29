个人定制版：基于用户上传的方案一原始 index(3).html 修改。
保留原项目代码中的 Three.js 场景、TREE / SCATTER / FOCUS 状态机、MediaPipe 手势识别、手势平滑与防抖、Bloom 后期效果、照片上传功能。
修改内容：
1. 将原本的默认 JOYEUX NOEL 占位照片替换为四张已提供的个人照片，默认从 ./photos/photo-1.jpg 至 photo-4.jpg 加载。
2. 添加圣诞音乐按钮，播放 ./media/christmas-music.mp3；因浏览器自动播放限制，需要用户点击播放。
3. 适配手机屏幕的标题与摄像头预览尺寸。
部署：将 index.html、photos/、media/ 一起上传到 GitHub 仓库根目录。不要只上传 HTML，否则照片与音乐路径无法加载。
建议使用 GitHub Pages HTTPS，以便浏览器允许摄像头手势识别。
