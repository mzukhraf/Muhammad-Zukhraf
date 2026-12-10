# ZUKHRAF / VIOLET + LIME — PERSONAL PORTFOLIO WEBSITE

A standalone, editable, GitHub Pages-ready website. **No coding setup, subscription, npm, database or web-hosting purchase is required.** All HTML/CSS/JavaScript is included. You do need a public GitHub repository for publication.

## What is included

- Home (personal editorial introduction, with **About as the first section**) and About page.
- 12 case studies with original project excerpts and visuals from submitted assignments, not empty galleries.
- Projects archive: category filters, search, sort, bookmarks saved on the visitor's device and 2-project comparison.
- Skills Studio: four interactive skill paths connecting tools and related projects.
- Experience and leadership timeline including Jakarta International College, Reis Flavours, GEC (leading 30 students), Behtar Kal and earlier experience.
- Credentials: 33 Coursera certificate **JPG previews**, 33 original individual PDFs and two leadership/volunteering award previews. Four full Google programmes are included, including Google Data Analytics.
- Site-wide search (Ctrl+K), keyboard-friendly image viewer, card motion, animated section reveals and responsive mobile menu.
- Resume page deliberately kept as **Coming Soon**, with no fake download.
- Contact form with email-app fallback. Can be switched to direct delivery through Formspree, below.

## OPTION A — EASIEST ON WINDOWS: GitHub Desktop (recommended for this many files)

1. Download the ZIP and **right-click → Extract All**.
2. Open the extracted folder called `Zukhraf_Violet_Lime_Portfolio` (inside it you will see `index.html`, `assets`, `styles.css` and other files).
3. Install **GitHub Desktop** from https://desktop.github.com/ and sign in with GitHub username `minajv06`.
4. In GitHub Desktop, choose **File → Add local repository**. Use **Choose…** to select the `Zukhraf_Violet_Lime_Portfolio` folder.
5. If GitHub Desktop says this is not a Git repository, click **Create a repository here**. Name the repository exactly `minajv06.github.io`. Keep the **Local path** pointed at the extracted website folder.
6. In the bottom-left **Summary** box type `Initial portfolio website`. Click **Commit to main**, if GitHub Desktop requests a first commit.
7. Click **Publish repository**. Confirm the name is `minajv06.github.io` and **uncheck “Keep this code private”** so it becomes a **Public** repo. Click Publish.
8. On GitHub in your browser, open https://github.com/minajv06/minajv06.github.io and click **Settings → Pages**.
9. Under **Build and deployment**, choose **Deploy from a branch**, select `main`, choose `/(root)` and click **Save**.
10. After GitHub says the deployment succeeded, open **https://minajv06.github.io**.

**If `minajv06.github.io` already exists on GitHub:** Do not make a second repository. In GitHub Desktop use **File → Clone repository**, select `minajv06/minajv06.github.io`, and clone it to your laptop. Copy all the files INSIDE the ZIP's website folder into this cloned repo folder (replace older files). Commit the changes, click **Push origin** and use Settings → Pages as above.

## OPTION B — GitHub website, without GitHub Desktop

This package contains over 100 files because each course has its own PDF and JPG preview. GitHub's browser uploader accepts up to 100 at once, so **upload in several batches** and keep the folders in the same structure. An easier option is GitHub Desktop above.

1. On https://github.com/new create a **Public** repository named `minajv06.github.io`. Don't add a README.
2. On the empty repository page find the link **“uploading an existing file”** under Quick setup. Or once it has files: **Add file → Upload files**.
3. Drag the root HTML/JS/CSS files first and commit. Then add the `assets` subfolders in multiple batches using the GitHub web file uploader. **Preserve the directory structure**, so `index.html` stays in the repository root and `assets/` contains the photos, PDFs and image previews. Do not upload the ZIP as a file.
4. Enable GitHub Pages via **Settings → Pages → Deploy from a branch → main → /(root) → Save**.

## Contact form — make it send directly to your email

