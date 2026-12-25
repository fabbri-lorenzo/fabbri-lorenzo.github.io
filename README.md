# fabbri-lorenzo.github.io

My personal website. It's a single plain HTML page with no build step: GitHub Pages serves the files as they are.

```
index.html          all the content
style.css           layout and colours (light and dark)
favicon.svg         the small icon in the browser tab
images/profile.jpg  portrait at the top
images/photo-*.jpg  photos in "Outside work"
files/CV.pdf        CV linked from the page
.nojekyll           tells GitHub not to run Jekyll on these files
```

## Publishing it the first time

1. On GitHub, create a new **public** repository named exactly `fabbri-lorenzo.github.io`. Don't add a README, licence or .gitignore.
2. In a terminal, from this folder:

   ```bash
   git init
   git add .
   git commit -m "First version of the website"
   git branch -M main
   git remote add origin https://github.com/fabbri-lorenzo/fabbri-lorenzo.github.io.git
   git push -u origin main
   ```

3. On GitHub, go to the repository's **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, then click Save. For a `username.github.io` repository this is often already set.
4. After a minute or two the site is live at <https://fabbri-lorenzo.github.io>.

## Updating it

Edit `index.html`, check it by opening the file in your browser, then:

```bash
git add .
git commit -m "Add talk at ..."
git push
```

The live site updates within a minute or two.

Every list on the page (research, projects, CV, schools) uses the same block: the date on the left, the text on the right.

```html
<div class="entry">
  <p class="when">2027</p>
  <div class="text">
    <h4>Title</h4>
    <p class="meta">Grey line under the title</p>
    <p>Optional description.</p>
  </div>
</div>
```

- **New paper or talk:** under "Papers & talks" there are commented-out templates. Delete the "Nothing here yet" line and paste the template in its place, outside the comment.
- **New school or conference:** copy the "Summer School on Dynamical Systems" block.
- **New project:** copy the SpontaneousScalarizationEMG block in "Projects".
- **Website preview:** the NSTherm entry shows a live, scaled-down view of its website (the `site-preview` block). It always shows the current version of that page, so there's nothing to update. To preview another site, copy that block into the project's entry and change both addresses in it.
- **New CV:** compile it, copy the PDF over `files/CV.pdf` (keep the same name) and push.
- **ORCID / arXiv / INSPIRE / Scholar:** there are commented-out links in the list under the bio. Uncomment them once you have the profiles.
- **Photos:** replace the files in `images/` keeping the same names. The portrait is shown at 4:5 and the "Outside work" photos at 3:4 (portrait orientation); other shapes are cropped to fit. Around 600–800 px wide is plenty.
- Remember to change "Last updated" in the footer.

## Light and dark theme

The page follows the visitor's system setting. The moon/sun button in the top bar switches it, and the browser remembers the choice. The colours for both themes are at the top of `style.css`.

## Custom domain (optional, later)

Buy a domain (e.g. `lorenzofabbri.com`, about €10–15/year), then in **Settings → Pages → Custom domain** enter it and follow GitHub's instructions for the DNS records. Tick "Enforce HTTPS" once it becomes available.
