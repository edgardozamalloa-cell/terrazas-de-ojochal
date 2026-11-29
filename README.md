# Terrazas de Ojochal: direct booking website

A one-page static site (index.html + images/). No build step. Works on GitHub Pages for free, and moves to a .com later without changes.

## Before it goes live (Eddie)
1. **Contact details:** in index.html, find `const CONTACT` and set your WhatsApp number (digits only, e.g. 5068xxxxxxx) and the booking email.
2. **Photos:** only the cover is stored in `images/`. The other 7 load from Airbnb's servers for now. Put all 36 photos in `images/` named in Airbnb order (`02-sunset-terrace.jpg`, `03-pool.jpg`...) and update the `PHOTOS` list. About 2000px wide, under 500 KB each.
3. **Host photo:** add `images/hosts.jpg` and set it as the background of `#hostPhoto`.
4. **Rates and policies:** check the rate guide (section "Rates" and the `nightly()` function) and the direct-booking cancellation and payment terms.

## Publish free on GitHub Pages
1. Create a repository (e.g. `terrazas-de-ojochal`) and upload `index.html`, `README.md` and the `images/` folder.
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site appears at `https://<your-username>.github.io/terrazas-de-ojochal/`.

## Move to a .com later
1. Buy the domain (e.g. terrazasdeojochal.com, about $12/year at Cloudflare, Porkbun or Namecheap).
2. In GitHub Settings > Pages > Custom domain, type the domain. Add the DNS records GitHub shows (four A records + a `www` CNAME). Tick "Enforce HTTPS".
3. The canonical URL and structured data in index.html already point to terrazasdeojochal.com; change them if you pick another name.

## Getting on Google
- **Google Business Profile** (free): create it as a vacation rental at the house's location, link this website. This is what puts you on Google Maps.
- **Google Search Console** (free): add the site, submit it, so Google indexes it.
- **Google Vacation Rentals** (the price box in Google Hotels/Maps) needs a connected software partner such as OwnerRez, Hostaway or Lodgify. A static site alone can't feed it. That's the next step once direct bookings start.
