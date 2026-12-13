# kalana-jayalath.github.io

Personal homepage of Kalana Jayalath, published with GitHub Pages at
**https://kalana-jayalath.github.io**.

It is a plain static site: HTML and CSS only, no build step and no dependencies.

## Publish it

1. On GitHub, signed in as `kalana-jayalath`, create a **public** repository named exactly
   `kalana-jayalath.github.io`.
2. Upload everything in this folder to it, including the hidden `.nojekyll` file
   (or push it with git: `git init`, `git add .`, `git commit -m "First version"`,
   `git branch -M main`, `git remote add origin https://github.com/kalana-jayalath/kalana-jayalath.github.io.git`,
   `git push -u origin main`).
3. In the repository, open **Settings > Pages**. Under *Build and deployment*, choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at https://kalana-jayalath.github.io.

## Structure

```
index.html                 Home: short bio + news timeline
projects/index.html        Projects list
projects/ear-eeg/          Ear-EEG project write-up
about/index.html           Contact
404.html                   Not-found page
assets/css/style.css       All styling
assets/fonts/              Lora and Open Sans (self-hosted)
assets/img/                Profile photo (me.jpg), cover image, favicon, project figures
```

## Common edits

- **Add a news item:** in `index.html`, copy one `<article class="post">` block inside
  `<div class="timeline">`, paste it at the top (newest first) and edit the text.
- **Change the profile photo:** replace `assets/img/me.jpg` with another square photo
  (around 400 x 400 px). It is shown as a circle in the navbar.
- **Change the cover image:** replace `assets/img/cover.jpg` (a wide crop, around 2000 x 600 px)
  and edit the small caption (`<span class="img-caption">`) in `index.html`.
- **Add a project:** copy the `<article class="project-card">` block in `projects/index.html`,
  and create a new folder under `projects/` based on `projects/ear-eeg/index.html`.

## Credits

Fonts: Lora and Open Sans, both under the SIL Open Font License. Project figures are from the
team's final-year project presentation.
