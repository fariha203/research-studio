# Research Studio — standalone source

This is the full static website source from the published Research Studio version dated 20 December 2026. All 56 daily lessons, English and Bangla explanations, daily resource links, exercises and solutions, research tools, templates, and local progress tracking are included. The original application files have not been modified. A README and an empty .nojekyll file are included for independent hosting.

## What you need
- A web browser (Chrome, Edge, Firefox, etc.).
- No ChatGPT account, OpenAI API key, npm, Node.js, PHP, database or server-side code is required.
- Internet access is needed to open linked external papers, tutorials and websites; lessons and local research tools are included in the files.

## 1. Keep a source-code backup / সোর্স কোড সংরক্ষণ
Download the ZIP and use Windows File Explorer → right-click → Extract All. Keep the ZIP and extracted folder somewhere you own, e.g. Documents/Research-Studio, plus a separate copy on a USB drive or personal cloud storage. Do not rename or remove the internal JS or fonts files. Keep the fonts license.

## 2. Run it on your computer / নিজের কম্পিউটারে চালানো
Open the extracted folder. For optionally running a local HTTP server, install Python 3 from https://www.python.org/downloads/ if you do not have it. In Windows File Explorer, open the extracted folder containing index.html; click the address bar, type cmd and press Enter.

Run:

    py -m http.server 8000 --bind 127.0.0.1

If py is not recognized but Python 3 is installed as python, use:

    python -m http.server 8000 --bind 127.0.0.1

Visit http://127.0.0.1:8000/ in your browser. Keep the terminal open while studying; Ctrl+C stops the local server. On macOS or Linux use python3 instead of py. Opening index.html directly is also possible, but HTTP is recommended because browser storage and clipboard behavior with file:// pages can vary.

## 3. Free hosting — GitHub Pages / বিনামূল্যে হোস্টিং
1. Register or sign in to YOUR OWN GitHub account at https://github.com/ (use your own email and keep account recovery information safe).
2. Go to https://github.com/new.
3. Name the repository research-studio. Select Public (required for GitHub Pages on GitHub Free). Turn on Add README if you like, since this initializes the branch; then create the repository.
4. On the Code page, click Add file → Upload files. Drag the CONTENTS of the extracted folder into the browser, including fonts/ and every .js/.css/.html file (and .nojekyll if visible). You may include this README too. Do not upload the ZIP or its enclosing folder. Commit the files to the main branch.
5. Check that index.html is directly in the repository root alongside style.css, app.js and the other scripts, with fonts/ next to them.
6. Repository Settings → Pages. In Build and deployment, choose Deploy from a branch and choose main and / (root). Click Save.
7. Wait for publication (GitHub says it can take up to 10 minutes). Return to Settings → Pages → Visit site. The usual address is https://YOUR-USERNAME.github.io/research-studio/.
8. To update later, edit and commit the files in the same repository. Pages will redeploy from the configured branch.

The site and source repository will be public. Do not upload private research or backup JSON files, original private datasets, passwords or credentials. You may choose to keep it local instead if you do not want a public website. GitHub Pages has free-plan terms and limits that can change. No purchased domain is required.

Official guides:
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 4. Alternative — Cloudflare Pages Direct Upload
Sign in to your own Cloudflare account. Follow the dashboard Direct Upload instructions at https://developers.cloudflare.com/pages/get-started/direct-upload/ to create a Pages project and upload the ZIP (index.html is at its root). Use the assigned pages.dev address. There is a free tier, subject to its limits: https://developers.cloudflare.com/pages/platform/limits/. A publicly accessible static site is not a private authenticated workspace.

## 5. Keep your actual research work / গবেষণার ডেটা আলাদাভাবে সংরক্ষণ
This source ZIP contains lessons and website code, NOT your personal learning history. The original hosted site stores progress, lesson notes, paper and literature entries, citations, questions, tracker records, worksheets and bookmarks in the browser on that device and URL, not in the source.

Before losing access to your old Site:
1. Open the existing Research Studio in the same browser/profile where you have been studying.
2. Click Data & settings → Export a backup → Download backup. Save research-studio-backup.json somewhere private OUTSIDE the web source folder.
3. Open your new independent web address or the local HTTP version.
4. Click Data & settings → Restore a backup. Select the downloaded JSON file. Confirm replacement only if you are ready to replace the workspace currently at that address.
5. Verify progress, notes and records; keep regular copies of the backup.

The old and new origins have separate browser storage. No automatic transfer or cross-device sync is provided. Incognito/private browsing and clearing browser data may erase local progress. The tracker stores links/metadata, not the actual dataset or notebook files; save those independently. On a shared device/profile, other people with access to that profile may see your stored notes. Never commit a private backup or other private data to a public repository.

## Files
- index.html: page shell and loading order.
- style.css: responsive visual design.
- app.js: navigation, tools, progress, storage, export/import and rendering.
- content.js: English roadmap, learning content, resources, templates.
- bangla.js: Bangla daily explanations and practical steps.
- daily-resources.js: lesson-by-lesson linked research materials.
- daily-practice.js: bilingual exercises and worked solutions.
- fonts/: bundled Bengali font files and their license.
- .nojekyll: bypass GitHub Pages' Jekyll processing.

The linked resources are external; their availability can change and they are not copied into this archive. Keep the bundled SIL Open Font License notice.
