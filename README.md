# Pickleball ROI: Finance & Scoring

Static site for [pickleball-roi.com](https://pickleball-roi.com/). Plain HTML and CSS. No build step and no Jekyll.

| Path | Page |
| --- | --- |
| `/` | Landing page |
| `/privacy/` | Privacy policy |
| `/support/` | Support and FAQ |
| `/terms/` | Terms of use |

`CNAME` contains `pickleball-roi.com`. `.nojekyll` tells GitHub Pages to serve the files as they are. Styles, screenshots, icons, and links use root paths (`/styles.css`, `/assets/`, `/privacy/`, `/support/`, `/terms/`), so the site is meant to be hosted at the domain root.

Store badges on the homepage are coming-soon labels until the listings are live. The HTML comment above those badges has the App Store URL for Apple ID `6848994675` and the Google Play URL for package `com.pickleballroi.app`.

Use `https://pickleball-roi.com/privacy/` as the privacy policy URL and `https://pickleball-roi.com/support/` as the support URL in App Store Connect and the Play Console.

## GitHub Pages

1. Push this repository to a public GitHub repository (GitHub Pages on a free user or organization plan serves public repos).
2. In the repo, open **Settings → Pages**. Set the source to the `main` branch and the folder to **`/ (root)`**.
3. The custom domain should read `pickleball-roi.com`, from the `CNAME` file. Leave the file in place. GitHub overwrites a domain that exists only in the settings UI.
4. After DNS resolves, turn on **Enforce HTTPS**.

## GoDaddy DNS

In GoDaddy, open DNS for `pickleball-roi.com`. Remove parking A records, a parked `www` CNAME, and any URL forwarding. Forwarding breaks HTTPS.

Confirm the addresses against [GitHub’s custom-domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) before you save them. As published for GitHub Pages apex domains, add these **A** records on `@`:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

Add a **CNAME** record on `www` pointing at `<github-user>.github.io` (no `https://`). For the account that hosts the other ROI sites, that host is `titlesmachine-commits.github.io`. Use the account that actually owns the Pages site.

GitHub redirects `www` to the apex when the apex is the domain in `CNAME`. Propagation often takes from a few minutes to a few hours. Certificate provisioning starts after the domain points at GitHub.

## Check locally

From this folder:

```sh
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080/`, `/privacy/`, `/support/`, and `/terms/`. Root paths resolve when the server’s document root is this directory.
