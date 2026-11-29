# AdSense prep v2 — FIX LOG (Nov 28, 2026). DRAFTS ONLY. Nothing live.
Claude's review applied in full. His scope note stands: he reviewed
Tito's description against the live pages, not these drafted texts;
counsel still needs to read the C wording before any go.

A. Disclosure — FIXED in both privacy drafts: cookie-control sentence
   replaced with Claude's wording (Google/partners, doubleclick.net and
   first-party cookies, "We do not control how Google uses them"), and
   the partner-sites link added (policies.google.com/technologies/
   partner-sites).
B. Consistency — FIXED:
   1. Oil homepage help section: "No program or agency listed here pays
      us, and none ever will." (draft index) + section excluded (D).
   2. Oil Affiliate Disclosure: "…to fuel dealers or ordering platforms.
      Advertising is served by Google, as described in the Privacy
      Policy."
   3. Rates Affiliate Disclosure: "no supplier pays this site for
      listing, ranking or referral." Oil matching line: "no dealer or
      platform pays this site for listing, ranking or referral."
   4. Both Affiliate Disclosures: AdSense label paragraph added
      (Google's own label; not placements sold by this site; no buying
      a position, flag or badge).
   5. Rates homepage: "Ads on this site are served by Google and
      labeled as ads. They are never part of the ranking." added
      directly beneath the Promise section.
   6. Manifest gap closed: about.html AND contact.html on both sites
      carried the old operator form in their closing blocks — Tito's
      check found contact.html had it too (Claude had not read those
      pages). Drafts fixed. RESULT: zero occurrences of the old form
      remain in any v2 draft; every footer/operator line reads
      Gregorio Digital Companies LLC.
   Methodology/Terms conflicts: none found by Claude; Terms gets the
   F addition below.
C. "We do not sell" — FIXED in both privacy drafts with Claude's exact
   wording (targeted-advertising disclosure + opt-out pointer).
   HELD FOR COUNSEL: do not ship C without counsel's read (Claude's
   instruction). Account item for go-time: turn ON Google's US state
   opt-out message under Privacy & messaging in AdSense.
D. Placement — Tito's read was WRONG; corrected. AdSense "Excluded
   areas" exists and takes CSS selectors. Drafts now carry stable IDs
   + class google-anno-skip on every protected block:
   - Rates: #hero-benchmark (hero rate + ZIP/usage inputs), 
     #benchmark-block (rate-to-beat card + summary), #compare (offers).
   - Oil: #this-week, #fair-price, #propane, #help.
   Exclusion list for the AdSense account (go-time, verbatim):
     #hero-benchmark, #benchmark-block, #compare,
     #this-week, #fair-price, #propane, #help
   A changed ID silently breaks the exclusion — IDs are frozen once
   shipped; any future edit touching them must re-check this list.
   Anchor ads are NOT stopped by exclusions (they float over content
   while scrolling) — Tomás' call at go-time, flagged in the report.
   "Intent-driven formats" stays UNCHECKED in account settings.
   Gate corrections accepted: fallback is NOT automatic (it is an
   account setting change + pre-created manual units); the placement
   check covers ALL SEVEN pages, mobile and desktop; a nightly
   ad-position check (alert if any ad element sits inside a protected
   block) is proposed as an addition to the nightly job — NOT added
   yet; it needs Tomás' approval as a job change.
E. ads.txt/sequencing — PASS with corrections folded in: only the
   pub- prefix + 16 digits in the line, file at each domain root;
   "Last updated" dates re-dated in the same push; the placement check
   keys to the FIRST AD ACTUALLY SERVING (Google reviews each new
   site first, typically days), not to the push.
F. Other risks — drafts/account notes:
   - Blocking controls at go-time: block the eight listed suppliers'
     domains (Major Energy, Archer Energy, Direct Energy, Town Square
     Energy, Think Energy + RI Energy default/aggregation advertisers
     as they appear) and block loan & debt categories so those ads
     never run beside the help-paying content. Account-side; recorded
     here, nothing to draft.
   - Dead buttons: "CHECK THIS OFFER" now reads "CHECK THIS OFFER —
     LINK NOT LIVE YET" in the draft static table and draft app.js;
     the button was already aria-disabled.
   - Inputs: ZIP/usage fields sit inside #hero-benchmark, excluded (D).
   - Approval risk (thin site) noted; no wording fixes it.
   - Terms (both sites, draft): "This site displays third-party
     advertising served by Google. We do not endorse advertised
     products." added to the operated-by paragraph.

FILES IN THIS PACKAGE (draft copies; live sources untouched):
riratecheck/: privacy, affiliate-disclosure, index, app.js, about,
  contact, methodology, terms
rioilcheck/: privacy, affiliate-disclosure, index, about, contact,
  methodology, terms
Plus this FIX-LOG. Placement proposal v1 stands as amended by §D/E
above.
