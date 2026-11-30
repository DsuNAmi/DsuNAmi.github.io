# 个人简历

网站基于 [DevPortfolio](https://github.com/RyanFitzgerald/devportfolio)（MIT 许可证），由 GitHub Pages 发布。

在 `src/config.ts` 中编辑姓名、简介、经历和技能；联系方式留空时不会显示。请只填写愿意公开的信息。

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
