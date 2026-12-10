# Kairali Ayurvedic Products — Product Launch & B2B Partnership Emailer

Production-ready HTML and plain-text email campaign announcing Kairali's four new Ayurvedic wellness essentials and driving **Retailer** and **Distributor** partnership enquiries.

---

## Directory Structure

```text
emailer/
├── email.html       # Production table-based HTML email (inline CSS, MSO/VML Outlook support, zero JS)
├── email.txt        # Plain-text fallback version
├── index.html       # Interactive browser preview (Desktop 600px, Mobile 375px, Dark Mode, Plain Text)
├── email.css        # Preview-only styling for index.html (not referenced by email.html)
├── assets/
│   ├── kairali-logo.png             # Retina PNG logo (Outlook/Gmail safe — avoids SVG)
│   ├── hero-collection-banner.jpg   # 1200x480 composite hero featuring all 4 original packages
│   ├── veda-fresh.jpg               # 560x440 product card image
│   ├── vaa-oil.jpg                  # 560x440 product card image
│   ├── triphala-tablets.jpg         # 560x440 product card image
│   └── kizhi-potli.jpg              # 560x440 product card image
└── README.md
```

---

## Previewing Locally

From the project root (`/product_launch`):

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/emailer/` in your browser to test:
- **Desktop (600px)** and **Mobile (375px)** responsive stacking
- **Dark Mode** readability preview
- **Plain-Text** version
- **End-to-end CTA handoff**: clicking **RETAILER ENQUIRY** or **DISTRIBUTOR ENQUIRY** in the preview opens the local landing page with `?type=retailer#business-enquiry` or `?type=distributor#business-enquiry` automatically preselected.

---

## Sending Instructions (Production ESP Deployment)

1. **Host Email Images on HTTPS CDN:**
   Upload all 6 files from `emailer/assets/` to **Shopify Admin → Content → Files** (or your ESP media library: Klaviyo, Mailchimp, Zoho Campaigns, Brevo, or Shopify Email).
   - For immediate local browser previewing, `email.html` currently uses `src="assets/..."`.
   - Before sending through your ESP, run a single Find & Replace in `email.html`: replace `src="assets/` with `src="https://www.kairaliproducts.in/cdn/shop/files/` (or your ESP's absolute HTTPS image base URL).
2. **Verify Landing Page URL:**
   Confirm `https://www.kairaliproducts.in/pages/new-arrivals` is live before sending.
   - Retailer Enquiry CTA: `.../pages/new-arrivals?type=retailer&utm_source=email&utm_medium=email&utm_campaign=kairali_new_product_launch&utm_content=retailer_cta#business-enquiry`
   - Distributor Enquiry CTA: `.../pages/new-arrivals?type=distributor&utm_source=email&utm_medium=email&utm_campaign=kairali_new_product_launch&utm_content=distributor_cta#business-enquiry`
3. **Replace Unsubscribe Merge Tag:**
   Replace `{{unsubscribe_url}}` in `email.html` and `email.txt` with your ESP's unsubscribe token:
   - **Shopify Email**: `{{ unsubscribe_url }}`
   - **Mailchimp**: `*|UNSUB|*`
   - **Klaviyo**: `{% unsubscribe_link %}`
   - **Zoho Campaigns**: `$[LI:UNSUBSCRIBE]$`
4. **Paste Both Versions:**
   Upload `email.html` as the HTML body and `email.txt` as the plain-text part.
   - **Recommended Subject:** `Introducing Four New Ayurvedic Wellness Essentials | Kairali`
   - **Preheader:** Already embedded at the top of `email.html`.

---

## Email Client Form Support Matrix & AMP for Email Notes

Because major email clients handle native HTML `<form>` elements differently, `email.html` uses a **two-layer progressive-enhancement strategy**:
1. A visually integrated warm ivory enquiry form panel (`method="get"` targeting `https://www.kairaliproducts.in/pages/new-arrivals#enquiry-form`) that passes pre-filled parameters in clients supporting native forms.
2. Universally compatible fallback CTAs (`BECOME A RETAILER`, `BECOME A DISTRIBUTOR`, each product's `ENQUIRE NOW`, and `OPEN ENQUIRY FORM`) that work in **100%** of email clients and automatically preselect the exact product and/or enquiry type on the hosted landing page.

| Email Client | Layout & Images | Product / Partner CTAs | Inline `<form>` Support | Recommended User Path |
| :--- | :--- | :--- | :--- | :--- |
| **Apple Mail (macOS / iOS)** | Full support + Gelasio/Roboto web fonts | 100% supported | Supported (opens browser with prefilled query params) | Inline form or `OPEN ENQUIRY FORM` |
| **Gmail (Web / iOS / Android)** | Full support (inline CSS, <25 KB) | 100% supported | Partial / displays warning or blocks `<form>` submission | `ENQUIRE NOW` / `BECOME A RETAILER` / `OPEN ENQUIRY FORM` |
| **Outlook Desktop (Windows)** | Full support via MSO tables & VML buttons | 100% supported | Strips `<form>` / `<input>` controls | `ENQUIRE NOW` / `OPEN ENQUIRY FORM` (VML button) |
| **Yahoo Mail / Outlook.com** | Full support | 100% supported | Inconsistent | `OPEN ENQUIRY FORM` |

### Optional AMP for Email (`⚡4email`) Roadmap (Gmail / Yahoo Interactive Forms)
If Kairali later wants true zero-redirect form submission directly inside Gmail:
1. Register your sending domain with Google AMP for Email (`ampforemail.whitelisting@gmail.com`) with passing **SPF, DKIM, and DMARC**.
2. Add a third `text/x-amp-html` MIME part in your ESP containing `<form method="post" action-xhr="https://api.kairaliproducts.in/v1/business-enquiries">`.
3. Configure the backend API to return the required `AMP-Access-Control-Allow-Source-Origin` CORS header.
Until sender registration and a live CORS-enabled backend exist, keeping the hosted landing page form + inline progressive fallback guarantees zero lost leads and zero false confirmations.

### Testing Limitation Disclosure
Automated layout, image, link, product/type preselection, and dark-mode verification was performed in **headless Chromium** at desktop (`600px`) and mobile (`375px`) viewports. Because live third-party inbox rendering services (Litmus / Email on Acid) and native Outlook Windows / Apple Mail clients are not available in this local environment, send a final seed test to Gmail, Outlook Desktop, and Apple Mail from your ESP before dispatching to the full list.
