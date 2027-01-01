# areednehvi.github.io

Public home page for Arif Nazir's apps and their privacy policies, served by GitHub Pages at
https://areednehvi.github.io/

| Page | URL |
| --- | --- |
| All apps | https://areednehvi.github.io/ |
| BotCraft privacy policy | https://areednehvi.github.io/botcraft/privacy/ |
| Hootective privacy policy | https://areednehvi.github.io/hootective/privacy/ |
| Hootective: delete a leaderboard account | https://areednehvi.github.io/hootective/delete-account/ |
| Street Stories privacy policy | https://areednehvi.github.io/streetstories/privacy/ |
| Underworld X privacy policy | https://areednehvi.github.io/underworldx/privacy/ |
| Website privacy policy | https://areednehvi.github.io/privacy/ |

## Adding a new app

1. Copy the `botcraft/` folder to a new folder named after the app (lowercase, no spaces),
   for example `myapp/`.
2. Replace `myapp/icon.png` with the app's 512×512 icon.
3. Edit `myapp/privacy/index.html`: app name, the "Last updated" date, and each section so it
   matches what the app really does (data, ads, permissions).
4. Add an app card to `index.html` (copy the BotCraft `<article class="app-card">` block).
5. Commit and push. The policy goes live at `https://areednehvi.github.io/myapp/privacy/`
   within a minute or two; paste that link into Google Play Console and App Store Connect.

When an app is published, replace its "coming soon" text on the home page with the store link.

All pages share `assets/style.css` (BeyondAI navy/blue brand, phone-friendly, system fonts, no external requests).
Header and footer markup is repeated in each page; when you add an app, also add it to the footer "Privacy" list.
Images for the home page live in `assets/img/` (WebP, resized from the store graphics).

## Email sign-up

There is currently no email sign-up on this site. The email tooling lives in the separate BeyondAIMarketing
project; if a sign-up is ever added back, update `privacy/index.html` first.