GitHub Pages cannot receive or send mail itself. Until configured, the form opens the visitor's email application with the message filled in, and **the visitor must press Send** there. It never falsely confirms delivery.

For direct form submissions:
1. Create a free Formspree account at https://formspree.io/.
2. Create a form and verify your receiving address (`mzukhraf2005@gmail.com`).
3. Find the Formspree form endpoint, such as `https://formspree.io/f/abcxyzde`.
4. Edit `site-config.js` and set `formspreeId: 'abcxyzde'` to the ID after `/f/`.
5. Save, commit and publish. Test using your own email address. It will show an honest success or error message.

Formspree's public form ID is fine to put in site code. **Never put private access tokens or passwords in a public GitHub repository.**

## Where to change things

| What you want to edit | File / folder |
| --- | --- |
| Text, education, projects, experience, skills | `data.js` |
| Site layout and interactive behaviours | `app.js` |
| Fonts, colours, spacing, animation | `styles.css` |
| Project image galleries | `visual-map.js` and `assets/project-work/` |
| Project cover images | `assets/project-covers/` |
| Personal photographs | `assets/photos/` |
| Certificate information and verification links | `certificates-data.js` |
| All 33 JPG previews | `assets/certificate-previews/` |
| Original certificate PDFs | `assets/certificates/` |
| GEC / Behtar Kal awards | `assets/awards/` |
| Formspree connection and resume file path | `site-config.js` |

### Add a new portrait

Put a JPG or WebP image in `assets/photos/`, then change the relevant `photo('name')` reference in `app.js` to the new filename without its `.webp` extension. You can also replace a WebP already in the folder with the same filename. Compress photos for a fast mobile site.

### Add the updated resume later

Put your final resume in `downloads/resume.pdf`. In `site-config.js` change `resumeFile: ''` to `resumeFile: 'downloads/resume.pdf'`. The resume page currently stays in “Coming Soon” mode until explicitly updated. When you have the final document, replace the placeholder content in `app.js` with a download link; see the `buildResume()` and `resumeSnippet()` functions. There is no broken or dummy download right now.

### Privacy before publishing

The Coursera certificates and awards are public on this site, including names and verification details. Only publish them if you're comfortable with that. **Employment verification letters, signatures from employers and private contact details were intentionally not included.** Original assignment-page screenshots may include academic details; review all images in `assets/project-work/` before publication. Do not upload identity documents, student account credentials or private records.

## HCI and accessibility notes

The interface uses clear labels, keyboard-accessible menus and search, non-colour-only states, readable type, focus outlines, `aria-live` feedback and respects **reduced-motion** preferences. Animations have a purpose and should not block reading or navigation. The site does not track visitors or send personal details to a third party without a contact form submission.

## Development and version history

This version replaces the earlier charcoal-lime studio website. Do not mix older and newer versions of `app.js`, `data.js` or `styles.css`; upload the complete folder together.


## FIXED LAYOUT EDITION (December 2026)
- The homepage name now reads **ZUKHRAF.** on one line. The photo is visible beside it on tablet-sized screens and directly beneath it on phones.
- Navigation switches to the mobile menu before links get crowded.
- Text reveal effects no longer hide content waiting for a scroll animation.
- Extra About / Projects / Skills / Credentials shortcuts work from the homepage.
- The `assets/` folder **must be uploaded completely**, particularly `assets/photos/`, `assets/project-covers/`, `assets/project-work/`, and `assets/certificate-previews/`. Missing assets are the most common reason photos do not appear on GitHub.
- If the website is under a normal repository like `Muhammad-Zukhraf` rather than `minajv06.github.io`, the link will be `https://minajv06.github.io/Muhammad-Zukhraf/` once GitHub Pages is enabled. Use this project's index.html as the repository root.
- After replacing files, refresh the browser with Ctrl+Shift+R to force-reload stale CSS and images.
- Do NOT upload just the ZIP or only the HTML files. Use GitHub Desktop if the web uploader rejects more than 100 files.
