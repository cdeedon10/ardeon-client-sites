# Ardeon client sites

One folder per website-only client, under `sites/<client-name>/`.

Each folder is its own Netlify project, with:

- Base directory: `sites/<client-name>`
- Publish directory: `sites/<client-name>` (same folder; no build command)
- Production branch: `main`

A change in one client's folder only redeploys that client's site. Netlify skips builds for projects whose folder did not change.

`sites/test-client` is a fake business used to test the setup. It is marked noindex.

This repository is public. Never put passwords, keys or client private info here.

Each client folder has a small `netlify.toml` that says "publish this folder". Copy it from `sites/test-client` when you add a client.
