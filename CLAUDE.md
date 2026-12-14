# Eloka Pharmaceuticals Limited — company website

Static marketing site for a PCN-licensed pharmaceutical distributor/importer in Ogbaru, Anambra State, Nigeria.
It is B2B only: it supplies licensed pharmacies, hospitals and clinics. No online sales to the public.

## Files
- `index.html` — the whole one-page site (inline styles, Google Fonts Inter + Space Grotesk)
- `images/` — hero photo and product pack images

## Design
- Main green `#065F46`, sunshine yellow `#FFC93C`, coral `#FF7A59`, dark footer `#032B21`
- Tints: mint `#D9F7E8`, cream `#FFF1C9`, sky `#E3F0FF`
- Rounded cards (22–32px radius), pill buttons, Space Grotesk headings, Inter body
- Keep the look when refactoring; keep the page working on phones

## Must keep (regulatory)
- Every product shows its NAFDAC registration number
- The "For healthcare professionals" catalog disclaimer and the footer "Regulatory & B2B notice" — owner's wording, do not shorten
- Footer: CAC RC 1071201, PCN premises ANA202651DEF9, Superintendent Pharmacist and Pharmacist Director names

## Open items before launch
- `images/hero-family.jpg` is a watermarked Vecteezy preview: replace with the licensed clean file
- Ceftamak 1 g card (replaced the Artemether card, whose photo was an Arrow Pharm Group pack) shows "NAFDAC TBC": get the real NAFDAC number from the client
- Address mismatch: footer says 30 Ugboma Street, the Ceftamak pack says 31: confirm with the client
- Contact form does not send yet: needs a form service (e.g. Formspree or Netlify Forms)
- info@, sales@ and safety@elokapharmaceuticals.com mailboxes and the domain must be set up
- Confirm postcode (likely 431104) and add a real logo + favicon (header mark is a placeholder)
