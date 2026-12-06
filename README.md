# School site (exercise book style): setup (works from a phone)

Repo: abababala/school-demo, branch main. Already set in config.yml.

## 1. Create the repo
GitHub, New repository. Name: school-demo. Public. Leave README, .gitignore and license OFF. Create.

## 2. Upload
Unzip on your phone. In the new repo tap "uploading an existing file", select ALL the files (index.html, admin.html, app.js, style.css, config.yml, settings.json, staff.json, news.json, calendar.json, documents.json, gallery.json, README.md), then Commit changes. Everything sits at the top level on purpose, so no folders are needed.

## 3. Turn on the site
Repo Settings, Pages, Deploy from a branch, main, / (root), Save. If no build starts, edit README.md and commit to nudge it. Wait for a green tick in the Actions tab. The site will be at:
https://abababala.github.io/school-demo/

## 4. Token and login
GitHub profile photo, Settings, Developer settings, Personal access tokens, Fine-grained tokens, Generate new token. Repository access: only school-demo. Permission: Contents = Read and write. Copy the token and keep it private.
Open https://abababala.github.io/school-demo/admin.html , choose Sign in with token, paste it.

## Where things are in the admin
- Settings and content: name, crest, motto, colors, page style, the Switches group (every block on or off), cover and its name label, pages (order, on/off, titles, colors), principal letter, stages, boarding, admissions, fees, results, clubs, facilities, families, open day, voices, careers, FAQ, campuses, all 6 forms, privacy notice, footer.
- Staff directory, News, Calendar, Documents and downloads, Photo albums: one screen each.

## Set up first
1. School: name, initials, motto, crest (upload a PNG with a transparent background).
2. Colors: purple and maroon are the starting palette. Change any of them under Look and colors, including the ruled lines, margin line and highlighter.
3. Forms: paste a Formspree URL (or similar) as the endpoint in each form you use, then test. Turn off forms you don't need.
4. Documents: upload PDFs. The "Type" decides where they show: Admissions, Newsletter, Uniform, Book list, Timetable appear in the matching pages. Any type also shows in Documents and policies.
5. Privacy notice: write one that fits how the school handles children's data, and check what rules apply to it.

## Things to know
- Saving in the admin updates the live site in 1 to 3 minutes. Dates look like 2027-01-15T16:00:00+01:00. Past calendar dates hide on their own.
- The Menu button follows the pages you switch on, in the order you set. Handwriting style for notes defaults to Manrope, and you can pick a handwriting font under Look and colors.
- No parent or student logins, fee payments or results lookup: this is a static site. Use the Portal button to link to an existing system.
- Only publish photos of children the school has permission to use.
- Share previews (the image and text WhatsApp shows for the link) are set in the og: lines at the top of index.html.
- Printing the page gives a clean layout, one page per section.
