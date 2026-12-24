# PLAN

## Goal

Maintain Canfly Amalgam as a working Hugo site while preserving the Northendlab theme attribution, MIT license, and existing content where still useful.

## Current baseline

- Hugo starter with the Northendlab theme loaded through Go modules.
- Sample posts, pages, author entries, and tools data are present.
- Legacy Forestry CMS settings remain in `.forestry/`.
- Netlify config builds with `hugo --gc` using Hugo `0.74.3`.

## Next steps

- [ ] Confirm the intended production URL, host, and Hugo version, reconciling the Netlify `0.74.3` pin with Forestry's `0.79.0`/`0.75.1` settings.
- [ ] Replace placeholder metadata, footer copyright, social links, CTA links, and sample content with Canfly-specific material.
- [ ] Review `data/tools.yml` entries and verify referenced images exist under `static/images/`.
- [ ] Decide whether to keep Forestry integration or archive its configuration.
- [ ] Add repository validation (such as a Hugo build check) only if ongoing maintenance justifies it.

## Done criteria

- Site builds with the chosen Hugo version.
- Public pages contain accurate Canfly content and working links.
- Attribution and `LICENSE` remain intact.
- No generated build output is committed.
