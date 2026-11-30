# Ophthalmology MD lead landing page (DigiNerve)

Single-file, responsive lead page for Ophthalmology MD (Version 2.0), built on the exact structure, stylesheet and two-step OTP form flow of the live OBGYN lead page (`/lp/pg/obgyn-md-lead/`).

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Self-contained: CSS and images are inline. Use this one. |
| `variants/figma-structure-merge.html` | Earlier variant that follows the Ophthalmology Figma layout (dark hero, tile cards, spec list). Reference only. |

## What dev needs to wire

1. **Form backend.** The page posts to `<page path>/send-otp`, `<page path>/verify-otp` and `<page path>/submit-step-two`, same contract as the OBGYN lead page. Add these routes for the Ophthalmology URL.
2. **Fields sent.** `programSelected` (MD/MS, DNB, Post MD/MS), `pursuingYear`, `specialization` = `Ophthalmology`, `contentGroup` = `PostGrad`, plus the UTM and click-id fields. This differs from the OBGYN page, which sends the year as `specialization`; confirm the LeadSquared mapping with Tracking & Analytics before launch.
3. **Head scripts.** GTM, Meta Pixel, MoEngage and Clarity are loaded by the site layout, not by this file. The page only pushes `dataLayer` events: `step2_view`, `lead_capture`, `faq_view_more`, `generate_lead` (`form_id` = `ophthalmology_md_brochure`).
4. **Step 2 options** (MD/MS, DNB, Post MD/MS) are a proposal and need sign-off.

## Content status

- Numbers come from the live Ophthalmology product page (read 20 Nov 2026): 230+ hours, 415+ videos, 390+ notes, 6,000+ questions, 100+ OSCE stations, 700+ Key References, 290+ Diagnosis & Treatments, 150+ drug chart.
- No faculty count is stated (the live page says both 65+ and 55).
- No price, no competitor table.
- Testimonials are copied from the live product page.
- Images are the team's own Ophthalmology assets (app screens, printed-notes cover, Dr. Wise card, Chief Editor banner). The phone screenshot was edited: the user greeting and the time-bound "10% OFF / free printed notes" banner were replaced with a plain Ophthalmology MD Version 2.0 panel.
- Chief Editor credentials follow the supplied banner (DO, DNB, FRCOphth; Academic Director, Aravind Eye Care System). The master course register says DNB, FRCO and Director, so the content team should confirm which is current.
- Not used: the question-screen image (it shows an immunology question, not Ophthalmology).
- Open: one-line content-team confirmation of the Peyman's textbook line; Aravind logo clearance (logo not used); sample lecture video and sample notes preview are not in the page yet.
