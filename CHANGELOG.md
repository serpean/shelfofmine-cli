# Changelog

## 0.2.1

- Document `https://www.shelfofmine.com` in the README and in the `login` prompt example.
- Publish to npm from GitHub Actions with trusted publishing (OIDC) and provenance. The repository does not store an npm token.

## 0.2.0

- Rename the CLI to `shelfofmine`. The `bookself` command and the `BOOKSELF_URL` / `BOOKSELF_TOKEN` variables still work. If `~/.config/shelfofmine/` does not exist, the CLI reads the previous config in `~/.config/bookself/`.

## 0.1.0

- First public release, published as `bookself`: library commands, export, and a stdio MCP bridge.
