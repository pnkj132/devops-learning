# GitHub setup for this repo

## 1. Enable GitHub Container Registry (GHCR)

Packages (GHCR) is usually enabled automatically for the repo.

- Go to: **Repo → Settings → General**
- Scroll to **Features** and ensure **Packages** is enabled (checkbox).
- Or: **Repo → Settings → Actions → General** and confirm no restrictions block workflow access.

Publishing to `ghcr.io` from this repo will use **GITHUB_TOKEN** in Actions (no PAT needed for that).

---

## 2. Personal access token (PAT) — only if needed

Create a PAT only if you need to push/pull GHCR images **from your local machine** or from outside GitHub Actions.

1. **GitHub → Settings → Developer settings → Personal access tokens**
   - [Fine-grained tokens](https://github.com/settings/tokens?type=beta) or **Tokens (classic)**.
2. Create a new token with:
   - **Permissions:** `write:packages`, `read:packages`
   - (If classic: also include `repo` if the package is linked to a private repo.)
3. Use the token when logging in from the CLI:
   ```bash
   echo $TOKEN | docker login ghcr.io -u USERNAME --password-stdin
   ```

**Note:** GitHub Actions in this repo can publish to GHCR using the built-in `GITHUB_TOKEN` (no PAT required). Only create a PAT for local or external access.
