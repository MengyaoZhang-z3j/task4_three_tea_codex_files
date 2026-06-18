# Render 免费部署说明

## 1. 上传到 GitHub

把本文件夹里的所有文件上传到一个新的 GitHub 仓库。

注意：上传时不要只上传 zip，要把文件解压后上传。

## 2. Render 创建 Web Service

进入 Render 官网，选择：

```text
New +  →  Web Service
```

连接你的 GitHub 仓库。

## 3. 填写参数

```text
Name：可以自己取，例如 task4-three-tea-app
Root Directory：留空
Build Command：npm install
Start Command：npm start
```

## 4. 打开网页

部署完成后，Render 会生成一个网址，打开即可使用。

教师端入口在同一个网页顶部，点击“教师端查看”，输入口令：

```text
tea123
```

## 5. 常见问题

如果网页空白：

- 检查 `Root Directory` 是否留空。
- 检查仓库根目录是否有 `package.json` 和 `server.js`。
- 检查 `Start Command` 是否填写为 `npm start`。

如果教师端看不到学生提交：

- 必须使用 Render 部署后生成的网址。
- 如果直接双击 `standalone.html`，教师端只能看到当前电脑浏览器中的记录。

