# Coeus — Infrastructure Intelligence Website

**React frontend · Drone inspection concept · Static web application**

Coeus presents a drone-based electrical infrastructure monitoring and talent solutions concept. The public repository implements the website and its user interface; it does not establish that the advertised AI, drone, IoT or SAP systems are implemented.

## Browser checks

[Open the Coeus site](https://coeus-weld.vercel.app/). Visit `/#/careers`, reload, then navigate to `/#/talent-solutions`. Compare a first visit with a second visit to check the loading screen.

The Node 24 production build succeeded. ESLint reported 73 errors and five warnings. Resolve those findings before treating lint as a release gate.

## Frontend architecture

```mermaid
flowchart TD
 A[Vite application] --> B[React App]
 B --> C[First visit check]
 C --> D[Loading screen]
 C --> E[HashRouter]
 D --> E
 E --> F[Home and solutions]
 E --> G[Careers]
 E --> H[Talent solutions]
 F --> I[Local assets and animated components]
 G --> I
 H --> I
```

| Component | Responsibility |
| --- | --- |
| src/App.jsx | Routing and first-visit loading state |
| src/Header.jsx | Shared navigation |
| src/WebsiteComponents.jsx | Pages, Canvas effects, cursor, carousels and UI interactions |
| src/assets | Local images and video |
| package.json | Dependencies and build scripts |
| DESIGN_IMPROVEMENTS.md | Proposed UI and accessibility enhancements |

## Stack

React 19, Vite, React Router, Tailwind CSS, Framer Motion and Lucide React. The manifest also includes react-globe.gl; a dependency alone does not establish its active use.

## Development

```bash
git clone https://github.com/Lokeshkanna7/Coeus.git
cd Coeus
npm ci
npm run dev
npm run lint
npm run build
npm run preview
```

The manifest includes a GitHub Pages deployment script. Review its target before running it.

## Design decisions and limitations

Hash-based routing is suitable for a static host. The first-visit flag is stored in localStorage; failure to access storage falls back to skipping the loader. Animated components and local media create the visual presentation.

This is documentation of the public frontend only, not an assessment of any separate private backend. Accessibility and browser behavior still require review. See [design improvement notes](DESIGN_IMPROVEMENTS.md) for proposed enhancements.

[Lokesh Kanna Rajaram](https://github.com/Lokeshkanna7) · [LinkedIn](https://www.linkedin.com/in/lokeshkannarajaram/) · [Portfolio](https://lokeshkanna7.github.io/Lokesh-kanna-rajaram/)
