HOW TO PUT THIS PAGE ONLINE ON VERCEL
=====================================

Files in this folder
  index.html            the page (images are built in)
  og-image.jpg          the picture shown when someone shares your link (1200x630)
  favicon.png           the small icon in the browser tab
  apple-touch-icon.png  the icon when saved to a phone home screen

STEP 1. Deploy
  Option A (GitHub): create a new GitHub repository, upload these four files,
  then in Vercel choose Add New > Project, import that repository and press Deploy.
  Option B (command line): install Node.js, run  npm i -g vercel  then, inside this
  folder, run  vercel --prod  and follow the prompts.
  Vercel gives you a free address like  your-project.vercel.app

STEP 2. Tell the page its real address (needed for the link preview)
  Open index.html in any text editor and use Find and Replace:
    find:     YOUR-SITE.vercel.app
    replace:  your real address, WITHOUT https://   (example: n8n-workbook.vercel.app)
  It appears 5 times. Save, upload the file again (or push to GitHub) so Vercel redeploys.

STEP 3. Check the preview
  Open your address in a private/incognito window. It must open without any login.
  (If Vercel asks people to sign in, switch off Deployment Protection for the
  production domain in the project settings, or scrapers cannot read the preview.)
  Then test the preview:
    Facebook Sharing Debugger:  developers.facebook.com/tools/debug  (press Scrape Again)
    LinkedIn Post Inspector:    linkedin.com/post-inspector
  WhatsApp remembers old previews. If you change anything later, share the link
  with ?v=2 on the end (and ?v=3 next time) to force a fresh preview.

THINGS YOU MAY WANT TO EDIT LATER
  Launch price: search index.html for 4,999 (appears in the page, the price card and the phone bar).
  Preview text: the og:title and og:description lines near the top of index.html.
