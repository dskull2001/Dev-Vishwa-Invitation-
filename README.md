# Dev & Vishwa wedding invitations

Six single-file invitation pages, published with GitHub Pages.

| Page | Path |
|---|---|
| Bride's side, all functions | `/vishwa-and-dev/` |
| Bride's side, Sangeet & Raas Garba | `/vishwa-and-dev/sangeet/` |
| Bride's side, Wedding | `/vishwa-and-dev/wedding/` |
| Groom's side, all functions | `/dev-and-vishwa/` |
| Groom's side, Sangeet & Raas Garba | `/dev-and-vishwa/sangeet/` |
| Groom's side, Wedding | `/dev-and-vishwa/wedding/` |

## Publish
1. Create a new GitHub repository and push this folder to the `main` branch.
2. In the repository go to Settings, then Pages, and set Source to "GitHub Actions".
3. After the workflow finishes, the site is at `https://<username>.github.io/<repo-name>/`.
4. Optional: add a custom domain under Settings, then Pages, then Custom domain.

Note: GitHub Pages on a free account needs a public repository, so the invitation details will be publicly visible. Use Netlify or Cloudflare Pages if you want the repository private.

Each page is self-contained (images and music are embedded), so editing means replacing the `index.html` file.
