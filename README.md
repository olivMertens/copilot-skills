# copilot-skills

Reusable, project-agnostic domain skills for **GitHub Copilot in VS Code and CLI**.
Each skill contains YAML frontmatter with discovery triggers, followed by
instructions and an exit checklist. All skills are written in English.

## Installation

Copy the desired directory from `skills/` into your repository's `.github/skills/`.
Copilot loads its `SKILL.md` when a request matches the description. Review the
instructions against your repository's policies before use.

To update an installed skill, import the latest upstream version, reconcile local
changes, and validate the resulting instructions and checklist. Do not overwrite
local customizations blindly.

## Available Skills

### Architecture Diagram Author

[`architecture-diagram-author`](skills/architecture-diagram-author/SKILL.md)
creates and maintains editable **drawio** diagrams with generated, self-contained
**SVG and PNG** outputs.

- Searches across five approved icon sources:
  [MsiconsCollections](https://aka.ms/MsiconsCollections),
  [Microsoft Learn Azure icons](https://learn.microsoft.com/en-us/azure/architecture/icons/),
  [az-icons.com](https://az-icons.com/),
  [Microsoft Learn Power Platform icons](https://learn.microsoft.com/en-us/power-platform/guidance/icons),
  and [DamoBird365/microsoft-cloud-icons](https://github.com/DamoBird365/microsoft-cloud-icons/tree/master).
  Prefers current Microsoft-published assets, verifies provenance and product identity,
  and distinguishes community catalogs from Microsoft publishers. Discovery is not
  limited to a single pack.
- Discovers the current project's paths, labels, identifiers, and renderer instead
  of inheriting assumptions from another repository.
- Requires logical columns, square-cornered shapes, dedicated orthogonal routing
  lanes, readable labels, and checks for crossings and overlaps.
- Uses drawio as the source of truth; requires geometry checks and visual inspection
  of the generated PNG. Reuses the existing export workflow where possible.
- Applies Foundry guidance only to implemented Foundry resources. Synchronizes
  existing documentation and presentation consumers without requiring a deck.

Use for architecture diagrams, technical schematics, drawio updates, routing fixes,
and Microsoft/Azure icon selection.

### Container Engine Compatibility

[`container-engine-compat`](skills/container-engine-compat/SKILL.md)
adapts local workflows **from Docker to Podman and from Podman to Docker**, with
explicit compatibility limits rather than assuming identical behavior.

- Checks engine reachability, versions, connections, platforms, and user preference.
- Preserves build context and checks ignore rules, BuildKit/Buildah features,
  cache syntax, image outputs, multi-platform manifests, and secrets.
- Covers Compose providers, API clients, rootless permissions, SELinux, networking,
  healthchecks, and conditional GPU support.
- Grounds performance recommendations in live official Docker **and** Podman
  documentation; requires measurements and discloses untested engines.
- Includes conditional Azure ACR/azd remote-build guidance, infrastructure quality
  gates, and what-if/saved-plan review. Successful checks do not authorize deployment.
- Preserves existing CI and remote release workflows unless changes are requested.

Use for engine migration, local container failures, build-context differences,
cache optimization, or Azure remote-build compatibility.

### App Demo & Marketing Video

[`app-demo-video`](skills/app-demo-video/SKILL.md) turns a live web app into a
narrated **demo** or **marketing** video with the **Remotion** (React) pipeline —
from just a URL and a short brief.

- Explores and screenshots the running app, writes why/how/value narration,
  generates **Azure TTS** voice-over, and renders with `npx remotion render`.
- Ships runnable assets: parameterized scene components, a transition wrapper, an
  assembly template, and a project-agnostic Azure TTS script (`generate_tts.py`).
- References cover the house visual language and the screenshot capture/crop
  workflow. Discovers the app's real content instead of inventing it.

Use for demo videos, product videos, marketing videos, or feature-tour videos.

### HyperFrames Video

[`hyperframes-video`](skills/hyperframes-video/SKILL.md) creates editable
**HTML/CSS/GSAP videos with HyperFrames**, independently of the Remotion pipeline.

- Plans narrative beats separately from measured musical beats, including audio
  trim offsets and frame-aligned UI reveals.
- Combines real app captures with readable UI highlights, diagrams, code, charts,
  device frames and purposeful transitions.
- Covers narration, licensed music, ducking, captions, multilingual versions and
  separately composed landscape/vertical layouts.
- Includes a reusable brief, CLI/composition reference, visual direction and
  evaluation scenarios. Requires actual render and visual/audio review before
  claiming a finished video; remote processing and publication need authorization.

Copy the entire directory into `.github/skills/hyperframes-video/` in the target
project. It supplies agent instructions, not the HyperFrames runtime; follow its
preflight to discover or install the required tools under your environment policy.

Example: "Use hyperframes-video to create a 45-second French product demo from my
approved UI captures and licensed music. Synchronize major reveals to the beats,
show the workflow as a diagram, and review the storyboard before rendering."

Use for HyperFrames demos, beat-synced product videos, HTML motion graphics, or an
explicit Remotion-to-HyperFrames migration. Existing Remotion skills are unchanged.

### Exec Demo Video

[`exec-demo-video`](skills/exec-demo-video/SKILL.md) produces a short, punchy
**executive** demo/marketing video (~30–60s). A thin exec-focused wrapper that
runs an upfront questionnaire (voice/language, audience, tone, duration, persona)
and reuses the `app-demo-video` pipeline and assets.

- Bundles a questionnaire checklist and a multilingual Azure voice catalog
  (one multilingual voice can cover a FR+EN pair via SSML `<lang>`).

Use for exec/leadership demo videos and short product teasers.

### LinkedIn Post

[`linkedin-post`](skills/linkedin-post/SKILL.md) drafts a punchy, ready-to-paste
LinkedIn post around a video/demo/repo/launch, **in the author's own voice**.

- Runs an intake (language EN or EN+FR, audience, complexity, main messages,
  mandatory links, assets, CTA, hashtags, disclaimers) and researches the
  author's tone (or asks for a sample when LinkedIn blocks fetching).
- Applies reach best-practices (hook, white space, native video, muted captions,
  link placement, length, hashtags) and outputs the copy + a media checklist
  (poster/cover + FR & EN subtitle files).

Use for "write a LinkedIn post", "LinkedIn caption for this video".

### Reveal.js Slide Builder

[`reveal-slide-builder`](skills/reveal-slide-builder/SKILL.md) designs and builds audience-focused
**reveal.js** decks. It covers the narrative arc, animations, fragments, auto-animate, plugins, layouts,
accessibility, offline delivery and PDF export.

- **Guided diagram walkthrough:** explains an architecture or Mermaid flow diagram part by part.
  - Each key press zooms on the components named by the step, dims the rest and animates the active connectors.
  - Failures are shown in red, and evidence screenshots can appear beside the diagram.
  - The last step is a recap of the whole picture.
- **Step-by-step facilitation:** the speaker view shows a script for each step (timing, what to point at,
  what to say, a question for the room, the bridge to the next step).
- Ships a tested, dependency-free script, styles and an example deck. Respects reduced motion and exports to PDF.

Use for "build a reveal.js deck", "walk the room through this architecture step by step",
"facilitation per step".

### Interactive Workshop Deck

[`interactive-workshop-deck`](skills/interactive-workshop-deck/SKILL.md) builds a live, facilitated
**workshop deck in one offline HTML file** and reuses the same design and animations for any topic.

![Simulation slide of the starter](skills/interactive-workshop-deck/assets/preview-simulation.png)

- Dark "control room" design on a fixed 1600×900 stage, with an agenda bar, a timer that warns on
  overruns, staged reveals, facilitator notes (N), fullscreen (F) and a reduced-motion fallback.
- Includes 18 brand-neutral slide patterns:
  - Opening: particle-network title, animated population hook with a live poll.
  - Framing: triad with multi-select, three levels, auto-cycling steps that light up capabilities,
    starable pattern cards.
  - Population map with lenses, including an animated regroup into a duplication cluster.
  - Co-design canvas with suggestions and presets.
  - **Deterministic live simulation**: timeline, chart, KPI tiles, event feed, rules, flying-dot
    pipeline, an alert card where the room picks a decision, and an outcome for each decision.
  - Threshold and decision-loop slides, a vote, a summary and next steps.
  - A "Links & sources" slide: each link carries its context and is copied into the synthesis.
  - Annexes: before/after view with a race timeline, and an architecture slide with flow lenses.
- A **customisation questionnaire** runs before the build:
  - Colours: 5 theme presets or approved hex values.
  - Animation: full, calm or none; fade, slide or zoom transitions; pace; simulation speed.
  - Sound: synthesized Web Audio tones or supplied files, chosen per event, with an M toggle.
  - Links: URL, type, why it matters, where it appears, who can open it.
- Content is kept separate from the engine: `CONFIG`, `CONTENT` and `SIM` objects, plus `SLOT`
  comments. A slide's module skips itself when you delete that slide.
- Each interaction feeds a **Markdown synthesis** that can be copied or downloaded at the end of
  the session.
- The references cover the pattern catalogue, design tokens, how to map a topic onto the
  narrative, how to author the simulation, and how to validate in a headless browser.

Use for "interactive workshop deck", "atelier interactif", "co-design session with polls and a
live simulation", or "reuse this workshop design for another subject".

### Back from Ignite Deck

[`back-from-ignite-deck`](skills/back-from-ignite-deck/SKILL.md) builds a **customer briefing deck after
Ignite (or Build, or any event)**: one animated, offline HTML file, plus a PDF and a PowerPoint export.

![Feature cards with GA / Preview pills](skills/back-from-ignite-deck/assets/preview-cards.jpg)

- Starts with an **intake questionnaire**: customer and audience, what they already run, constraints,
  topic and pillars, duration, language, demo, deliverables. The content adapts; the **UX/UI is locked**,
  so every deck looks and behaves the same.
- **Mandatory research and fact-checking** before any slide. The agent searches with Web IQ (or its
  web search) in the Book of News, product blogs, Tech Community technical blogs, Microsoft Learn and the
  sessions and replays, then logs every search and fact in `research/facts.md`. The build refuses to run
  without this log. Every claim has a GA / Preview status and a public source: a footer on each slide and
  a generated References slide.
- **Real product on screen**: `harvest.py` finds the GIFs and screenshots in a blog post and downloads
  YouTube replay thumbnails; `media.py` converts them (GIF to MP4, readable crops of forms).
- **Recorded demo with stops**: a Playwright recording of a real deployment, then an ffmpeg edit with
  zoom stops and explanations. In the deck the demo auto-pauses at each stop, switches to theater mode
  and lists its chapters with icons.
- **Speaker notes in a fixed format** (key message, three points, transition, details) and a
  two-sentence explainer for newcomers.
- **Readability and checks**: `fit.cjs` fills each slide; `check.cjs` tests overflow, footers, notes,
  galleries, the demo end and page errors, and screenshots every slide.
- **Exports**: a PDF with an enlarged page per zoomable capture, a page per demo stop and clickable
  links; a PPTX with the real videos embedded, link hotspots, hidden zoom slides and speaker notes.
- The kit includes a fictional example deck that builds offline with generated media.

Use for "back from Ignite deck", "présentation retour d'Ignite", "what's new at Ignite for <customer>".

## Structure

```text
skills/
  app-demo-video/
    SKILL.md
    assets/        # Remotion scene components + turnkey project skeleton (Root/index/package.json)
    scripts/       # generate_tts.py (+ clips.example.json)
    references/    # visual-language.md, screenshot-capture.md, animation-and-sound.md
  architecture-diagram-author/
    SKILL.md
    scripts/       # theme_prevaiq.py (applies the prevaiq colour theme to a .drawio)
    references/    # themes.md (default and prevaiq palettes, role styles)
  back-from-ignite-deck/
    SKILL.md       # intake questionnaire, locked UX/UI, workflow, quality gates
    references/    # intake, research-and-facts, storyline-and-notes, slide-patterns, media, demo-video, export, lessons-learned
    kit/           # engine.html + build.py, deck.css, example deck, media/harvest, fit/check, demo record/edit, PDF/PPTX export
  build-presentation/
    SKILL.md
  container-engine-compat/
    SKILL.md
  exec-demo-video/
    SKILL.md
    references/    # questionnaire.md, voice-catalog.md
  hyperframes-video/
    SKILL.md
    assets/        # brief.example.json (planning only, not runtime config)
    references/    # CLI/composition and storyboard/visual direction
    evals/         # workflow and trigger regression scenarios
  interactive-workshop-deck/
    SKILL.md
    assets/        # starter.html (engine + 18 patterns) and preview images
    references/    # slide-patterns.md, adaptation-workflow.md, customization-questionnaire.md
    evals/         # adaptation and brand-neutrality scenarios
  linkedin-post/
    SKILL.md
    references/    # questionnaire.md, linkedin-playbook.md, tone-and-voice.md
  reveal-slide-builder/
    SKILL.md
    assets/        # diagram-walkthrough.js/.css + working example deck
    references/    # diagram-walkthrough.md (step-by-step diagrams and facilitation)
```

## Contributing

Use one directory per skill. Keep frontmatter descriptions precise and rich in
triggers, and instructions concise and actionable. Discover project-specific
configuration rather than embedding private paths, labels, resource IDs, or names.

Check technical claims against authoritative documentation, align the exit checklist
with the instructions, and state validation gaps. Documentation review alone does
not prove that a diagram renders, a container builds, or infrastructure deploys.

## License

[MIT](LICENSE).
