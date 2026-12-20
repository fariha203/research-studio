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


