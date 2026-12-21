# Chabad of Eastern Michigan website

Static rebuild of emchabad.org with the same content, built for GitHub Pages.

Pages: Home, About us, Services, Holidays & Events, Contact, Partner, Help Israel, Radiate Light.

## Publishing

1. In the repository, go to Settings, then Pages.
2. Under "Build and deployment", choose "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site will be live at the GitHub Pages URL shown there.
4. To use the custom domain, add `www.emchabad.org` under "Custom domain" in the same Pages settings, then point DNS at GitHub Pages (CNAME record for `www` to `<username>.github.io`, and A records for the apex domain to GitHub Pages IPs). Enable "Enforce HTTPS" once the certificate is issued.

## To finish

- Wire the Partner page Donate button to the Zeffy campaign (embed code or link).
- Replace placeholder areas with the original photos (upload them to this repo under `images/`).
- Confirm social links and any alternative giving links (CashApp, Venmo, PayPal, Zelle).
