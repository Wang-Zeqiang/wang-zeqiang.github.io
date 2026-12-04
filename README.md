# Zeqiang Wang’s personal website

A simple academic website for a short bio, coursework PDFs, and future academic and professional work. Its layout follows the traditional style of https://wenyuanli1995-math.github.io/: serif text, blue links, thin horizontal dividers, and plain lists.

Intended address: **https://wang-zeqiang.github.io**

There is no installation or build step. The site uses HTML and CSS, with no external fonts, scripts, or services. Open `index.html` in a browser to preview it.

## Publish it on GitHub

1. Sign in to **https://github.com** as **Wang-Zeqiang**.
2. Create a **public** repository named exactly **wang-zeqiang.github.io**. If it already exists, check its contents before uploading these files.
3. Open the repository and choose **Add file → Upload files** (or the upload link in a new, empty repository).
4. Upload the **contents** of this website folder, keeping the `assets` and `notes` folders intact. `index.html` must be directly in the repository, not inside another `wang-zeqiang.github.io` folder. Hidden files are optional for this plain HTML site; if your file picker hides them, you can leave them out.
5. Save the files using **Commit changes** on the `main` branch.
6. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, then click **Save**.
7. Once publishing finishes, visit **https://wang-zeqiang.github.io**. GitHub says updates can take up to 10 minutes to appear.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Edit your bio

1. In your repository, open `index.html` and click the pencil button.
2. Find the comment `Replace or expand these paragraphs with your own bio`.
3. Change the text between `<p>` and `</p>`. Add another paragraph in the same way when you want to include research, projects, or career experience.
4. Click **Commit changes**. GitHub republishes the site automatically.

The current bio introduces you as a University of Chicago undergraduate studying computer science, with a focus on computer systems and machine learning. You can expand it with research or career experience later.

## Add a coursework PDF

1. In your repository, use **Add file → Upload files** to upload your PDF inside the `notes` folder. If the folder is missing, create it by uploading a folder named `notes` containing your PDF. Use a short filename such as `linear-algebra.pdf`.
2. Open `index.html` and click the pencil button.
3. For your first note, remove `<p class="notes-pending">Coursework notes will be added here.</p>`.
4. Find `<ul class="notes-list" aria-label="Coursework PDFs"></ul>`. Replace it with the example below, changing the filename, title, and course information to match your PDF.

```html
<ul class="notes-list" aria-label="Coursework PDFs">
  <li>
    Linear algebra notes (Course name, semester / year).
    <a href="notes/linear-algebra.pdf" aria-label="Linear algebra notes (PDF)">[PDF]</a>
  </li>
</ul>
```

5. For each additional PDF, copy just the `<li> ... </li>` portion and place it inside the same list. Change its filename, text, and accessible link label.
6. Save with **Commit changes** and check the new link on the published website.

The PDF opens in the same tab; visitors can use their browser’s PDF controls to read or download it. To update a note later, replace the PDF with a new file using the same filename.

## Files

- `index.html` — name, introduction, biography, and PDF links.
- `assets/style.css` — colors, layout, and mobile styling.
- `assets/favicon.svg` — small browser-tab icon.
- `assets/portrait.jpg` — your personal photo.
- `notes/` — coursework PDFs. No PDFs have been added yet.
- `404.html` — the page shown for a missing URL.

## Update your photo

Your photo is included as `assets/portrait.jpg`. It appears beside the bio on a larger screen and above it on a phone, with its original proportions preserved.

To change it, replace that file with a new photo using the same filename. Update the image’s `width` and `height` attributes in `index.html` to match the new photo’s dimensions.

You can add an email link, résumé, or a separate work section later without changing the hosting setup. No personal content or photo from the reference website is included.
