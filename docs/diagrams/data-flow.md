# Data Flow

This sequence diagram traces a typical user session from the browser through the app and package layers, including how runtime issues and build validation are handled.

```mermaid
sequenceDiagram
  participant User as Browser
  participant Vite as Vite Dev Server
  participant App as excalidraw-app
  participant Package as @excalidraw/excalidraw
  participant Shared as Shared packages
  participant Sentry as Sentry
  User->>Vite: Request local app
  Vite->>App: Serve app bundle
  App->>Package: Load editor component
  Package->>Shared: Use utilities and math libs
  App->>User: Render the editor UI
  App->>Sentry: Report runtime error
  Note over App,Package: Development validation
  App->>GitHubActions: Trigger CI on push or PR
  GitHubActions->>App: Run tests and lint
```

### Key things to notice

- Local development begins in the browser and goes through Vite to the app code.
- The app imports the core editor package and shared library packages.
- Runtime errors are sent to Sentry.
- CI validation is a separate path triggered by GitHub pushes and pull requests.
