# Conversion-Rate-Store.github.io

The organization's GitHub Pages site. Its only job is to hold the custom domain `cdn-ab.conversionrate.store`, under which the `ab-tests` and `ab-media` repositories are served (`https://cdn-ab.conversionrate.store/<repository>/...`). See README.md.

- Do not change or remove the custom domain or the Pages workflow: every running A/B test loads its script and media through this domain.
- Do not add folders named like another Pages repository of the organization.
- Changes go through a branch and a PR into `main`. A human merges after approval; do not merge or approve PRs yourself, and do not force-push.
- Use English for everything committed here; reply to people in the language they write in.
