# 0xleetv Studio Asset Catalog

The full tool catalog for 0xleetv Studio (UI/UX and interaction design). Every repo here is a fork or extracted reference under this account, so any coding agent can pull them by name. Links go to the copies in this catalog.

## Motion and video

1. [HyperFrames](https://github.com/0xleetv/hyperframes): HeyGen's open source HTML to video framework (Apache 2.0). Write the animation as a web page, render frame by frame to MP4 in headless Chrome with FFmpeg. About 450 ready blocks for kinetic type, transitions, captions, charts and 3D. Ships as agent skills in `.agents/skills` and `.claude/skills`.
2. [Remotion](https://github.com/0xleetv/remotion): programmatic video in React. Render React components to real video files.
3. [MotionSites Web Builder skill](https://github.com/0xleetv/claude-skill): agent skill for award level cinematic landing pages. 40 example prompts, a media shelf of cinematic hero videos and transparent 3D cutouts, 55+ technique recipes with working code. Skill code is MIT; example prompts and media remain (c) MotionSites. The packaged skill zip sits at the repo root (`motionsites-web-builder.zip`).
4. [D3 Motion Pro skill](https://github.com/0xleetv/d3-motion-pro): agent skill by Yash (@heyyashd), his free giveaway: physics-driven UI and deterministic motion. Spring presets (follow, settle, soft, lead/trail, pop), concentric radius tokens, tabular numerics, cursor interactions, and a `window.d3Motion.renderAt(t)` hook that exports frame-perfect 60/120 FPS video through d3motion.pro. Ships SKILL.md plus references (design tokens, interactions catalog, motion engine, UI patterns) and a drop-in `d3motion-core.js` runtime. Copied from the author's giveaway page (heyyashd-skills.pages.dev); free, credit @heyyashd when used.
5. [Motion design skill](https://github.com/0xleetv/motion-design-skill): LottieFiles' motion grammar for agents, forked. Timing, curves and how elements follow each other; the rules an agent reads before it animates anything.
6. [Recut skill](https://github.com/0xleetv/recut): Claude video editing skill by Romeo Onchain, forked from his free giveaway (MIT licence). Learns any creator's edit from a reference clip and recuts new footage in that style: cuts, captions and motion scenes, with 13 tools, 4 caption styles, 4 ready-made looks and 4 motion scenes. Claude edits, you direct. Upstream home [recut.lol](https://recut.lol).
7. [Atlas Stripe Motion skill](https://github.com/0xleetv/atlas-stripe-motion): Claude motion skill by Atlas (@atlastwts), his free giveaway via atlasscales.app. The 12.5-second Stripe "Afterhours" concert film as an editable Three.js project: foil tickets fan out, checkout assembles under a real cursor, a payment ripple, 500 seats sweep in, sold-out burst, diagonal band reveal. SKILL.md drives it, references/direction.md carries the craft doctrine (shared position, scale and velocity at every scene handoff, the 1920x1080 grid, subframe sampling on fast moves), assets/mix.wav is the 125 BPM score, scripts/build.py builds one offline HTML film, render.mjs exports MP4. Free, credit @atlastwts when used.
8. [Paper collage film skill](https://github.com/0xleetv/paper-collage-film): Claude Code skill by Ayomide Adeji (@Aygramm_), his free giveaway behind the Claude artifact for his Mona Lisa film “The empty wall” (the giveaway opens on the honor system, no wall in the way). A premium 3D paper-collage explainer engine built on real three.js paper: halftone newsprint cut-outs with scissor borders, torn edges, curl and soft shadows, lens blur, a hand that rips the hero off the wall, a camera that dives through the holes, one-take voice (ElevenLabs or the free Kokoro voice running on your machine), paper sounds and quiet music. The craft rules carry the value: one visual idea per film, one colour hero (black and white newsprint plus one red), three depth layers in every shot, no plain cuts, every spoken word gets its picture on that word. The repo holds the skill (SKILL.md, scripts, references with the full Mona Lisa film code, assets, template) plus his 10-page workflow PDF (all 10 shots, 12 picture prompts, the film-build prompt). His terms: use it for your own films, paid work included; don't resell the skill itself. No upstream repo exists; this is the kit he gave away, credited upstream.
9. [Product Demo](https://github.com/0xleetv/product-demo): launch film generator from Tread Labs (@tread_fi), forked (MIT licence). Copies a web app's REAL screens in Chrome and renders a short launch film (10 to 45 seconds, dark, landscape, 30 fps) with camera moves, captions, sound effects and an end card, driven by three JSON files (capture.json, film.json, brand.json) and ffmpeg. Styles: launch (default), pro-max, signal, pixel-ember. Ships as an agent skill (skills/product-demo/SKILL.md): point a coding agent at the running app and it reads the code and writes the film. Everything runs on your own machine, nothing uploaded. On record: lifts are stills, movement comes from the camera and cuts only, the app's own animations do not move.

## UI components and interaction

10. [React Bits](https://github.com/0xleetv/react-bits): animated, interactive React components.
11. [ReactDrops](https://github.com/0xleetv/reactdrops): WebGL 2 shaders and liquid glass effects.
12. [Uiverse Galaxy](https://github.com/0xleetv/galaxy): community library of 7,000+ CSS and Tailwind components.
13. [ForgeUI](https://github.com/0xleetv/forgeui): copy-in component system for marketing sites, 74 React components on Tailwind v4.
14. [Flowbite](https://github.com/0xleetv/flowbite): open source UI component library and frontend framework.
15. [Perfect Freehand](https://github.com/0xleetv/perfect-freehand): pressure sensitive freehand drawing.
16. [Hover Effect](https://github.com/0xleetv/hover-effect): image distortion and hover animations.
17. [Atropos](https://github.com/0xleetv/atropos): touch friendly 3D parallax hover effects.
18. [Rare UI](https://github.com/0xleetv/rare-ui): rare animated React components on Tailwind and Motion, installed through the shadcn CLI (32 in the registry: AI chat surfaces like streaming response, model picker and inline AI status, plus gooey nav, fluid orb, odometer counter, OTP input and more). License is MIT plus Commons Clause plus a required attribution: any piece that ships a Rare UI component must show a visible credit link to rareui.com, and the components themselves cannot be resold.
19. [affectUI](https://github.com/0xleetv/affectui): UI for AI agents. React components for what agents do (runs, tool calls, traces, handoffs, approvals and context) and for the rest of the app: inputs, menus, charts, screens, illustrations and motion. 75 free items on MIT, React 19, shadcn registry; Pro items on affectui.com are paid and not in the repo. Every item is one .tsx file with its styles inside: no Tailwind, no CSS setup, no animation library. Installs through the shadcn CLI or an MCP server that Claude Code, Cursor and Codex can call, and the repo ships agent skills plus a motion folder alongside. Files are synced from the upstream source each release, so fixes land through issues rather than pull requests.
20. [Motion](https://github.com/0xleetv/motion): the most used animation library for React, forked from motiondivision. Springs, fades, page transitions and buttons that react.
21. [GSAP](https://github.com/0xleetv/GSAP): the JavaScript animation engine, forked from greensock. Animates anything on a page, scroll choreography included.

## 3D and WebGL

22. [City Tour](https://github.com/0xleetv/city-tour): procedurally generated city built with WebGL and three.js.
23. [three.js](https://github.com/0xleetv/three.js): the 3D library of the web, forked from mrdoob. Scenes, lights and cameras, right in the browser.
24. [Google Model Viewer](https://github.com/0xleetv/model-viewer): interactive 3D models on the web and in AR.
25. [Sketchfab Viewer API](https://github.com/0xleetv/viewer-api): embed and drive Sketchfab 3D viewers.

## Maps, typography and print

26. [Terraink](https://github.com/0xleetv/terraink): cartographic poster engine, vector maps with print export.
27. [Coddy Round](https://github.com/0xleetv/coddy-round): Audiowide rounded display typeface.

## Tool directory

28. [NoSignups](https://github.com/0xleetv/NoSignups): directory of 274 open source, in browser tools that need no signup. Categories: development, design and graphics, productivity, media, writing, data, privacy and more.
29. [delphitools](https://github.com/0xleetv/delphitools): privacy-first, local-only web toolkit with 80+ in-browser utilities for digital creatives, UI/UX designers, and frontend developers (0BSD license). Client-side processing with zero server uploads, tracking, or logins. Key studio picks include SVG Optimiser, Palette and Tailwind Shade Generator, Contrast Checker, Font File Explorer, PX to REM Calculator, Image Compressor and Converter, Video to GIF, Video Frame Extractor, and Audio Normaliser. Live suite at [delphi.tools](https://delphi.tools). Detailed studio tool guide in [DELPHI_TOOLS.md](DELPHI_TOOLS.md).

## Agent engine and sound

30. [OpenAI plugins](https://github.com/0xleetv/plugins): the official Codex plugin catalog, forked. Carries the Remotion, HyperFrames, Game Studio and Figma plugins ready for an agent.
31. [OpenAI skills](https://github.com/0xleetv/skills): the official skills repo, forked. The system imagegen skill (backgrounds, textures, transparent cutouts), the curated Hatch Pet mascot skill and the speech voice skill live inside.

Indexed repos (not forked, pull from upstream by name):

* [Codex CLI](https://github.com/openai/codex): the terminal agent that installs and drives everything else in a build.
* [Whisper](https://github.com/openai/whisper): audio transcription with word level timestamps, the caption engine.
* [Shap-E](https://github.com/openai/shap-e): generates 3D objects from text or an image.
* [openai.fm](https://github.com/openai/openai-fm): the code behind OpenAI's voice demo, for testing voices and tones.
* [Apps SDK examples](https://github.com/openai/openai-apps-sdk-examples): example apps that run inside ChatGPT.
* [Sora sample app](https://github.com/openai/openai-sora-sample-app): example app for generating videos through the API.

## Studio pages

* [The Motion Studio page](https://0xleetv.github.io/motion-studio/): the arsenal strung into one agent workflow for motion design, a copy and paste prompt per repo, source repo [motion-studio](https://github.com/0xleetv/motion-studio).

## Study references

Extracted code kept for mechanics and architecture study, not for redeployment.

32. [CityRT](https://github.com/0xleetv/cityrt): extracted client bundle from a live city builder site: canvas simulation loop, touch gesture controls, district registry.
33. [AutoDraw](https://github.com/0xleetv/autodraw): extracted Google AutoDraw assets for drawing suggestion mechanics.
34. [Coddy Focus](https://github.com/0xleetv/coddy-focus): open source website blocker and focus timer; focus mechanics reference.

## Indexed sites (not forked)

* [Sketchfab](https://sketchfab.com): 3D model library and viewer.
* [PNGimg](https://pngimg.com): 100,000+ transparent PNG cutouts.
* [Uilora](https://www.uilora.com): 700+ animated components for web and mobile, installed through its CLI.
* [delphi.tools](https://delphi.tools): privacy-first in-browser toolkit of 80+ media, color, typography, asset, and developer utilities.
* [60fps.design](https://60fps.design): 2,140 motion-design shots from 499 best-in-class apps, filterable by gesture and effect; free interaction and motion reference.
* [Sentrint](https://sentrint.com): security scanner for AI-built apps. Scans a GitHub repo for leaked keys, open database rules, vulnerable dependencies and risky code, explains each finding in plain English, and writes a copy-paste fix prompt for the AI tool that built the app. Free demo scan and free single-file secret scanner; $10 one-time for 6 scans, $22/month for weekly scans. Run one scan before any real deploy.

---

Maintained as the studio's single source for build inputs. Agents and collaborators: pull repos by name from this account.
