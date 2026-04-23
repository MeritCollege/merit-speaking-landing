# Merit College — Designed Netlify Site with Editable Wording

## What changed
This version keeps the full designed landing page and Netlify form, but the public wording now loads from:
`content/public-speaking-masterclass.json`

That means you can edit wording in two ways:
1. manually edit the JSON file
2. use `/admin/` after enabling Netlify Identity + Git Gateway

## Files
- index.html
- content/public-speaking-masterclass.json
- admin/index.html
- admin/config.yml
- thank-you/index.html
- assets/merit-college-logo.png
- netlify.toml

## Local preview
Unzip the folder, open a terminal in the folder, and run:
python -m http.server 8000

Then open:
http://localhost:8000

## Deploy
Upload the whole folder to a new Netlify site.

## Enable the editable CMS
After deploy:
1. Turn on Identity in Netlify
2. Set registration to invite-only
3. Turn on Git Gateway
4. Visit /admin/
5. Log in with the invited editor account

## Form setup
After deploy:
1. Enable form detection if Netlify prompts you
2. Redeploy the site once
3. Submit one test form
4. Go to Forms
5. Open public-speaking-application
6. Add email notification
