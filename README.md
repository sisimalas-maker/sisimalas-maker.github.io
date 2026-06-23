# ausetrecords.com

Auset Records website — hosted on GitHub Pages.

## Setup (one time)

1. In this repo on GitHub, go to **Settings → Pages**
2. Under "Branch", select `main` and `/ (root)`, click Save
3. Your site will be live at `https://sisimalas-maker.github.io`

## Connect your domain (ausetrecords.com)

Log into Wix domain settings and update DNS records:

**Add 4 x A records** (Host: `@`):
```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

**Add 1 x CNAME record**:
- Host: `www`
- Value: `sisimalas-maker.github.io`

After saving, go back to GitHub → Settings → Pages and enter `ausetrecords.com` as your custom domain. Check "Enforce HTTPS".

DNS changes take up to 24 hours but usually under 1 hour.

## Files

- `index.html` — Home
- `artists.html` — Artist pages (Isis Salam, olee, Chinese Flash Mob)
- `music.html` — Music + discography
- `press.html` — Press, sync credits, editorial, festivals
- `contact.html` — Booking + contact
- `style.css` — Shared styles
- `isis_salam_epk.html` — Isis Salam EPK (copy from outputs)
- `CNAME` — Custom domain config
