# Deploying to GitHub Pages

Slinky Stairs is a static single-file game, so GitHub Pages serves it directly
from the repository — no build step.

- **Live site:** https://aaaryapraneet.github.io/slinky-game/
- **Source:** `main` branch, root folder (`/`), via the legacy Pages builder.
- **Repo visibility:** public (GitHub Pages on a private repo requires a paid
  plan such as GitHub Pro).

## How it updates

Any push to `main` republishes the site automatically (usually within a few
minutes). To ship a new version, follow the version workflow in `README.md`:

```bash
git switch main
git merge <your-branch>
git tag -a v2.0 -m "v2.0 - what changed"
git push origin main v2.0
gh release create v2.0 --title "v2.0 - ..." --notes "..."
```

## Re-creating or changing the Pages setup

```bash
# check the current Pages configuration
gh api repos/aaaryapraneet/slinky-game/pages

# (re)enable Pages from the main branch root
gh api -X POST repos/aaaryapraneet/slinky-game/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

To publish from a different branch or folder, change the Pages source in the
repo's **Settings → Pages** (or with the API call above).

## Custom domain (optional)

In **Settings → Pages → Custom domain**, add your domain and create a CNAME
record pointing it at `aaaryapraneet.github.io`. GitHub also offers
`https://aaaryapraneet.github.io/slinky-game/` as the default address.
