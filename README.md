# Mandie Pallone — Facebook/Instagram Ad Landing Page

Single-file, no-build landing page (`index.html` + `assets/`) built to convert paid social traffic into mortgage leads.

## Before running ads — fill in `window.LP_CONFIG` at the top of `index.html`

| Key | What it does |
|---|---|
| `META_PIXEL_ID` | Your Meta Pixel ID. Blank = pixel disabled. |
| `FORM_ENDPOINT` | Webhook URL (Zapier or Make) that creates each lead as a **Salesforce Contact**. **Set** to Mandie's Zapier Catch Hook (`https://hooks.zapier.com/hooks/catch/23914673/4iydyan/`). See below. |
| `CONTACT_LEAD_SOURCE` | Value sent as `lead_source` (default "Web"). |
| `APPLY_URL` | Already set to Mandie's Fairway TidalWave application. |
| `CALENDAR_URL` | Optional booking link; adds a "Book a 15-Min Call" button on the thank-you screen. |
| `SALESFORCE` | Web-to-Lead settings. **Turned off** (`ENABLED: false`); see the end of this README. |

If `FORM_ENDPOINT` is blank, **leads go nowhere** (they're only logged to the browser console).

## Sending leads to Salesforce as Contacts (Zapier)
Salesforce's built-in Web-to-Lead can only create **Leads**, and Mandie's Salesforce/Jungo setup works from **Contacts**. So the page posts each lead to a Zapier webhook, and Zapier creates the Contact. (Make works the same way: "Custom webhook" → Salesforce "Create a Record".)

1. In Zapier, create a Zap. **Trigger:** Webhooks by Zapier → **Catch Hook**. Copy the webhook URL into `FORM_ENDPOINT` in `index.html`. (Done: the page posts to `https://hooks.zapier.com/hooks/catch/23914673/4iydyan/`.)
2. Submit one test lead on the page, then click **Test trigger** in Zapier so it sees the fields.
3. **Action:** Salesforce → **Create Record**, object **Contact**. Connect Mandie's Salesforce login. (Zapier needs Salesforce API access. Most Jungo orgs have it; if Zapier can't connect, ask Jungo.)
4. Map the fields:

| Webhook field | Salesforce Contact field |
|---|---|
| `first_name` | First Name |
| `last_name` | Last Name (required) |
| `email` | Email |
| `phone` | Mobile Phone (and/or Phone) |
| `lead_source` | Lead Source |
| `mailing_state` | Mailing State |
| `description` | Description (all quiz answers, ad source and TCPA consent in one readable block) |
| `goal`, `timeline`, `price`, `credit`, `military`, `utm_*`, `fbclid` | Any custom Contact fields you or Jungo have for these (optional) |

5. Ask Jungo or check in Salesforce whether Jungo needs anything else on a new Contact, such as a **record type**, **Contact Status/Stage** (e.g. "Lead" or "Prospect"), **Owner** (set to Mandie) or a required field. Set those as fixed values in the Zapier action.
6. Optional: add a Zapier step that texts or emails Mandie the moment a lead arrives, so she can call fast.
7. Turn the Zap on, submit a real test from the page, and confirm the Contact shows up in Jungo.

The page sends the webhook as a standard form post. Browsers don't let the page read Zapier's reply, so the page can't confirm the Contact was created; check Zapier's **Zap history** if one is missing.

### All webhook fields
`first_name, last_name, email, phone, lead_source, mailing_state, description, goal, timeline (purchase only), price, credit, military, utm_source/medium/campaign/content/term, fbclid, fbp, fbc, event_id, page, submitted_at, tcpa_consent`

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

## Salesforce Web-to-Lead (turned off)
The page can also post straight to Salesforce Web-to-Lead (org `00Dhk000006Gowf` is already configured), but that only creates Leads, and test submissions were not being created in Mandie's org. It's off (`SALESFORCE.ENABLED: false`). To turn it back on, set `ENABLED: true`, and in Salesforce check Setup → Web-to-Lead: Web-to-Lead enabled, "Require reCAPTCHA Verification" unchecked, and the Default Lead Creator's inbox for failure emails. Leave it off while the Zapier route is on, or each person will come in twice.
