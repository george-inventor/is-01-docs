# Developer Workflow

This flowchart shows the typical path from picking up work to merging and deployment. It highlights PR review, CI checks, and release branch behavior.

```mermaid
flowchart TD
  Ticket[Start from ticket / issue] --> Branch[Create branch from master]
  Branch --> Code[Write code in app or package]
  Code --> Test[Run local tests]
  Test --> PR[Open Pull Request]
  PR --> Review[Request review]
  Review --> CI[GitHub Actions validate PR]
  CI --> Merge[Merge to master]
  Merge --> Deploy[Deploy via Vercel or release flow]
  Deploy --> Monitor[Monitor Sentry / production]
```

### Key things to notice

- Work starts from `master` and goes through a PR.
- Local testing is expected before opening a PR.
- GitHub Actions are the gatekeeper for PR validation.
- Deployment happens after merge and is monitored in production.
