# Jody Story Bail Bonds LLC — Website

Single-page marketing site for Jody Story Bail Bonds LLC (Potosi, MO), built as static HTML/CSS/JS with local SEO, GEO (structured data for AI answer engines), and AEO (FAQ schema) built in.

## What's in this repo

```
index.html      the entire site (structure, styles, and scripts in one file)
assets/
  logo.jpg          business logo
  storefront.jpg     office window photo (used in the hero)
  jody.jpg           photo of Jody Story (used in the About section)
robots.txt        tells search engines they can crawl the site
sitemap.xml        single-page sitemap for search engines
CNAME             custom domain config for GitHub Pages
.nojekyll          tells GitHub Pages to skip Jekyll processing
```

## Deploy with GitHub Pages

1. **Create a repository** on GitHub (e.g. `jstorybailbonds-site`), public.
2. **Upload these files** to the root of the repo — either drag-and-drop in the GitHub web UI ("Add file" → "Upload files") or via git:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**.
4. Under "Build and deployment," set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. GitHub will publish the site at `https://YOUR-USERNAME.github.io/YOUR-REPO/` within a minute or two.

## Connecting the custom domain (jstorybailbonds.com)

The repo already includes a `CNAME` file pointing to `www.jstorybailbonds.com`, which is what GitHub Pages needs to serve a custom domain. You still need to point the domain's DNS at GitHub:

1. At your domain registrar (GoDaddy, Namecheap, etc.), add these DNS records:
   - **For the `www` subdomain:** a `CNAME` record — host `www`, value `YOUR-USERNAME.github.io`
   - **For the bare domain (`jstorybailbonds.com`):** four `A` records pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
2. Back in **Settings → Pages** on GitHub, enter `www.jstorybailbonds.com` in the custom domain field and save.
3. Once DNS propagates (can take up to a few hours), check **Enforce HTTPS** in the same settings panel so the site serves over `https://`.

## Before you consider it "live"

- [ ] Double check phone number, address, and hours are still accurate
- [ ] Swap the Yelp link in the Reviews section if you'd rather link Google Reviews or Facebook instead
- [ ] Update `sitemap.xml` and the canonical/OG URLs in `index.html` if the final domain differs from `www.jstorybailbonds.com`

## Editing content later

Everything lives in `index.html` — there's no build step or framework. Open it in any text editor, find the section you want to change (it's organized with HTML comments like `<!-- HERO -->`, `<!-- FAQ -->`, `<!-- CONTACT / FOOTER -->`), edit the text, save, and push to GitHub. The site updates automatically within a minute of the push.
