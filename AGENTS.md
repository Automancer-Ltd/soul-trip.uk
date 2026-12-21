# soul-trip.uk

[`VISION.md`](VISION.md) comes first in this repository. [`SPEC.md`](SPEC.md) is the site contract,
[`GLOSSARY.md`](GLOSSARY.md) the vocabulary, [`.github/RELEASING.md`](.github/RELEASING.md) the release notes, and
[`docs/adr/0001-gated-pages-workflow-and-deterministic-manifest.md`](docs/adr/0001-gated-pages-workflow-and-deterministic-manifest.md)
the gated deploy.

## Production

- This is a client's live public site, https://soul-trip.uk/. Do not change visible wording, design, palette or
  imagery in `index.html`, `assets/css/styles.css`, `assets/js/main.js` or `images/**` unless Waseem explicitly
  asks for it.
- A merge to `main` is the deploy: `.github/workflows/check.yml` checks, publishes Pages and verifies production.
  A red run means production does not serve the merged tree.
- The enquiry form reaches a real person at the company. Never submit the live form in a test.

## Commands

```bash
./scripts/check                      # the gate CI runs
node scripts/generate-manifest.mjs   # after `git add` of any served-file change
node scripts/journey.mjs --out DIR   # browser journey; needs PLAYWRIGHT_CORE_DIR (playwright-core) and CHROME_PATH
node scripts/verify-production.mjs --base https://soul-trip.uk/   # live site serves exactly this tree
.agents/skills/verify-soul-trip-uk/scripts/drive-enquiry.sh   # enquiry form on a local copy, nothing sent
```

Errors and uptime: `obs errors soul-trip` and `obs uptime soul-trip`.
