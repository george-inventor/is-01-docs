# System Architecture

This diagram shows the main runtime components and integrations for the Excalidraw repository. It captures the user-facing app, the core editor package, CI/CD, localization, monitoring, and container build flows.

```mermaid
flowchart LR
  Browser[Browser / User] -->|loads app| ViteApp[excalidraw-app]
  ViteApp -->|imports| EditorPackage[@excalidraw/excalidraw]
  EditorPackage --> SharedPackages[Shared packages]
  SharedPackages --> Common[@excalidraw/common]
  SharedPackages --> Element[@excalidraw/element]
  SharedPackages --> Math[@excalidraw/math]
  SharedPackages --> Utils[@excalidraw/utils]
  RootRepo[GitHub repository] -->|CI on PRs and pushes| GitHubActions[GitHub Actions]
  GitHubActions -->|validate| ViteApp
  GitHubActions -->|label PRs| SemanticPR[Semantic PR title workflow]
  ViteApp -->|deploy| Vercel[Vercel]
  ViteApp -->|error reporting| Sentry[Sentry]
  RootRepo -->|locale sync| Crowdin[Crowdin]
  ReleaseBranch[release branch] -->|build/publish| DockerHub[DockerHub]
```

### Key things to notice

- The repo is a monorepo combining `excalidraw-app` and reusable packages.
- GitHub Actions validates PRs and pushes to `master`.
- `release` branch is reserved for Docker build and publish flows.
- Sentry captures runtime app errors and Crowdin manages translations.
- Vercel is the deployment target for the public application.
