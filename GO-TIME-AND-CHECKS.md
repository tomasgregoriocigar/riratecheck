# Go-time settings + ad-position check proposal (Tomás, Nov 29, 2026)

## AD FORMAT SETTINGS (his ruling, recorded)
- In-page ads: ON (only format).
- Anchor ads: OFF.
- Full-screen vignette ads: OFF.
- Intent-driven formats: OFF (unchecked).
- Excluded areas (CSS selectors, from FIX-LOG §D):
  #hero-benchmark, #benchmark-block, #compare,
  #this-week, #fair-price, #propane, #help
- US state opt-out message (Privacy & messaging): ON.
- Blocking controls: listed suppliers' domains blocked; loan and
  debt categories blocked.

## AD-POSITION CHECK — PROPOSAL ONLY (not created)
Stays OUT of the nightly job (his ruling). Proposed as a SEPARATE
WEEKLY job, created only when the first ad actually serves:
- Weekly, ~9:00 AM ET, delivers to the Utility chat.
- Loads all 7 pages on both sites, desktop + mobile viewports.
- FAILS LOUD if any ad element (ins.adsbygoogle or Google-served
  iframe) renders inside any protected block (the selector list
  above) or inside the offers tables / benchmark figures.
- On a clean week: one line, "ad positions clean". On a violation:
  screenshots + the page and block named, at the top of the report.
- Starts: the week the first ad serves (after Google's site review).
  Ends: when Tomás says.
