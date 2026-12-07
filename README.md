# Block7 DFIR Blog

Source for https://block-7.github.io, built with Jekyll and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme and deployed by GitHub Actions.

## First-time publish

1. Install Git: `winget install --id Git.Git -e`. Optionally install the GitHub CLI too: `winget install --id GitHub.cli -e`.
2. On GitHub, create a **public** repository named exactly **`block-7.github.io`** (it must match the username). Leave it empty, with no README.
3. In the repository, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. From this folder, run:

   ```powershell
   git init -b main
   git add .
   git commit -m "Initial blog"
   git remote add origin https://github.com/block-7/block-7.github.io.git
   git push -u origin main
   ```

5. Watch the **Actions** tab. When the run finishes, the site is live at https://block-7.github.io.

## Writing a new writeup

1. Copy `_templates/dfir-writeup-template.md` to `_posts/YYYY-MM-DD-short-title.md`.
2. Fill in the front matter and sections.
3. Put screenshots in `assets/img/posts/<short-title>/`.
4. Commit and push. The site rebuilds automatically.

Notes:

- A post dated in the future (UTC) is not published until that date.
- Drafts can go in `_drafts/`. They are not published.
- Never commit evidence files. Common formats are already in `.gitignore`.

## Customizing

Edit `_config.yml` for:

- `avatar`: add an image, for example `assets/img/avatar.png`
- `social.email` and `social.links`
- `theme_mode`: `dark`, `light`, or empty to follow the system
- `comments.provider`: giscus, utterances, or disqus

## Local preview (optional)

This requires Ruby. Install it with `winget install RubyInstallerTeam.RubyWithDevKit.3.3`, then run:

```powershell
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000.
