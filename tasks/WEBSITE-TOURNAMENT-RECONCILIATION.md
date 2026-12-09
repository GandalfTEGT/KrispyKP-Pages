# MASTER-005 tournament correction review

9 December 2026. Branch `codex/tournament-config-reconciliation` is based on verified Website main `528ab83d2ebec5ab739be3d323032b5a63fa2d6e`. The accepted tournament input is `859c7c1c68c212725ba541b96dcac3e661795baa` and the common ancestor is `f857b21d0a1003fb565b51f89b133a50c91f9732`. This review branch is for owner testing. Integration and publication require separate authority.

## Reconciliation

Compared parsed data against the common ancestor, keeping event and match IDs, checking participant seed alignment and preserving ordered arrays. The comparison identified 68 field changes unique to owner main, 342 unique to the accepted correction, two identical changes and zero conflicting values. The four historical event objects match the accepted correction exactly. All 2026 match records match current main after resolving the accepted canonical names and their aliases to the same people. Scores, notes, slot links and known winners remain as authored. Matches 5, 7, 9 and 10 retain their literal 0–0 values, forfeit notes and recorded winners. Match 18 retains its initial 1–0 bracket advantage and blank winner.

Canonical names are primary and event aliases remain visible as secondary information. Historical match evidence remains in provenance fields, separate from public notes. These fields are omitted from visible output and structured markup. Static source remains downloadable. Oceania 2023 has the accepted six players, 15 round-robin matches and six standings entries. The recorded knockout intent remains in the rules and explanation. Actual qualifiers, knockout play, champion and final placements remain unknown.

Carried across the reviewed renderer, Website contract and validator changes and the five accepted rules PDFs. The accompanying PDF generator uses the reviewed bundled font for historical aliases. The exported configuration still has five events and 125 matches. Current main's unrelated files and owner history stay in the branch ancestry.

## Validation and owner test

- Website standard suite passed 73 checks. Tournament rendering covered five events at 390px and 1440px, checking 250 displayed match records including names, aliases, notes, scores, blank values and provenance omission.
- All 14 Website validator self-test probes passed. The test restored the exact candidate source, and the semantic comparison passed again after restoration.
- Rules PDF verifier passed all five documents across 12 pages. Checked canonical names, Unicode aliases, authored rules and maps, and absence of internal evidence from rendered PDF text.
- Current KKP-Admin Builder `339742a` was used in isolated test storage. The original owner config was restored by hash for the historical encoding test. Fourteen regression groups passed in the main run, including 15 production alias/name/country edit cases, all-event import and round trip, and PDF generation and backup restore. The rendered preview check initially failed to locate its verifier in the isolated working directory. Repeating it with the identical verifier available there passed all ten Builder-served Desktop/Mobile previews. No Admin code, preferences or owner drafts were changed.
- Owner test: run `py -m http.server 8765 --bind 127.0.0.1` from this worktree. Open `/tournaments/?event=td-oceania-championship-2023` and confirm the Round Robin Standings and explanation. Then open `/tournaments/?event=td-invasion-red-alert-2026`, reveal results if needed and check the latest bracket entries and forfeits. Look for canonical names on player cards and historical aliases beneath them. Use the Rules PDF link to check the Oceania explanation.

External historical evidence was not re-adjudicated. Native Builder interaction and the live Website are outside this review.

## Owner review adjustments

The owner requested two name adjustments on review commit `8bf792e`. Both entries for canonical KRISPY now use the in-game name KRISPYKP. Brotherhood of Lag is now JORDS in Home Nations 2023 and Oceania 2023, with the original in-game alias and its recorded casing retained in each event. Updated linked entrants and winners (13 references), one results row and two standings entries. A comparison against `8bf792e` confirms these 20 identity fields are the entire data change. Scores, ranks, stage scope, match links, notes and provenance remain intact. Regenerated only the four rules PDFs that contain those player entries.

The revision passed all 73 standard Website checks, including the desktop and mobile identity test for five events and 250 displayed match records. All five PDFs passed the content verifier. Builder compatibility evidence above belongs to the preceding review commit.
