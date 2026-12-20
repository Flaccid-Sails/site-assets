# The Flaccid Sails artwork

This repository publishes fixed UI artwork at
`https://flaccid-sails.github.io/site-assets/v1/`.
Game artwork belongs to Blizzard Entertainment. The original extraction notes
are retained alongside the artwork.

GitHub Pages must use **GitHub Actions** as its source. Deployment runs only
when versioned artwork, the index, or the deployment workflow changes, or when
manually dispatched. There is no scheduled deployment.

## Updating artwork

Keep published files immutable. Add new artwork at unused paths in the current
version so existing URLs remain cached. Use a new version for replacements
and leave earlier versions available to cached site builds.

The consumable icons in `v1/icons/consumables/` come from the WoW Forever
1.60.1.71542 client. They are lossless WebP exports of the 64px icons from
wow.tools.local. The main site's local preparation step copies them from a
sibling `site-assets` checkout for preview.

Deploy artwork before deploying a site that uses its version. The site selects
the artwork base URL in its check and deployment workflows.
