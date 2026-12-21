---
name: verify-soul-trip-uk
description: Drive and verify the real soul-trip.uk site: the enquiry form in a browser on a local copy, and the live site against the repo. Use to prove a change to the page works before or after release.
---

# Verify `soul-trip.uk`

## The enquiry form

`.agents/skills/verify-soul-trip-uk/scripts/drive-enquiry.sh [evidence-dir]` serves the repo locally, fills and
submits the form with `fetch` stubbed and Sentry blocked, and requires the success panel and exactly one POST to the
live Formspree form. It needs `agent-browser` (auto-vps has it). The honeypot field `_gotcha` shows the success
panel without a POST, so leave it empty unless you are testing that path.

## The live site

`node scripts/verify-production.mjs --base https://soul-trip.uk/ --verbose` requires the live manifest to equal
this tree's and hashes every served file. CI's `deploy` job runs it after publishing. `CHANGELOG.md` and
`VISION.md` are not fingerprinted.
