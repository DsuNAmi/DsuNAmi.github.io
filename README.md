# 个人简历

网站基于 [DevPortfolio](https://github.com/RyanFitzgerald/devportfolio)（MIT 许可证），由 GitHub Pages 发布。

在 `src/config.ts` 中编辑姓名、简介、经历和技能；联系方式留空时不会显示。请只填写愿意公开的信息。

点击网页右下角的“打印 / 保存 PDF”，选择 A4 和“保存为 PDF”即可导出简历。建议关闭浏览器的页眉和页脚；内容较多时可能会超过一页，请在打印预览中检查。

更新并发布：

```sh
npm ci
npm run build
cp -R dist/. .
git add src index.html _astro favicon.svg
git commit -m "Update resume"
git push
```

仓库根目录中的网页和 `_astro` 是构建产物；修改源文件后需要重新构建、提交并推送，网站才会更新。
