<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

# Slide heading rule

No slide heading, in pptx or html, may have more than 3 words. This covers every slide title, section heading and metrics heading in every deck, proposal, pitch, report or site with slides. Count words after removing ** markers and punctuation. Put figures in the body, not the heading. Check every heading before you commit or publish. (Edward Wicks, 2 November 2026.) If a heading genuinely needs more than 3 words, ask Edward before using it. In an unattended run, use a 3 word heading and add a Decision item on the Approvals page with the longer wording for Edward to approve.

# Customer executive review

Before any document, deck or site is shown to Edward, run the c-level-review skill in .claude/skills/c-level-review: review it as the customer's finance, technology, marketing, legal, sales, procurement and service quality executives and as Edward himself through the virtual-edward agent in .claude/agents (added 11 December 2026), fix what can be fixed, and attach the panel verdict. (Edward Wicks, 10 December 2026.) From 1 January 2027, fix nothing because of the review: list the panel recommendations and ask Edward which to implement (Edward Wicks, 11 December 2026).

# MVNO revenue example

Every new MVNO proposal deck and document must include a worked example of the revenue an MVNO can earn. This applies to proposals started from 11 December 2026. Existing proposals stay as they are. (Edward Wicks, 11 December 2026.) Use these figures exactly:
- 25,000 subscribers paying R500 a month bring in R12.5m a month.
- Over 12 months, that is R150m.
- R500 excludes VAT. (Edward Wicks, 11 December 2026.)
- Show how many subscribers the MVNO needs to cover the monthly minimum fee. The MVNO covers the fee from its net income per subscriber, which is R500 less the wholesale cost per subscriber. Divide the minimum fee in the proposal by that net income and round up. Take the wholesale cost per subscriber from the proposal's own price card. If the proposal has no wholesale cost per subscriber, show the formula, invent no figure, and add a Decision item on the Approvals page for Edward. Say this covers the MVNE minimum fee only, not the MVNO's other operating costs. (Edward Wicks, 11 December 2026.)

Label it as an illustration. State that R500 is the monthly price the subscriber pays, excluding VAT, and that the base is held at 25,000 for all 12 months. State that the figures are revenue before network, MVNE and operating costs. Never present them as profit. Use a heading of 3 words or fewer, such as "Revenue at scale".

# Presenting on Teams

Every site with slides must present well on a shared Teams window. This applies to every deck, proposal, pitch, report or site with slides built from 14 December 2026. (Edward Wicks, 14 December 2026.)
- Give the site a visible Present button and a P key. Present hides the site's top bar and footer so the slide fills the browser window. Esc or P leaves present mode.
- Present must never call the browser fullscreen API. On a Mac, browser fullscreen moves the window to its own Space, and a Teams window share then shows a black stage with the slide shrunk into one corner.
- F may still toggle true fullscreen for a presenter who shares the whole screen. Label it as such.
- Fixed-canvas slides keep one layout at every window width. Dense slides are split, never shrunk.
- Before you deploy, check every slide in present mode at 1366 by 657 and 1280 by 600 windows. Every slide must fit with nothing cut off and scale to at least 0.8.
- The reference build is mvne-exco-report/week50/src/components/sections/SlideDeck.tsx.
