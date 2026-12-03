# Lessons learned (from the reference deck)

Content
- A product list is not a story: rebuild around the customer's questions; say why each slide matters to them.
- A feature that needs a platform the customer does not use (e.g. AKS-only) is a note, not a slide. Verify on Learn
  before saying "works with X"; quote the requirement (e.g. OpenTelemetry to Application Insights for external agents).
- Don't put a "real evaluation" result before the demo that produces it; tease it, then call back at the demo stop.
- Two slides on the same concept confuse: one concept slide, then one deep dive per item that brings value.
- When the user removes a slide, also clean its mentions on later slides (Monday board, replays, outro), the notes,
  sources, galleries (renumber clips and footers) and test scripts.
- Tooling/meta information ("drawn with a skill", repo links) has no value for a customer: leave it out.

Look and readability
- Small media is the first complaint: demo player 1000 px, diagram full width, crop forms; run fit.cjs after every change.
- Remove decorative tiles behind icons; use the exact product icon (the wrong Fabric icon was spotted immediately).

Demo player
- Browsers keep Esc in fullscreen: the engine uses Keyboard Lock so Esc closes the zoom/theater first.
- → at the end must leave the demo (tested by check.cjs); theater must be computed against the stage, not the slide.
- If the picture looks off-centre on the presenter machine, check browser zoom (Ctrl+0) before changing code.
- Re-record when an icon is wrong in the app (the video shows it); stops usually land within a second of the previous
  edit, so camera keyframes tied to stops keep working.

Exports
- Collect link rectangles only from visible elements of the active slide (hidden slides overlap the viewport).
- PowerPoint hotspots need a solid fill at 0 % opacity to be clickable; keep them off video areas.

Process
- Use files for scripts rather than shell heredocs (escaping breaks); keep backups before bulk edits.
- Never push customer names, media or internal details to public repos or external services.
