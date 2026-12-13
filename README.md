# lazymanjoe.github.io

My Jekyll blog (Minimal Mistakes theme), hosted on GitHub Pages at https://lazymanjoe.github.io

## Publish it (first time)

1. On GitHub, create a **public** repository named exactly `LazyManJoe.github.io`.
   Leave it empty (no README, no .gitignore).
2. In this folder, run:

   ```bash
   git init
   git add .
   git commit -m "Start blog"
   git branch -M main
   git remote add origin https://github.com/LazyManJoe/LazyManJoe.github.io.git
   git push -u origin main
   ```

3. In the repo, go to **Settings → Pages**. Under "Build and deployment",
   set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. Wait a minute or two, then open https://lazymanjoe.github.io
   (the **Actions** tab shows the build progress).

## Add a new post

Create `_posts/YYYY-MM-DD-my-title.md` with a front-matter header, then:

```bash
git add .
git commit -m "New post"
git push
```

The site rebuilds automatically.

## Preview locally (optional)

Needs Ruby installed.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000

## Theme and logo

- Theme: [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/), set by `remote_theme` in `_config.yml`.
- Change colors with `minimal_mistakes_skin` (default, air, aqua, contrast, dark, dirt, neon, mint, plum, sunrise).
- Logo: `assets/images/lmj-logo.png`. Replace the file (same name) to change it.
- Top menu: `_data/navigation.yml`.
