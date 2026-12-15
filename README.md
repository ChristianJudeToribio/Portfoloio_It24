# Toribio Portfolio Website
Final Project, Event Driven Programming. Plain HTML, CSS and JavaScript (Leaflet for the map).

## Files
- index.html, home.html, portfolio.html, contact.html
- css/: styles.css (shared), home.css, portfolio.css, contact.css
- js/: theme.js, main.js (shared), home.js, portfolio.js, contact.js, map.js
- assets/favicon.svg

## Event listeners
| File | Event | Feature |
|---|---|---|
| main.js | click, scroll | menu, theme switch, back-to-top |
| home.js | click | skill details, Hobbies/Highlights tabs |
| portfolio.js | click, input | category filter, live search, card highlight |
| contact.js | blur, input, submit, click | form validation, Copy email |
| map.js | click | place list, markers, Show all markers |

## GitHub and Vercel
1. Create a public GitHub repo and upload everything in this folder (keep the folder structure).
2. On vercel.com choose Add New > Project, import the repo, set Framework Preset to "Other" and click Deploy.
3. Map pin positions are approximate. Replace the numbers in js/map.js with coordinates copied from Google Maps.
