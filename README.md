# 任务四：三茶统筹互动学习网页

这是一个可交给 CODEX 继续修改的网页项目，包含学生端和教师端。

## 功能

- 学生端：
  - 第1题：拖拽分类，茶文化 / 茶产业 / 茶科技。
  - 第1题评分：每拉对 1 个得 1 分，共 7 分。
  - 第2题：学生自己选择方案，并填写“这样做有利于”“但还要注意”。
  - 第2题评分：第1空 2 分，第2空 4 分，第3空 4 分，第4空 3 分，共 13 分。
  - 总分：20 分。

- 教师端：
  - 同一网页顶部切换到“教师端查看”。
  - 教师口令：`tea123`。
  - 可查看提交人数、平均分、正确率、共性问题、学生提交明细。
  - 可清空提交记录。

## 本地运行

```bash
npm install
npm start
```

然后打开：

```text
http://localhost:3000
```

## 文件结构

```text
package.json
server.js
README.md
CODEX_PROMPT.md
DEPLOY_RENDER_FREE.md
data/submissions.json
public/index.html
public/standalone.html
```

## 说明

- `public/index.html`：正式运行版，支持后端保存提交记录。
- `public/standalone.html`：单文件静态预览版，可直接双击打开，但教师端只能查看本机浏览器记录。
- `server.js`：Node/Express 后端，用于保存学生提交记录。
- `data/submissions.json`：学生提交数据文件。

