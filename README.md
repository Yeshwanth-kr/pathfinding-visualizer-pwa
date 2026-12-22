# Pathfinding Visualizer PWA (Visual Search)

An interactive **Progressive Web App (PWA)** for visualizing and comparing pathfinding algorithms on a customizable 2D grid. Built with **Vite 8**, Vanilla JavaScript, and a neumorphic UI, paired with a production-ready Docker and GitHub Actions DevOps pipeline.

**Live Demo:** <https://visualize.yeshwanth.net>

![Visual Search — Pathfinding Algorithm Visualizer](public/og-preview.png)

## Features

* **7 Search Algorithms:** Compare **Informed** and **Uninformed** graph traversal strategies in real time:
  * **Informed Search:** A\* Search, IDA\* (Iterative Deepening A\*), Greedy Best-First Search
  * **Uninformed Search:** Uniform Cost (Dijkstra's), Breadth-First Search (BFS), Depth-First Search (DFS), Iterative Deepening Search
* **Interactive Grid:** Draw walls with click-and-drag or `Shift` + hover, toggle between **Start** and **Goal** nodes, and adjust **Grid Size** ($10 \times 10$ to $50 \times 50$) and **Speed** dynamically.
* **Weighted Heuristic Control:** Adjust the heuristic weight ($f = g + w \cdot h$) for informed search algorithms.
* **Neumorphic Dark/Light Theme:** Built-in theme toggle for comfortable viewing in any environment.
* **Progressive Web App (PWA):** Powered by `vite-plugin-pwa` with a web manifest and icons for installable, offline-ready usage.
* **SEO & Agent Ready:** Includes Open Graph/Twitter Card previews, JSON-LD structured data, `robots.txt`, `sitemap.xml`, `llms.txt`, and an ARD v0.91 manifest (`/.well-known/ard.json`).

## Tech Stack

* **Core:** HTML5, CSS3 (Neumorphic UI), Vanilla JavaScript (ES6+)
* **Selection Library:** `@viselect/vanilla`
* **Build System:** Vite (`v8.x`) & `vite-plugin-pwa`
* **Code Quality:** ESLint (`v10.x`, Flat Config System with `--max-warnings 0`)
* **Containerization:** Docker & Docker Compose
* **CI/CD & Security:** GitHub Actions, Trivy, Dependabot, Lighthouse CI
* **Hosting:** Vercel (`https://visualize.yeshwanth.net`)

## Project Structure

```text
├── .github/
│   ├── workflows/
│   │   ├── dependabot-auto-merge.yml   # Auto-merge verified Dependabot PRs
│   │   ├── devops.yml                  # DevOps validation & deployment workflow
│   │   └── pipeline.yml                # CI lint, build, and security pipeline
│   └── dependabot.yml                  # Automated npm, Docker & Actions updates
├── docs/
│   └── TechnicalSpecs.md               # Technical specifications
├── public/
│   ├── .well-known/
│   │   └── ard.json                    # Agentic Resource Discovery (ARD v0.91) manifest
│   ├── apple-touch-icon.png            # iOS home screen icon (180x180)
│   ├── favicon.ico                     # Multi-resolution favicon (16/32/48px)
│   ├── favicon-96x96.png               # High-resolution PNG favicon
│   ├── llms.txt                        # Machine-readable summary for AI agents
│   ├── og-preview.png                  # Social preview banner (1200x630)
│   ├── robots.txt                      # Crawler directives
│   ├── site.webmanifest                # Web app manifest
│   ├── sitemap.xml                     # XML sitemap for search engine indexing
│   ├── web-app-manifest-192x192.png    # PWA icon (192x192)
│   └── web-app-manifest-512x512.png    # PWA icon (512x512)
├── src/
│   ├── algorithms.js                   # Pathfinding algorithm implementations
│   ├── board.js                        # Grid state and rendering logic
│   ├── cell.js                         # Cell model
│   ├── colors.js                       # Visualization color palette
│   └── utility.js                      # Helper utilities
├── stylesheets/
│   ├── neumorphic.css                  # Neumorphic UI components and theme styles
│   └── style.css                       # Core layout and grid styles
├── index.html                          # Entry HTML with SEO, OG, and JSON-LD metadata
├── main.js                             # Application bootstrap and event wiring
├── vite.config.js                      # Vite & PWA plugin configuration
├── eslint.config.js                    # ESLint v10 flat configuration
├── package.json                        # Dependencies and scripts (Node >=22)
├── vercel.json                         # Vercel routing and security headers
├── Dockerfile                          # Multi-stage production container build
├── docker-compose.yml                  # Local container runner
├── .dockerignore                       # Docker build context exclusions
├── LICENSE                             # MIT License
└── README.md                           # Project documentation
```

## Algorithmic Performance

* **Search Optimality:** Compare shortest paths guaranteed by Uniform Cost / A\* against greedy heuristic exploration.
* **Exploration Density:** Visually observe visited nodes ($O(V + E)$) to understand how the heuristic $h(n)$ guides the search.
* **Deterministic Builds:** Environment-locked dependencies via `package-lock.json` and Node.js `>=22.0.0`.

## Local Development

### Prerequisites

* **Node.js** `>= 22.0.0`
* **npm**

### Option 1: Run with Vite

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Yeshwanth-kr/pathfinding-visualizer-pwa.git
   cd pathfinding-visualizer-pwa
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the development server:**

   ```bash
   npm run dev
   ```

4. **Quality checks & production build:**

   ```bash
   npm run lint
   npm run build
   npm run preview
   ```

### Option 2: Run with Docker Compose

Test the production container locally on port `8080`:

```bash
docker compose up --build -d
```

Then visit <http://localhost:8080>. To stop and remove the container:

```bash
docker compose down
```

## Deployment & CI/CD

Hosted on **Vercel** at <https://visualize.yeshwanth.net>.

Git-based auto-deployments are disabled in `vercel.json` so deployments are controlled strictly through **GitHub Actions** on pushes to `main`:

* **Quality Gate:** Runs ESLint v10 (`--max-warnings 0`) and verifies the Vite production build.
* **Security Scanning:** Audits containerized builds with **Trivy** and keeps dependencies current via **Dependabot**.
* **Performance Auditing:** Checks live builds with **Lighthouse CI**.

## License

Distributed under the MIT License. See `LICENSE` for more information.

## Author

**V Yeshwanth Krishna**  
Portfolio: <https://yeshwanth.net>  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)