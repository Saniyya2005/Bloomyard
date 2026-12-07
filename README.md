# Bloomyard: a front-end website for a handmade-gifts business

A student team project (BCA, Christ College (Autonomous), Irinjalakuda, August 2024): a static website for Bloomyard, a small handmade-gifts business. It is front-end only, built with HTML, CSS and JavaScript. It has no backend, database or payment system.

Business Instagram: https://www.instagram.com/bloomyard.co/

**To view it:** download the files and open `home.html` in a browser.

## Pages and features

| Page | File | What it does |
|---|---|---|
| Home | `home.html` | Landing page with navigation and links to About, Shipping and Privacy |
| Products | `examples.html` | Nine products, a search box, product details, add to cart, add to wishlist |
| Gallery | `gall.html` | Photo grid |
| Contact | `abinunew.html` | Contact form that shows a confirmation popup |
| About, Shipping, Privacy | `about.html`, `shipping.html`, `privacy.html` | Text pages |

The cart and wishlist are kept in JavaScript and saved in the browser (localStorage). "Buy Now" only shows a thank-you message.

## Changes made for this public copy

- Eight product and gallery photos were replaced with "Photo removed for privacy" tiles (photos of people, and a calendar using a footballer's image).
- A tracking code was removed from the Instagram link, and file paths were made relative.

## Known limitations

- Front-end only: the contact form sends nothing, "Buy Now" is a message, and there is no checkout, payment or order handling.
- The star icons are fixed (five on every product). The number in brackets, the descriptions and the reviews are sample content.
- The privacy policy and shipping text are templates. The privacy page lists data types (such as payment card details and logins) that this site does not collect.
- Not responsive: there are no media queries, layouts use fixed widths and margins for desktop screens, and some pages have no viewport tag.
- Icons come from Font Awesome over the internet, and the custom fonts are not included.
- No automated tests.
