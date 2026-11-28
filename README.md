# Yasin Navid Portfolio Website

This package contains the three customized HTML pages:
- `index.html` — Portfolio with one featured project and four additional projects
- `resume.html` — Professional profile, experience, skills and resume download
- `contact.html` — Contact form configured for Formspree

## Important: keep the Massively assets
Copy these three HTML files into the root of your original **Massively** template folder. Keep the original `assets/` and `images/` folders. Create a `files/` folder if you want the resume download button, and place your PDF there as `yasin-navid-resume.pdf`.

## Replace the placeholders
Search all three HTML files for `YOUR-` and `REPLACE-`:
- GitHub and LinkedIn profile URLs
- Gmail address
- Project links and GitHub repository links
- Formspree form ID
- Text, dates and image paths

## Contact form
GitHub Pages is static and cannot send email by itself. Create a Formspree account, verify your Gmail address, create a New Form, copy its endpoint, then replace:
`https://formspree.io/f/REPLACE-WITH-YOUR-FORM-ID`
with your real endpoint, for example:
`https://formspree.io/f/abcdwxyz`

## Publish with GitHub Pages
1. Sign in to GitHub and create a new public repository, for example `portfolio`.
2. Open the repository and select **Add file > Upload files**.
3. Upload the complete contents of the Massively folder, not the outer folder itself. The repository root must contain `index.html`, `resume.html`, `contact.html`, `assets/`, and `images/`.
4. Commit the files to the `main` branch.
5. Open **Settings > Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Select branch **main**, folder **/(root)**, then click **Save**.
8. Wait a few minutes. GitHub will show the published URL, normally `https://YOUR-USERNAME.github.io/portfolio/`.
9. Test all navigation links, project links, images, the resume download and the contact form.

For a root URL such as `https://YOUR-USERNAME.github.io/`, name the repository exactly `YOUR-USERNAME.github.io`.
