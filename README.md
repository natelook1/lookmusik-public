# LookMusik (deploy repo)

Built front ends for LookMusik, a self-hosted family music library with a
separate kids player and parents dashboard. This repo holds build output only:
pushing here triggers the Cloudflare Pages deploy. The source, the backend and
the Swarm stack live in a private repo.

| Folder | What it is |
|---|---|
| `kids_ui/dist` | Kids player: simple controls, volume limits, password-protected exit |
| `parents_ui/dist` | Parents dashboard: library management and kids-mode settings |

Both are React apps built with Vite and also wrapped as an Android app. They
talk to a backend that runs on my own Docker Swarm cluster and streams from a
self-hosted music library.
