# DESIGN.md — PES13 Arena Launcher (direction, settled before the UI was built)

**Direction:** "Night match console". A dark navy pitch at night; faint pitch markings (centre circle, halfway line, penalty box) sit behind the UI. The pitch lines are the reason the glass has something to frost.
**Dials:** variance medium · motion low · density medium · rhythm varied (each page has its own composition).

## Decisions and reasons
| Area | Decision | Why |
|---|---|---|
| Glass | Exactly two surfaces: the PLAY panel and the dialog. Everything else is solid or transparent with hairlines. | Anti-Slop dose cap (R-10) plus GPU cost. WPF has no backdrop blur, so glass = pre-blurred background image cropped to the panel + tint + 1px edge + top sheen. No live effect, no DropShadowEffect. |
| Gradient | Only on the PLAY button. | It is the single hierarchy jump on the home screen. |
| Accent | Cyan is for the active step, focus ring, and links. Primary blue is for the main action. | One accent per moment. |
| Home layout | Left: PLAY panel (the decision). Right: a plain status ledger with hairlines. | Not sidebar + stat cards + chart. |
| Patch layout | Left: action. Right: the real six-step pipeline with live state. | The list shows true progress, not decoration. |
| Status dots | Only for real states (ok/warn/bad). Unknown is a hollow ring. A word always sits beside the dot. | Never colour-only; no decorative glow. |
| Motion | 120 ms hover fade, 160 ms page fade. No loops. Off with "Reduce effects". 30 fps cap applies at next launch. | Old GPU, R-19. |
| Type | Vazirmatn Bold embedded; fallback Segoe UI. Hierarchy by size and colour because one weight is shipped. | Brief requires Vazirmatn Bold. |
| RTL | Window `FlowDirection` flips with language. Paths, versions and hashes stay LTR. Icons are symmetric, so none needs mirroring. | Real RTL, not text-only. |
| Radius | 18 glass, 14 PLAY, 10 buttons, 8 segments. | One scale. |
| Disclaimer | Always visible in the footer. | Product must not pose as official. |

## Where Anti-Slop and UI UX Pro Max disagreed
- UI UX Pro Max style lists suggest glass broadly; Anti-Slop caps it at 1–2 elements. Decision: cap at two (hero + dialog). Reason: launcher purpose (one primary action) and Intel HD / GT 720M cost.
- Brand palette is blue/cyan. Anti-Slop warns about blue gradients as a default. Decision: palette comes from the brief (brand identity), gradient limited to PLAY with a written reason above.
