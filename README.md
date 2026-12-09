# Mandie Pallone — Facebook/Instagram Ad Landing Page

Single-file, no-build landing page (`index.html` + `assets/`) built to convert paid social traffic into mortgage leads.

## Before running ads — fill in `window.LP_CONFIG` at the top of `index.html`

| Key | What it does |
|---|---|
| `META_PIXEL_ID` | Your Meta Pixel ID. Blank = pixel disabled. |
| `SALESFORCE.ORG_ID` | Salesforce org ID (`oid`). Turns on Web-to-Lead. See below. |
| `FORM_ENDPOINT` | Optional extra copy of each lead as a JSON `POST` (Zapier/Make webhook etc.). |

If neither `SALESFORCE.ORG_ID` nor `FORM_ENDPOINT` is set, **leads go nowhere** (they're only logged to the browser console).
| `APPLY_URL` | Already set to Mandie's Fairway TidalWave application. |
| `CALENDAR_URL` | Optional booking link; adds a "Book a 15-Min Call" button on the thank-you screen. |

## Salesforce Web-to-Lead setup
1. In Salesforce: **Setup → Web-to-Lead**. Make sure Web-to-Lead is enabled, and set the default Lead Creator and (optionally) a response template.
2. Click **Create Web-to-Lead Form**, pick any fields, and generate. In the HTML Salesforce gives you, copy:
   - the `oid` hidden input value into `SALESFORCE.ORG_ID`
   - the `<form action="...">` URL into `SALESFORCE.ENDPOINT` (only if it differs from the default)
3. **Turn OFF "Require reCAPTCHA Verification"** for this form, or Salesforce silently drops every submission (the page doesn't include reCAPTCHA).
4. `SALESFORCE.LEAD_SOURCE` is set to "Web" (confirmed in this org). To use something like "Facebook/Instagram Ads", first add it as a **Lead Source picklist value**, and then update the config.
5. Optional: create custom Lead fields (Goal, Timeline, Price Range, Credit, Military, UTM fields, fbclid, TCPA Consent checkbox). Generate the form again with those fields checked, then paste each `00N...` field ID into `SALESFORCE.FIELDS`. Without custom fields, every quiz answer and UTM value still lands in the Lead **Description**.
6. Optional: `CAMPAIGN_ID` adds each lead to a Campaign as "Responded". `RECORD_TYPE_ID` sets the Lead record type.
7. To test, set `DEBUG_EMAIL` to your email, submit the form, check for Salesforce's debug email and the new Lead, then clear `DEBUG_EMAIL`.

Every lead sends: first/last name, email, phone (and mobile), company (defaults to the person's name because Leads require one), lead source, and the description summary.

Note: Salesforce doesn't let browsers read its response, so the page can't confirm the Lead was actually created. It only knows the request was sent. If leads aren't appearing, check reCAPTCHA, the Lead Source picklist, required fields and validation rules, and Salesforce's daily Web-to-Lead limit (500/day).

## Lead payload (FORM_ENDPOINT JSON)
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
