# Dual-Attention Dual-Arm Assembly — project page

这是一个无需构建、无外部字体或前端依赖的 GitHub Pages 静态网站。移动端可直接阅读。

## 发布到 GitHub Pages

1. 在自己的 GitHub 账号创建公开仓库，例如 `dual-arm-assembly`。
2. 将此文件夹的内容上传到仓库根目录，包括 `assets/`；不要再套一层文件夹。
3. 打开仓库 **Settings → Pages**。
4. Source 选择 **Deploy from a branch**；Branch 选择 **main**，目录选择 **/(root)**，然后 Save。
5. 等待 Pages 构建成功，使用 GitHub 返回的网址。只有该网址实际可访问后再生成海报二维码。

典型网址：`https://你的用户名.github.io/dual-arm-assembly/`。

## 内容与维护

- `index.html`：页面正文、作者、结果和 BibTeX。
- `style.css`：响应式样式。
- `script.js`：复制引用功能，剪贴板不可用时自动选中引用文本。
- `assets/paper.pdf`：用户提供的原始作者稿，未改动。
- `assets/architecture.png`、`assets/assembly.jpg`：从论文渲染裁切的架构图和实机实验图。
- `.nojekyll`：以普通静态文件方式发布。

未提供实验视频或代码链接，因此页面没有设置无效的视频或代码按钮。后续可在资源区添加真实链接。

引用条目目前按 `@misc` / Author manuscript 处理，未编造 DOI、页码、正式出版信息。正式出版后请更新为正式引文。

实机结果：圆柱 9/10 vs 4/10；六边形 8/10 vs 4/10；不规则 5/10 vs 5/10。没有把特定匹配配置下的仿真 100% 结果泛化到所有测试。

请依论文版权协议维护公开稿件版本；本站未为论文或图片另行授予开源许可。
