# 替换作品图片

原图仍放在这里，保留原来的文件名：`01.jpg`、`02.jpg`、`03.png`……`10.png`。

网页读取 `optimized` 文件夹中的轻量 WebP 图片。替换原图后，在项目根目录运行：

```sh
npm install
npm run optimize:images
```

脚本会生成桌面图、手机图、缩略图和开场预览。上传网站时，一并上传 `optimized` 文件夹和 `assets/card-images.js`。不需要手动修改生成的文件，也不会覆盖原图。
