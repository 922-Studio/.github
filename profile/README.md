# 922 Studio

Hobby dev studio from Munich: web apps, APIs, games and self-hosted infrastructure.
Most projects are private (home lab, Samhain, Nodewar). The [portfolio](https://gregor.922-studio.com) describes them.

```mermaid
flowchart LR
  subgraph repos["Public repositories"]
    P["Portfolio"]
    S["Studio"]
    B["sweatvalley_bingo"]
  end
  W["workflows<br/>reusable GitHub Actions"]
  R["Self-hosted runner"]
  D["Docker + Traefik"]
  V["Visitors"]
  P -->|"CI/CD"| W
  S -->|"CI/CD"| W
  B -->|"CI/CD"| W
  W --> R --> D --> V
```

## Public repositories

| Repository | What it is |
|---|---|
| [workflows](https://github.com/922-Studio/workflows) | Reusable GitHub Actions workflows: AI-powered versioning, Docker deployment, smoke tests, PR preview environments, MCP server generation |
| [Portfolio](https://github.com/922-Studio/Portfolio) | Personal portfolio of Gregor Krykon, built with Next.js and next-intl (DE/EN) |
| [Studio](https://github.com/922-Studio/Studio) | Landing page of the studio: collaborators, blog, timeline and projects |
| [sweatvalley_bingo](https://github.com/922-Studio/sweatvalley_bingo) | Real-time multiplayer bingo web app with WebSockets |

## How we work

CI/CD runs through shared GitHub Actions workflows. Services run in Docker behind Traefik on our own servers, and infrastructure changes go through Git.

[studio.922-studio.com](https://studio.922-studio.com)
