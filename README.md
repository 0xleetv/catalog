# 0xleetv Studio Asset Catalog

The full tool catalog for 0xleetv Studio (UI/UX and interaction design). Every repo here is a fork or extracted reference under this account, so any coding agent can pull them by name. Links go to the copies in this catalog.

## Motion and video

1. [HyperFrames](https://github.com/0xleetv/hyperframes): HeyGen's open source HTML to video framework (Apache 2.0). Write the animation as a web page, render frame by frame to MP4 in headless Chrome with FFmpeg. About 450 ready blocks for kinetic type, transitions, captions, charts and 3D. Ships as agent skills in `.agents/skills` and `.claude/skills`.
2. [Remotion](https://github.com/0xleetv/remotion): programmatic video in React. Render React components to real video files.
3. [MotionSites Web Builder skill](https://github.com/0xleetv/claude-skill): agent skill for award level cinematic landing pages. 40 example prompts, a media shelf of cinematic hero videos and transparent 3D cutouts, 55+ technique recipes with working code. Skill code is MIT; example prompts and media remain (c) MotionSites. The packaged skill zip sits at the repo root (`motionsites-web-builder.zip`).
4. [D3 Motion Pro skill](https://github.com/0xleetv/d3-motion-pro): agent skill by Yash (@heyyashd), his free giveaway: physics-driven UI and deterministic motion. Spring presets (follow, settle, soft, lead/trail, pop), concentric radius tokens, tabular numerics, cursor interactions, and a `window.d3Motion.renderAt(t)` hook that exports frame-perfect 60/120 FPS video through d3motion.pro. Ships SKILL.md plus references (design tokens, interactions catalog, motion engine, UI patterns) and a drop-in `d3motion-core.js` runtime. Copied from the author's giveaway page (heyyashd-skills.pages.dev); free, credit @heyyashd when used.

## UI components and interaction

5. [React Bits](https://github.com/0xleetv/react-bits): animated, interactive React components.
6. [ReactDrops](https://github.com/0xleetv/reactdrops): WebGL 2 shaders and liquid glass effects.
7. [Uiverse Galaxy](https://github.com/0xleetv/galaxy): community library of 7,000+ CSS and Tailwind components.
8. [ForgeUI](https://github.com/0xleetv/forgeui): copy-in component system for marketing sites, 74 React components on Tailwind v4.
9. [Flowbite](https://github.com/0xleetv/flowbite): open source UI component library and frontend framework.
10. [Perfect Freehand](https://github.com/0xleetv/perfect-freehand): pressure sensitive freehand drawing.
11. [Hover Effect](https://github.com/0xleetv/hover-effect): image distortion and hover animations.
12. [Atropos](https://github.com/0xleetv/atropos): touch friendly 3D parallax hover effects.
13. [Rare UI](https://github.com/0xleetv/rare-ui): rare animated React components on Tailwind and Motion, installed through the shadcn CLI (32 in the registry: AI chat surfaces like streaming response, model picker and inline AI status, plus gooey nav, fluid orb, odometer counter, OTP input and more). License is MIT plus Commons Clause plus a required attribution: any piece that ships a Rare UI component must show a visible credit link to rareui.com, and the components themselves cannot be resold.
14. [affectUI](https://github.com/0xleetv/affectui): UI for AI agents. React components for what agents do (runs, tool calls, traces, handoffs, approvals and context) and for the rest of the app: inputs, menus, charts, screens, illustrations and motion. 75 free items on MIT, React 19, shadcn registry; Pro items on affectui.com are paid and not in the repo. Every item is one .tsx file with its styles inside: no Tailwind, no CSS setup, no animation library. Installs through the shadcn CLI or an MCP server that Claude Code, Cursor and Codex can call, and the repo ships agent skills plus a motion folder alongside. Files are synced from the upstream source each release, so fixes land through issues rather than pull requests.

## 3D and WebGL

15. [City Tour](https://github.com/0xleetv/city-tour): procedurally generated city built with WebGL and three.js.
16. [Google Model Viewer](https://github.com/0xleetv/model-viewer): interactive 3D models on the web and in AR.
17. [Sketchfab Viewer API](https://github.com/0xleetv/viewer-api): embed and drive Sketchfab 3D viewers.

## Maps, typography and print

18. [Terraink](https://github.com/0xleetv/terraink): cartographic poster engine, vector maps with print export.
19. [Coddy Round](https://github.com/0xleetv/coddy-round): Audiowide rounded display typeface.

## Tool directory

20. [NoSignups](https://github.com/0xleetv/NoSignups): directory of 274 open source, in browser tools that need no signup. Categories: development, design and graphics, productivity, media, writing, data, privacy and more.
21. [delphitools](https://github.com/0xleetv/delphitools): privacy-first, local-only web toolkit with 80+ in-browser utilities for digital creatives, UI/UX designers, and frontend developers (0BSD license). Client-side processing with zero server uploads, tracking, or logins. Key studio picks include SVG Optimiser, Palette and Tailwind Shade Generator, Contrast Checker, Font File Explorer, PX to REM Calculator, Image Compressor and Converter, Video to GIF, Video Frame Extractor, and Audio Normaliser. Live suite at [delphi.tools](https://delphi.tools). Detailed studio tool guide in [DELPHI_TOOLS.md](DELPHI_TOOLS.md).

## Study references

Extracted code kept for mechanics and architecture study, not for redeployment.

22. [CityRT](https://github.com/0xleetv/cityrt): extracted client bundle from a live city builder site: canvas simulation loop, touch gesture controls, district registry.
23. [AutoDraw](https://github.com/0xleetv/autodraw): extracted Google AutoDraw assets for drawing suggestion mechanics.
24. [Coddy Focus](https://github.com/0xleetv/coddy-focus): open source website blocker and focus timer; focus mechanics reference.

## Indexed sites (not forked)

* [Sketchfab](https://sketchfab.com): 3D model library and viewer.
* [PNGimg](https://pngimg.com): 100,000+ transparent PNG cutouts.
* [Uilora](https://www.uilora.com): 700+ animated components for web and mobile, installed through its CLI.
* [delphi.tools](https://delphi.tools): privacy-first in-browser toolkit of 80+ media, color, typography, asset, and developer utilities.
* [60fps.design](https://60fps.design): 2,140 motion-design shots from 499 best-in-class apps, filterable by gesture and effect; free interaction and motion reference.
* [Sentrint](https://sentrint.com): security scanner for AI-built apps. Scans a GitHub repo for leaked keys, open database rules, vulnerable dependencies and risky code, explains each finding in plain English, and writes a copy-paste fix prompt for the AI tool that built the app. Free demo scan and free single-file secret scanner; $10 one-time for 6 scans, $22/month for weekly scans. Run one scan before any real deploy.

---
Maintained as the studio's single source for build inputs. Agents and collaborators: pull repos by name from this account.
