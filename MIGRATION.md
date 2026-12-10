# Migration from old Mac (10 Dec 2026)

All branches were already on GitHub. The only local-only work was in **stashes**,
each now pushed as its own branch based on the commit it was stashed from.

| Branch | Stash | Base | What |
|---|---|---|---|
| `migration/stash-store-everything` | "store everything", 26 Sep 2026 | `40f12b8` on `master` | `index.html` and `js/custom.js` rework, gallery/request/review tweaks, CSS, and 7 new event/hero photos |
| `migration/stash-ui-fixes` | "ui-fixes", 24 Oct 2022 | `74ad24f` | Small branding/home styling tweaks to `css/style.css` and `index.html` |

## Not carried over
- Stash "new-images" (on `hide`, 24 Oct 2022): only changed `images/.DS_Store`, no real content.

## Picking it up
```
git clone https://github.com/Pacanor/misfits-cocktails.git && cd misfits-cocktails
git switch migration/stash-store-everything   # the one with real recent work
```
`migration/stash-store-everything` sits directly on current `master`, so it can be merged
or PR'd as-is once reviewed. Note this repo is public, so the photos will be public too.
