# Deployment

## GitHub Pages

The static website is published at https://strzelcu.github.io/pogromcy-awarii/ from `strzelcu/pogromcy-awarii`, branch `main`.

Under **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**. The workflow in `.github/workflows/pages.yml` builds Jekyll with Ruby 3.3, uploads `_site/`, and publishes it to GitHub Pages on every push to `main`. It also supports manual dispatch.

Pull requests run the Jekyll build for validation without publishing. Publication is restricted to `main`.

The production URL configuration in `_config.yml` is:

```yaml
url: https://strzelcu.github.io
baseurl: /pogromcy-awarii
```

Keep images, stylesheets, scripts, and navigation links based on Jekyll's `relative_url` filter so they resolve beneath the project path. Canonical and Open Graph URLs use `absolute_url`.

This publication uses the GitHub Pages address directly. No custom domain, Node.js runtime, database, or Vercel deployment is needed.

## Verify publication

After the workflow succeeds, check the homepage, logo, slideshow, gallery, navigation, contact form, and canonical URL at the address above. The contact form prepares an email in the visitor's mail application; it does not submit data to a backend.

## Rollback

Revert the relevant source commit and let the Pages workflow rebuild. Keep the repository name and configured base path in sync.
