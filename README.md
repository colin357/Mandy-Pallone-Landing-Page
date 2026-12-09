# Mandie Pallone — Facebook/Instagram Ad Landing Page

Single-file, no-build landing page (`index.html` + `assets/`) built to convert paid social traffic into mortgage leads.

## Before running ads — fill in `window.LP_CONFIG` at the top of `index.html`

| Key | What it does |
|---|---|
| `META_PIXEL_ID` | Your Meta Pixel ID. Blank = pixel disabled. |
| `FORM_ENDPOINT` | URL that receives each lead as a JSON `POST` (Zapier/Make webhook, Formspree, GoHighLevel, CRM). **Blank = leads go nowhere** (only logged to the browser console). |
| `APPLY_URL` | Already set to Mandie's Fairway TidalWave application. |
| `CALENDAR_URL` | Optional booking link; adds a "Book a 15-Min Call" button on the thank-you screen. |

## Lead payload
`first_name, last_name, email, phone, goal, timeline (purchase only), price, credit, military, utm_source/medium/campaign/content/term, fbclid, fbp, fbc, event_id, page, submitted_at, tcpa_consent`

`event_id` matches the browser Pixel `Lead` event's `eventID`, so you can send the same lead through the Conversions API and Meta will dedupe it.

## Pixel events fired
- `PageView`
- `QuizStart`, `QuizStep` (custom): use for funnel drop-off analysis
- `Lead` on form submit (optimize campaigns for this)
- `Contact` on any phone tap, `SubmitApplication` on the Apply button, `Schedule` on the booking button
- `CTAClick`, `CalculatorUsed` (custom)

## Hosting
Any static host works (Netlify, Vercel, GitHub Pages, Cloudflare Pages). Use a subdomain such as `go.mandiepallone.com` and verify the domain in Meta Business Manager.

## Compliance: get Fairway marketing/compliance approval before launch
- The copy avoids Reg Z "triggering terms" (specific down payment %, rates or payments) in marketing claims. The payment calculator uses a user-editable example rate and carries a disclaimer.
- TCPA consent language sits under the submit button. Have Fairway confirm the wording.
- Testimonials are copied from mandiepallone.com. Confirm they are real and that you have permission to use them.
- Meta treats mortgage ads as a **Special Ad Category (Credit/Housing)**: no age, gender or ZIP targeting, and the minimum radius is 15 miles.
