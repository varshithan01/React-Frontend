<div align="center">

![React Frontend cover](docs/images/react-frontend-cover.svg)

### A tiny stage for big interface energy.

**An interactive React playground for motion, layout, and visual components.**

[Meet the pages](#the-pages) · [Start the playground](#run-locally) · [Explore the component flow](#how-the-playground-works)

</div>

This repository packages a Vite + React app inside [`project.zip`](project.zip). The app is a visual frontend prototype—not a connected review-analysis product.

## The pages

![React Frontend component flow](docs/images/react-frontend-component-flow.svg)

| View | What is in the current UI |
| --- | --- |
| **Home** | Animated “Fake Review Detector” heading, dome gallery, component carousel, scrolling text, and navigation dock. |
| **About** | A motion-led layout with a stepper and cards describing a proposed hybrid detection concept. |
| **Analysis** | A review text area and mode/action controls shown as a design prototype. |

The menu and dock switch between views using React state. The Analysis form is not wired to a classifier or API; entering text and pressing its button does not run a prediction.

## How the playground works

The extracted app uses **Vite** to serve the React entry point in development and bundle the site for production. `App.tsx` owns the active page and composes reusable visual components from `src/components/`. Tailwind CSS handles utility styling, while motion and interaction libraries provide animation and gesture effects.

The repository archive contains the app's `package.json` and `package-lock.json`. The project source is not unpacked at the repository root.

## Run locally

Install Node.js and npm, then extract the app and install the exact dependency versions from its lockfile.

### Windows PowerShell

```powershell
Expand-Archive -LiteralPath .\project.zip -DestinationPath .\react-frontend-app
Set-Location .\react-frontend-app
npm ci
npm run dev
```

### macOS / Linux

```bash
mkdir react-frontend-app
unzip project.zip -d react-frontend-app
cd react-frontend-app
npm ci
npm run dev
```

Open the local URL printed by Vite (usually [http://localhost:5173](http://localhost:5173)).

### Available scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Creates the optimized production bundle in `dist/`. |
| `npm run preview` | Serves the production bundle locally for review. |

Run commands from the extracted folder, not the repository root.

## Component palette

The app combines small, focused pieces into a full-screen experience:

- **Backdrop and pointer:** `ShapeGrid`, `SplashCursor`
- **Type and transitions:** `Shuffle`, `BlurText`, `ScrollVelocity`
- **Showcase layouts:** `DomeGallery`, `Carousel`, `CardSwap`
- **Navigation and guided steps:** `Dock`, `Stepper`
- **Review-themed sample chart:** `AnimatedGraph`

The chart data is defined in the frontend source. It is a visual sample, not a live feed, analytics service, or validated fake-review metric.

## Project map

```text
React-Frontend/
├── README.md
├── docs/
│   └── images/              # Original README illustrations
└── project.zip              # Vite app and npm lockfile
    ├── package.json
    ├── index.html
    └── src/
        ├── App.tsx           # Page navigation and component composition
        ├── index.css         # Global styles and Tailwind entry
        └── components/       # UI, animation, and visual components
```

## Stack

**React 18 · TypeScript · Vite · Tailwind CSS · Framer Motion · GSAP**

The app also uses small focused packages for icons, gestures, counters, and component-specific visualizations. The exact dependency list lives in the archived `package.json`.

## Ideas for the next iteration

1. Connect the Analysis view to a documented review-scoring API.
2. Give each mode a working input flow and meaningful validation.
3. Replace placeholder graph values with attributed, timestamped data.
4. Add responsive and keyboard-accessible states for the menu and dock.
5. Add browser tests for navigation and the completed analysis flow.

## Keep the demo honest

Until a real detection service and evaluated data source are integrated, call this a **frontend prototype**. Do not describe the UI, graph, or sample counts as proof that reviews were actually analyzed.
