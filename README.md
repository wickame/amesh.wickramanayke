# Personal Creative Portfolio Website

A minimalist, responsive personal portfolio website built with clean semantic HTML5 and modern CSS3. Designed for effortless editing and direct deployment to **GitHub Pages** or any static hosting platform.

---

## Folder Structure

```text
creative-portfolio/
├── index.html          # Homepage with responsive 2-column project grid
├── about.html          # About page with portrait, bio, skills & experience
├── project-01.html     # Individual project detail page 1
├── project-02.html     # Individual project detail page 2
├── project-03.html     # Individual project detail page 3
├── project-04.html     # Individual project detail page 4
├── project-05.html     # Individual project detail page 5
├── project-06.html     # Individual project detail page 6
├── style.css           # Complete responsive stylesheet
├── README.md           # Customization and deployment guide
└── images/             # Folder for profile and project media
    ├── profile.jpg
    ├── project-01.jpg
    ├── project-02.jpg
    ├── project-03.jpg
    ├── project-04.jpg
    ├── project-05.jpg
    └── project-06.jpg
```

---

## 1. Replacing Placeholder Images

1. Open the `images/` folder.
2. Replace `profile.jpg` with your own portrait photo (recommended aspect ratio: `4:5`, e.g., `1000 × 1250 px`).
3. Replace `project-01.jpg` through `project-06.jpg` with your project cover images (recommended aspect ratio: `16:11` or `3:2`, e.g., `1600 × 1100 px`).
4. Keep the exact filenames (`profile.jpg`, `project-01.jpg`, etc.) to update images automatically without editing HTML, or add new image files (`.jpg`, `.png`, `.webp`) and update the `src="..."` path in the corresponding HTML file.

---

## 2. Updating Your Name, Bio & Social Links

### Your Name & Copyright
Search for `Your Name` across the HTML files (`index.html`, `about.html`, `project-01.html` – `project-06.html`) and replace it with your full name or studio name.

### About Page (`about.html`)
- Edit the lead statement inside `<h1 class="about-lead">...</h1>`.
- Update your background paragraphs inside `<div class="about-bio">...</div>`.
- Customize your skills and experience lists under `<div class="about-details">...</div>`.

### Social Media & Email Links (Footer)
In the `<footer>` section of each HTML file, replace the placeholder URLs:
- **Instagram:** `https://www.instagram.com/yourusername/`
- **LinkedIn:** `https://www.linkedin.com/in/yourusername/`
- **Email:** `mailto:youremail@example.com`

---

## 3. Editing Project Details & Adding More Visuals

Open any project file (for example, `project-01.html`):

1. **Title, Year & Tags (Left Column):**
   - Update `<h1 id="project-heading" class="project-title">...</h1>`
   - Update `<p class="project-year">...</p>`
   - Edit or add `<li class="project-tag">...</li>` items.
2. **Project Description (Right Column):**
   - Edit the paragraphs inside `<div class="project-desc-col">...</div>`.
3. **Adding Additional Images or Videos:**
   Inside `<div class="project-visuals-stack">`, copy and paste a `<figure>` block:

   **To add another image:**
   ```html
   <figure class="project-visual-item">
     <img src="images/project-01-detail.jpg" alt="Description of visual" loading="lazy">
     <figcaption class="project-visual-caption">Optional caption text.</figcaption>
   </figure>
   ```

   **To add a video (MP4):**
   ```html
   <figure class="project-visual-item">
     <video src="images/project-01-motion.mp4" controls playsinline preload="metadata"></video>
     <figcaption class="project-visual-caption">Optional video caption.</figcaption>
   </figure>
   ```
4. **Homepage Thumbnail (`index.html`):**
   Remember to also update the project's title, category summary, and thumbnail image inside `index.html`.

---

## 4. Adding a New Project (e.g., `project-07.html`)

1. Duplicate `project-06.html` and rename it `project-07.html`.
2. Update the title, year, tags, description, and visuals inside `project-07.html`.
3. Update the bottom `<nav class="project-pagination">` links:
   - In `project-06.html`, set **Next Project** to `project-07.html`.
   - In `project-07.html`, set **Previous Project** to `project-06.html` and **Next Project** to `project-01.html`.
   - In `project-01.html`, set **Previous Project** to `project-07.html`.
4. Add a new `<article class="project-card">` block inside `<div class="project-grid">` in `index.html`.

---

## 5. Deploying to GitHub Pages

1. Create a new repository on GitHub (e.g., `portfolio` or `yourusername.github.io`).
2. Upload all files and the `images/` folder directly to the root of the repository (make sure `index.html` is in the root directory, not inside a subfolder).
3. Go to your repository **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (or `master`) and `/ (root)`, then click **Save**.
5. Your live website will be published within a minute at `https://yourusername.github.io/repository-name/`.
