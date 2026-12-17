# Demo site

This repo is a Charles Elena client demo. Pushes are published automatically, usually within a minute:

| Branch | Published at |
|---|---|
| `main` | `https://<repo-name>.ce-share.link/` (the live site the client sees) |
| any other branch | `https://<repo-name>--<branch>.ce-share.link/` (a preview, same password) |

In the preview address the branch name is lowercased and anything other than letters and numbers
becomes a single hyphen: branch `Ronnie/Hero tweaks` -> `<repo-name>--ronnie-hero-tweaks`.
Deleting a branch removes its preview.

## Working together (follow this unless told otherwise)

Several people may work on this repo at once, so:

1. Before starting, `git pull` so you have everyone's latest work.
2. Work on a branch, not on `main`: `git switch -c <short-name>` (e.g. `hero-section`), or keep
   using the branch you're already on. Only commit to `main` if the user explicitly asks to
   publish straight to the live site.
3. Commit small, clear steps and push the branch. Then tell the user the preview address above,
   and that the Actions tab shows when "Deploy demo" has finished.
4. When the user is happy, open a pull request into `main` (`gh pr create --fill`, or on GitHub).
   Merging it updates the live site. After merging, delete the branch to remove its preview.
5. If git reports a merge conflict, don't discard anyone else's changes: show the user what
   conflicts and resolve it together.

## How to build here

- Plain HTML, CSS and JavaScript in the repo root is the default. `index.html` is the home page.
- Page links: `about.html`, or a folder with `about/index.html` (reachable at `/about/`).
- Use relative paths for assets (`images/hero.jpg`, not `/Users/...` or absolute local paths).
- A build tool is fine too: if `package.json` has a `build` script, the deploy runs it and publishes `dist/` (or `build/` / `out/`).
- No server-side code runs here (no PHP, no Node server). Everything must work as static files.
- Don't edit `.github/workflows/deploy.yml` or `ce-demo.json`; the demo platform manages them.

## Saving data

Only if `ce-demo.json` contains a `"data"` section (the demo was created with "Database required").
Include `ce-data.js` and use it instead of Supabase, Firebase or localStorage for shared data:

```html
<script src="ce-data.js"></script>
<script>
  // Records are JSON objects grouped into collections (created on first write).
  const entry = await CEData.create("entries", { name: "Sam", score: 42 }); // -> { id, createdAt, updatedAt, ...fields }
  const { items, total } = await CEData.list("entries", { limit: 20, order: "desc", filter: { status: "new" } });
  await CEData.update("entries", entry.id, { score: 50 }); // merge fields
  await CEData.remove("entries", entry.id);
</script>
```

- Collection names: letters, numbers, `-` and `_`.
- Branch previews use the same database as the live site, so data created while testing a
  preview shows up on the live site too. Clean up test records, or test with clearly named ones.
- `data.type` in `ce-demo.json` says which database this demo uses:
  - `"dynamodb"` (the default): always on and fast. Lists read the whole collection, so keep each
    collection to a few thousand records and use `limit`/`filter` rather than loading everything.
  - `"aurora"` (or no `type`): Postgres that pauses when idle. The first request after a pause can
    take 15-30 seconds; `ce-data.js` retries automatically.
  Either way, show a loading state while data loads.
- The API key is visible to anyone viewing the page, so this is for demos only: never store real
  personal or sensitive data.

If `ce-demo.json` has no `"data"` section, this demo has no database. Ask for one to be added in
the CE Demos admin rather than adding another service.
