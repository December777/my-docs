# 开源软件开发课程文档

本项目是《开源软件开发》实验七的实践项目，使用 MkDocs + Material 主题把 Markdown 文档构建成静态网站，并通过 GitHub Actions 自动部署到 GitHub Pages。

- 源文件分支：main（docs/*.md、mkdocs.yml、.github/workflows/deploy.yml）
- 部署分支：gh-pages（由工作流自动生成，不要手工修改）
- 网站地址：https://December777.github.io/my-docs/

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve      # 打开 http://127.0.0.1:8000 预览
mkdocs build      # 生成 site 目录
```
