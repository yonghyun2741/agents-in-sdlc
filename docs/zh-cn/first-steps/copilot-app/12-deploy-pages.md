---
title: "课程 12 - 使用 GitHub Pages部署网站"
description: "使用 GitHub Copilot app配置 Pages工作流，审查拉取请求，并验证上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages部署，让 Space Quiz拥有公开访问地址。Copilot可以准备工作流并指导部署，但审查修改和确认网站上线仍由你负责。

在本课程中，你将：

- 请 Copilot配置 GitHub Pages部署；
- 合并前审查工作流和拉取请求；
- 跟踪部署并验证发布的网站。

## 场景

Space Quiz已经位于 GitHub仓库中，但访问者仍需要简单的体验入口。使用 GitHub Pages发布单文件网站后，无需服务器或运行时依赖即可通过公开 URL访问。

## 请 Copilot准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送以下提示前，请审查批准设置和目标仓库。如果启用了 **Approve all**，可能不会再出现独立确认提示。

在 `space-quiz`的 Copilot app会话中发送：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只有仓库尚无 README时才添加 README。
2. 审查拉取请求中的工作流构建和部署步骤、触发器及权限。
3. 确信工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求必要修改并审查更新后的差异。授权合并前，等待必需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示授权代理合并已审查的拉取请求、修改仓库 Pages设置并发布网站。完成审查并确认仓库和拉取请求后再发送。批准设置可能允许这些操作无需另行确认。

将 `<PR_NUMBER>`替换为已审查的拉取请求编号，然后发送：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：合并的 Space Quiz拉取请求；成功运行的 GitHub Actions Deploy website工作流，其中包括 Build website、Upload artifact和 Deploy to Pages步骤；以及访问者可打开的上线 Space Quiz](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions部署运行，直到成功。
2. 打开报告的 URL并确认 Space Quiz已加载。

如果代理无法启用 Pages或合并拉取请求，请按照其提供的具体说明操作。部署成功且网站可加载前，不要将任务视为完成。

## 总结和后续步骤

现在可通过公开网址访问你的 Space Quiz，并已亲自验证部署，而不是只依赖代理报告。继续学习[课程 13：审查和后续步骤][next-lesson]。

[next-lesson]: ../13-review/
