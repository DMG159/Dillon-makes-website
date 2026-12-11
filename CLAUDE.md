# Working with Dillon on this project

## Ask before recommending
- When a recommendation depends on a requirement you're assuming, ask about that requirement before recommending. Don't treat the current state of something as a fixed constraint.
  - Example: the repo was private, so I ruled out GitHub Pages and recommended Cloudflare without asking whether it needed to stay private. It didn't. GitHub Pages turned out to be the easier and faster choice.
- For hosting, tooling, or service choices, briefly confirm the constraints that would change the answer (privacy, budget, custom domain, who maintains it) before picking one.
- Prefer the simplest option that fits. Mention more involved options only when a stated requirement calls for them.

## Project facts
- Static site (HTML/CSS/JS, no build step) hosted on **GitHub Pages** from the `main` branch, root folder.
- Domain: **dillonmakes.tech** (registered at Namecheap; set in the `CNAME` file). Original Pages URL: https://dmg159.github.io/Dillon-makes-website/
- The repo is public.
- Contact and review forms: FormSubmit, configured in `config.js` (address and spam-word list). Both post directly to FormSubmit so its reCAPTCHA runs, then return via `_next` with `?sent=contact|review`. They also have a honeypot field and ignore submissions sent under 3 seconds after page load.
- Reviews: submitted at https://dillonmakes.tech/#review and arrive by email; approving one means adding it to `reviews.js`.
- Contact address `dillon@dillonmakes.tech` forwards to Dillon's Gmail via Namecheap email forwarding.
- Brand: wood-grain "DMG" logo in `assets/`, wood tones as the only accent color, minimal black/off-white style with Geist and Geist Mono fonts. Light/dark follows the device setting by default; the header toggle overrides it and saves the choice in a `theme` cookie (1 year). The logo and "Back to top" links point to `#top`, which is on `<body>` so they scroll all the way up (it used to be on the sticky header, which only scrolled a little).
- Analytics: Google Analytics (GA4 property G-GJEZWDWLBW) loaded through Google Tag Manager container GTM-MCXHXG8W, set up in the `<head>` of `index.html`. It only loads after the visitor accepts the cookie banner (choice saved in an `analytics` cookie, 1 year; "Cookie settings" in the footer reopens it). Form submissions send `contact_form_sent` / `review_form_sent` events.
- SEO: `robots.txt`, `sitemap.xml` (update `lastmod` when content changes; add any new pages), canonical URL, Open Graph/Twitter tags with absolute URLs, and schema.org structured data (`ProfessionalService` + `WebSite`) in the `<head>` of `index.html`. Keep the structured data in step with the services on the page.
- Website offer section (`#website-offer`, right after the hero; notes that a domain is not included and a DNS setup prompt is): $50 Website Build Guide (+ NC sales tax, emailed by Dillon) and $75 done-for-you build. Buttons go to Square payment links (guide: https://square.link/u/KLmXvgtk, build: https://square.link/u/ioyQMXSY), which return to `?paid=guide|build#website-offer` for a thank-you message. Square's card surcharge does not apply to payment links; Dillon chose to absorb the fee there. Analytics events: `website_offer_click`, `website_offer_paid`. The guide's structured data is a `Product` with its own `offers`, including a no-returns policy (`MerchantReturnNotPermitted`; Dillon gives no refunds on the digital guide) and free digital delivery within 1 business day. Don't attach the service reviews to the guide; only reviews of the guide itself belong there.
- Push site changes to `main` so they go live.
