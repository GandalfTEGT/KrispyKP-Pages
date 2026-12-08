# Website visual and usability polish

Branch `codex/website-visual-usability-polish` is based on `c6d13446266e1dcba6c3b758e0dbe3a23ef78a39`. The branch base fast-forwarded through both owner tournament updates, `da88188` and `c6d1344`. Publication requires separate owner authority.

## Changes

- Home puts the Interactive card alongside the existing Site Structure cards. The card reuses the approved SVG and site frame and button styles. Its compact desktop row stacks on small screens. The destination remains `/interactive/`.
- Contact's General Enquiries and Tournament Signup panels now span the shared page container. Before the change, the workspace was capped at 1180px and each form panel measured 580px at 1440px; the adjacent page container measured 1400px. The workspace also extended to the screen edges at 390px. Both outer panels now share the page margins, while the form grid inside each is capped at 540px. Form markup, layout rules within the form grid, endpoints, privacy notices and submission logic stay in place.
- The bottom launcher in current public main is labelled Radar Command. The adjacent dismissal button is independently operable while the launch button is disabled. Dismissal hides the whole launcher, returns focus to main and uses first-party session storage for the current tab. If storage is blocked, dismissal still applies to the current document. The launcher leaves space for Back to top. Existing availability thresholds, launch, focus restoration on exit, and game lifecycle remain in place.

## Compatibility and review

The Home change is outside the editable hero. A read-only projection of the card onto reviewed Website management reference `9bacb70` preserved the field values and mapping fingerprints for all three Home bindings using its actual management parser. Contact markup/runtime, tournament data, Builder export and the tournament contract are unchanged. This check does not approve rebasing or exporting an older Admin snapshot. No management contract update or Admin implementation is required for this task.

Local owner preview: in the task worktree, run `py -m http.server 8765 --bind 127.0.0.1` and open `http://127.0.0.1:8765/`. Visit Home and Contact at desktop and mobile sizes. Use Tab to reach the launcher dismissal or click ×, then visit another page in the same tab. Use a fresh browser session for the launcher reset and a viewport of at least 1200 × 1000 CSS pixels for game availability. Stop the preview with Ctrl+C.

Targeted Chromium checks cover 320, 390, 1024 and 1440px layouts, logo intrinsic ratio and destination, Contact panel boundaries, keyboard focus and dismissal, navigation and back, storage denial, and fresh browser contexts. Contact checks intercept both Formspree POSTs locally, exercise required fields, payload and confirmation, and use an eligible signup fixture in the browser only. Actual email delivery, physical-device and assistive-technology testing remain manual. Small before/after screenshots and local receipts are under the worktree's ignored `.validation/`.

The acceptance browser suite passed all 51 checks, including 40 route/viewport cases and the Radar lifecycle and controls. Its static half flagged missing image dimensions on the new homepage logo. Added intrinsic dimensions matching the holding page and reran the full static checks (57 passed) and focused render and interaction tests. The tournament configuration Git blob matches current main.
