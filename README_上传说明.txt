AI鲜算 GitHub Pages 上传说明

这个文件夹里的所有内容都要上传到 GitHub 仓库根目录。
不要只上传 index.html，也不要上传外层文件夹本身。

推荐仓库名：
ai-fresh-demo

上传步骤：
1. 打开 GitHub，新建一个 Public 仓库，例如 ai-fresh-demo。
2. 进入仓库，点击 Add file -> Upload files。
3. 把本文件夹“AI鲜算_GitHubPages上传包”里面的所有文件和文件夹拖进去：
   - index.html
   - 404.html
   - .nojekyll
   - favicon.svg
   - icons.svg
   - assets 文件夹
   - README_上传说明.txt
4. 点击 Commit changes。
5. 进入仓库 Settings -> Pages。
6. Source 选择 Deploy from a branch。
7. Branch 选择 main，文件夹选择 /root，然后 Save。
8. 等 1-3 分钟，GitHub Pages 会生成网址。

最终访问地址一般是：
https://你的GitHub用户名.github.io/ai-fresh-demo/#/ai-fresh/dashboard

注意：
1. 地址里 #/ai-fresh/dashboard 不能省略。这个 # 是为了适配 GitHub Pages 静态网站路由。
2. 如果仓库名不是 ai-fresh-demo，把网址里的 ai-fresh-demo 换成你的仓库名。
3. 如果页面第一次显示 404 或空白，等一分钟刷新，GitHub Pages 可能还在部署。
