Sapar Staffing - saparstaffing.com
Static site (HTML/CSS/vanilla JS, no build step). Hosted on GitHub Pages at https://saparstaffing.com (repo maqsats/saparstaffing-site, branch main, folder root;
the CNAME file holds the domain, and the old maqsats.github.io/saparstaffing-site address redirects there).
DNS (Squarespace): four A records for @ to 185.199.108-111.153 and www CNAME to maqsats.github.io; keep the Google Workspace MX and SPF records.
Search engines: robots.txt allows everything; thank-you.html and 404.html carry noindex instead of a Disallow line,
because Google cannot see a noindex tag on a page that robots.txt blocks.
Publish a change: commit and push to main; Pages rebuilds in about a minute.

index.html       main page
privacy.html     privacy policy
thank-you.html   page shown after the form is sent (not indexed by search engines)
404.html         page for missing addresses; its links start at the site root, so it is only fully styled on saparstaffing.com
robots.txt, sitemap.xml - for search engines; they only count at the domain root (saparstaffing.com)
google38f8af67674095d8.html - Google Search Console ownership proof; keep it, or the site loses its verification
assets/site.css  all styles for the three pages (the logo is a base64 PNG at the end, used as a CSS mask)
assets/site.js   request form logic and the Copy buttons (index.html only)
img/             founder and work photos
favicon.ico (16/32/48 in one file, for browsers and crawlers that ask for /favicon.ico), favicon.png (32), favicon-48.png,
icon-192.png, apple-touch-icon.png (180), icon-512.png (logo in the structured data), og-image.png - icons and link preview

Design: light theme only.
Direction "photo-led": the founder's real summer-job photos carry the page, hung on striped sea-glass awnings.
Colours: pine #123A2F (text, dark bands), sea glass #D5E8DE / #EEF5F1, leaf #93D0B0 (calendar peak), cranberry #A3263F (primary buttons and links only), white. All are variables at the top of site.css.
Font: Google Fonts - Parkinsans (one family for everything).
Photos are 600-720 px wide, so the layout never shows them much wider than ~400 CSS px.
og-image.png is a 1200x630 screenshot of ../og-image-source.html (kept outside this folder so it is not deployed).

Form: a plain FormSubmit form (formsubmit.co). FormSubmit emails each request to saparali@saparstaffing.com as a table,
with the employer's email as Reply-To, then the visitor sees thank-you.html.
All FormSubmit settings are in index.html, on the <form> tag and its hidden fields:
  action     FormSubmit address of the inbox (the email, or the random string FormSubmit gives after activation)
  _subject   subject when JavaScript is off; with JavaScript it is "Staffing request: <business name>"
  _template  table layout; _captcha false (no captcha page for employers)
  _next      thank-you page FormSubmit opens when JavaScript is off; must be a full https:// address on the live domain
  _honey     hidden honeypot: if a bot fills it, nothing is sent (checked by the script and by FormSubmit)
assets/site.js sends the same fields in the background (AJAX endpoint = action with /ajax/), shows its own error
messages, and only sends on saparstaffing.com and maqsats.github.io; local previews show "Preview only".
FormSubmit needs a one-time confirmation: the first submission sends an "Activate Form" email to the inbox; click it.
Do not rename form fields: the name attributes become the rows of the email.
