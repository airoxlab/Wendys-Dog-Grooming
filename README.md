# Wendy's Professional Dog Grooming

One-page sample website for Wendy's Professional Dog Grooming, Wendy Emch's dog grooming shop at 111 E. Main St. in Woodville, Ohio. On Google the shop is still listed under its older name, "Judy's Pet Grooming".

- **Live URL (planned):** https://wendys-dog-grooming.apps.airoxlab.com/
- **Phone (call or text):** (419) 603-9738
- **Facebook:** https://www.facebook.com/p/Wendys-Professional-Dog-Grooming-100054537876118/

Sections: hero (Fletcher before/after), at-a-glance strip, services (full grooms, nail trims, regulars, nervous dogs) and breeds clients mention, Fletcher's before-and-after, five Facebook reviews quoted word for word, "Meet Wendy" with a note for people searching for Judy's Pet Grooming, an appointment-request form that opens a pre-filled text message, and contact details. Mobile-first, with a sticky call/text bar on phones, and dark-mode aware. A Christmas-booking note (quoting Wendy's November 2026 post) shows only until December 25, 2026.

## Sources

Services, reviews, photos and contact details come from the business's Facebook page. The address also appears on its BBB profile and on the Google listing. No prices or hours are published, so the site shows none. All photos are the business's own (no stock).

## Structure

- `index.html`: the whole site (inline CSS and JS, Google Fonts Calistoga and Be Vietnam Pro, no build step)
- `img/`: WebP photos and `og.jpg` (1200x630) for link previews

## Deploy

Static files, so deploy the folder as is. Canonical, Open Graph and JSON-LD already point to https://wendys-dog-grooming.apps.airoxlab.com/. Sendra tracking is in place (`sendra-track.py`).
