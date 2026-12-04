# McCarthy Lab website

A single-page lab website in plain HTML. No build tools or Jekyll needed. It works on GitHub Pages as it is.

## Put it online (about 10 minutes)

1. **Choose the web address.** GitHub Pages gives you `https://<name>.github.io/`.
   - Lab-branded URL (recommended): create a free GitHub **organisation** called e.g. `mccarthylab`. The site will be at `https://mccarthylab.github.io/`, and you can add lab members as collaborators later.
   - Or use your personal account. The site will be at `https://<your-username>.github.io/`.
2. **Create a repository** in that account named exactly `<name>.github.io` (e.g. `mccarthylab.github.io`). Make it Public.
3. **Upload the files.** On the repo page, click *Add file → Upload files*, drag in `index.html` (and the `images` folder if you add photos), then *Commit changes*.
4. **Turn on Pages.** Go to *Settings → Pages*. Under *Build and deployment*, set Source to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then click Save.
5. After a minute or two the site is live at `https://<name>.github.io/`. Then ask the Blizard web team to add that link to your QMUL profile.

## Editing

All content is in `index.html`. You can edit it directly on GitHub (open the file, click the pencil icon, then *Commit changes*). The site updates within about a minute.

Each section is marked with a comment like `<!-- ============ PEOPLE ============ -->`.

- **Add a paper:** in PUBLICATIONS, copy one `<li> … </li>` line to the top of the list and change the year, link, title, authors and journal.
- **Add news:** in NEWS, copy one `<li>` line to the top.
- **Add a person:** in PEOPLE, copy an `<article class="person">` block.
- **Add a photo:** upload it to an `images` folder (square, about 400 × 400 px, .jpg). Then replace `<div class="ph" aria-hidden="true">NM</div>` with `<img src="images/neil.jpg" alt="Neil McCarthy">`.

## Custom domain (optional)

To use a domain such as `mccarthylab.org`, add it under *Settings → Pages → Custom domain*, then follow GitHub's DNS instructions.
