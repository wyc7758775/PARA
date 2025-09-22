---
category:
  - ""
  - slow-burn
smallClass:
  - 综合技能
createTime: 2025-08-08
是否完成: false
---


# 将Github作为自己的个人博客

## 创建代码仓库
## Github配置
## [[VitePress]]配置

## Action中构建错误解决版本

该部署任务失败的主要原因有两个：

1. 远程分支 gh-pages 不存在，工作流尝试创建该分支时失败。
2. 工作流推送到 gh-pages 分支时出现权限错误：“Permission to wyc7758775/yoran.github.io.git denied to github-actions[bot].”（HTTP 403）。

**解决方案：**

### 1. 授权 GitHub Actions 写入权限

- 进入你的仓库设置：Settings > Actions > General > Workflow permissions。
- 勾选 "Read and write permissions"（读写权限）。
- 在 "Allow GitHub Actions to create and approve pull requests" 下，勾选 "Allow"。

### 2. 使用推荐的 Token 进行部署

如果你的工作流使用的是 `GITHUB_TOKEN`，必须确保它有写入权限。在你的 `.github/workflows/deploy.yml` 文件中，部署步骤应如下：

```yaml
- name: Deploy to GitHub Pages
  uses: peaceiris/actions-gh-pages@v3
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: ./public
```

如果需要使用 Personal Access Token（PAT），请在 GitHub 上新建一个具有 `repo` 权限的 Token，并将其添加到仓库 Secrets（如 `GH_PAT`），然后这样使用：

```yaml
with:
  personal_token: ${{ secrets.GH_PAT }}
```

### 3. 手动创建 gh-pages 分支（如需要）

由于远程分支 `gh-pages` 不存在，可以手动创建：

- 本地运行：
  ```bash
  git checkout --orphan gh-pages
  git rm -rf .
  git commit --allow-empty -m "Initialize gh-pages branch"
  git push origin gh-pages
  ```

或者在设置好权限后重新运行工作流，deploy action 会自动创建分支。

---

**修复总结：**
- 给 GitHub Actions 设置写入权限。
- 工作流中使用正确的 Token。
- 手动创建 gh-pages 分支，或授权后让 action 自动创建。

如果需要帮助修改 workflow 文件，请提供文件内容，或查阅此部署 job 定义：[.github/workflows/deploy.yml (ref: b01425a8)](https://github.com/wyc7758775/yoran.github.io/blob/b01425a88a7215d5287058d0476e80e84ea0b093/.github/workflows/deploy.yml)。
