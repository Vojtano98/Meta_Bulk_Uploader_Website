# Deploying the Meta Bulk Uploader static site (GitHub Pages)

This folder (`/docs`) contains a self-contained static website: homepage, Privacy
Policy, Terms of Service and a contact page. It has no build step — plain HTML and
CSS with relative links, so it works from a GitHub Pages sub-path out of the box.

---

## 1. Operator details (already filled in)

The operator name, contact e-mail (`metabulkuploader@gmail.com`) and governing law
(Laws of the Czech Republic) are already filled in across `contact.html`,
`privacy.html` and `terms.html`. If any of them change later, update those three
files (the e-mail appears both as visible text and in `mailto:` links).

## 2. Check the site locally

No server is required — open the files directly:

```bash
open docs/index.html          # macOS
```

Or serve the folder (nicer relative-path behaviour, no installs needed):

```bash
python3 -m http.server 8080 --directory docs
# then open http://localhost:8080
```

Click through all four pages and both footer/menu link sets.

## 3. Commit only the /docs folder

```bash
git add docs
git commit -m "Add static site for GitHub Pages (privacy, terms, contact)"
```

`git add docs` stages nothing outside this folder, so the application itself is untouched.

## 4. Push to your GitHub repository

```bash
git push origin main
```

## 5. Enable GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Set **Branch** to `main` and **Folder** to `/docs`.
5. Click **Save**. The first deploy takes a minute or two.

## 6. Find your site URL

After the deploy finishes, **Settings → Pages** shows the URL at the top, in the form:

```
https://<github-username>.github.io/<repository-name>/
```

For example: `https://Vojtano98.github.io/Meta_Bulk_Uploader/`

## 7. URLs for the Meta Developer Console

In [developers.facebook.com](https://developers.facebook.com) → your app →
**Settings → Basic**, enter:

- **Privacy Policy URL:**
  `https://<github-username>.github.io/<repository-name>/privacy.html`
- **Terms of Service URL:**
  `https://<github-username>.github.io/<repository-name>/terms.html`

Save the changes. (These fields are required before an app can be switched to Live mode.)

## 8. Verify public availability

The pages must be reachable **without any login** — Meta's checker visits them anonymously:

1. Open both URLs in a **private/incognito window** (or a browser where you are not
   logged in to GitHub) and confirm they load.
2. Note: if the repository is **private**, GitHub Pages is only available publicly on
   paid plans that allow Pages for private repos — on the Free plan, either make the
   repository public, or host these files in a separate public repository.
3. Optional command-line check (should print `200`):

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://<github-username>.github.io/<repository-name>/privacy.html
```
