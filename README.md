# P.P.R Flour Mill website

Static, mobile-first site for P.P.R Flour Mill (Rekampalle, Telangana). No build step and no dependencies: `index.html` holds the HTML, CSS and JS, plus `vendor/lenis.min.js` for smooth scrolling.

Contact is **call only** (+91 98485 88219) with a Google Maps "Get directions" link. There is no WhatsApp, email or form.

## Things to confirm (placeholders, not from the Maps listing)
- **Opening hours**: `HOURS` near the top of the script. Currently Mon–Sat 08:00–20:00, Sun 08:00–13:00. Also appears as text in the strip tile, hours table, FAQ and `<noscript>`-visible copy.
- **Items ground**: wheat/millet atta and coriander/cumin/spices were added under "etc."; remove them if the mill doesn't do them.
- **Promise / FAQ copy** ("mill wiped down between items", "ground while you wait", "weighed before and after", "fine / medium / coarse"): confirm each is true for the mill.
- **Service areas**: only Rekampalle plus "nearby villages". Add real village names in the `areas` list.
- Add a real photo / og-image and a canonical URL once the domain is known.

## Customising
- Colours and type: CSS variables at the top of the `<style>` block (`--ink`, `--gold`, `--paper`).
- Phone number: search for `98485` / `919848588219`.
