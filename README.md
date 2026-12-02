# Still: Call Blocker Assistant

Still: Call Blocker Assistant is a privacy-first, fully offline Android call blocker that filters incoming calls using contacts-only protection and number-prefix blocking rules. Multi-SIM and eSIM controls on Android 12 or later let you choose which active SIMs to protect. Still works alongside your existing dialer on supported Android 10+ devices, with on-device blocked-call history and a home-screen widget for quick controls. No ads, no accounts, no analytics, no Internet permission and no subscriptions — a one-time purchase.

## Links & Official Profiles

- Official App Page: https://folvi.dpdns.org/still/
- Product Hunt: https://www.producthunt.com/products/still-call-blocker-assistant
- AlternativeTo: https://alternativeto.net/software/still-call-blocker-assistant/
- Google Play Store: https://play.google.com/store/apps/details?id=com.gol.stillcallblocker

Android package ID: `com.gol.stillcallblocker`.

## Get-On Labs apps website

Static GitHub Pages site for the Get-On Labs app portfolio. The repository name is historical; this site serves multiple apps.

## Public URLs

- `/` — Get-On Labs homepage and app directory
- `/still/` — Still Call Blocker landing page, guide and support
- `/still/privacy-policy.html` — Still privacy policy
- `/buzzpa/` — Buzzpa Alarms & Reminders landing page, guide and support
- `/buzzpa/privacy-policy.html` — Buzzpa privacy policy (existing URL preserved)
- `/privacy-policy.html` — legacy Still policy URL used by installed apps; full policy remains here with a canonical link to the dedicated page

Domain: https://folvi.dpdns.org/ (CNAME unchanged). Deploy from main through GitHub Pages. No build service, account, analytics or tracking scripts are needed. Ordinary hosting request data is handled by GitHub under its policies.

## Adding another app

1. Add an app folder containing index.html and privacy-policy.html, with a real description, support details and that app's own policy.
2. Add its local icon/screenshots in assets/ and use the shared portfolio.css and site.js.
3. Add a homepage card, navigation/footer links and a sitemap.xml entry.
4. Give each page a descriptive title, unique description, absolute canonical URL and accurate structured data. Never invent ratings, download counts or availability.
5. Check mobile layout, keyboard navigation, internal links and existing policy URLs before publishing.

Keep privacy policies separate. Never replace the legacy root policy with a company-wide policy or another app's policy: older Still versions open it directly.
Use local assets and system fonts. The email-copy button only copies the public support address; email links open the user's own email service and never send automatically.

Application/source changes to Still and Buzzpa are maintained separately; website-only updates do not require rebuilding Android app bundles.

## Search indexing

The SEO validation and IndexNow workflow runs on relevant pushes to main and waits for the matching successful GitHub Pages deployment. It verifies the public key, sitemap, robots.txt and canonical pages against the deployed revision before notifying IndexNow of changed canonical URLs. A manual run submits all current sitemap URLs for initial setup or recovery. The key file is public by design. Google indexing still uses Search Console and the sitemap; IndexNow acceptance does not guarantee indexing.
