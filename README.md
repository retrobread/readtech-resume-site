# readtech.ca

Plain HTML and CSS, no build step. Edit `index.html` and push; GitHub Pages serves it.

- Add a project: copy one `<a class="card">` block in the "Things I've built" section.
- `CNAME` tells GitHub Pages the site lives at readtech.ca.
- `home/` sends the old Google Sites address (readtech.ca/home) to the new page.

## Hosting (GitHub Pages, free)
1. Push this folder to a public GitHub repo, then Settings > Pages > Deploy from branch `main`, folder `/`.
2. Custom domain: `readtech.ca`, then tick Enforce HTTPS once the certificate is ready.

## DNS at GoDaddy (only the website records change; keep MX/email records)
- `@` A records: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `www` CNAME: `retrobread.github.io`
- Remove the old Google Sites records for `@`/`www` (and the custom URL in Google Sites).
