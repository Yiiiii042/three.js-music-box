# 唱片机 · Three.js 三维交互网页

这是一个可以直接部署到 **GitHub Pages** 的纯静态网站。无需 Node.js、无需 `npm install`、无需构建命令、无需 VS Code 插件或后端服务器。

> 重要：请把本文件夹**里面的内容**放到仓库根目录，让 `index.html`、`model/`、`three/` 等处于同一层，不要再套一层文件夹。

## 部署到 GitHub Pages

### 方式一：用 Git 推送（推荐）

1. 在 GitHub 新建一个仓库，例如 `record-player`（免费账户请选择 Public；不要勾选添加 README、.gitignore 或 License）。
2. 在本文件夹打开终端，执行：

   ```bash
   git init -b main
   git add .
   git commit -m "Deploy record player website"
   git remote add origin https://github.com/你的GitHub用户名/你的仓库名.git
   git push -u origin main
   ```

3. 打开仓库的 **Settings → Pages → Build and deployment**：
   - **Source** 选择 `Deploy from a branch`
   - **Branch** 选择 `main`，目录选择 `/ (root)`
   - 点击 **Save**
4. 等待 1～3 分钟，在 **Actions** 中看到 `pages build and deployment` 成功即可访问：

   `https://你的GitHub用户名.github.io/你的仓库名/`

如果本机默认分支叫 `master`，可以在推送前执行 `git branch -M main`，或者在 Pages 设置里选择实际存在的那个分支。

### 方式二：只在浏览器里上传

1. 在 GitHub 新建一个空仓库。
2. 进入仓库，点击 **Add file → Upload files**。
3. 打开本文件夹，**全选文件夹内的所有文件和子文件夹**，拖进上传区域，保留原来的目录结构。等待上传完成并提交。
4. 按上面第 3、4 步打开 **Settings → Pages**，选择 `main` 分支的 `/ (root)` 目录并保存。

`.nojekyll` 是隐藏文件；如果通过网页上传时看不到它，可以不上传，不影响网站运行。

以后修改代码后，重新提交并推送到 `main` 分支，GitHub Pages 会自动更新。首次部署若暂时 404，请稍等一分钟并刷新页面。

## 本地预览（可选）

部署上线后直接访问上面的 GitHub Pages 网址即可。如果要在自己的电脑上预览源码，请在本文件夹开启一个本地静态服务器，例如：

```bash
python -m http.server 8000
```

然后访问 `http://localhost:8000/`。请通过 `http://` 访问，不要直接双击源文件：原版使用 ES Module，浏览器会拦截 `file://` 下的模块和模型请求。

## 页面功能

- 把 `music/` 中的任意 MP3（或自己的 MP3）拖到页面即可加入播放列表并播放。
- 按空格键播放 / 暂停。
- 右键点击唱片机上的按钮可播放或切换下一首；右键点击立牌可切换其状态。
- 右上角可收起面板、切换模型描边、拖动滑块切换昼夜。
- WASD 移动相机，鼠标拖动旋转视角，Shift + 左键平移。

Three.js r184 及其控制器、加载器已放在 `three/` 内，页面运行不依赖外部 CDN。

## 目录结构

```text
.
├── index.html                 # 页面、样式与全部交互代码
├── day-icon.png / night-icon.png
├── model/                     # OBJ 模型、MTL 材质与 PNG 贴图
├── music/                     # 6 首示例 MP3
├── three/                     # Three.js r184、OrbitControls、OBJ/MTL 加载器
├── .nojekyll                  # 关闭 Jekyll 处理
└── README.md
```
