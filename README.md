# Ophthalmology MD lead landing page (DigiNerve)

Single-file, responsive lead page for Ophthalmology MD (Version 2.0), built on the exact structure, stylesheet and two-step OTP form flow of the live OBGYN lead page (`/lp/pg/obgyn-md-lead/`).

## Files

| File | What it is |
|---|---|
| `ophthalmology-md/index.html` | The Ophthalmology page. Self-contained: CSS and images are inline. Use this one. |
| `index.html` | Hub page linking all pages (noindex). |
| `reference/obgyn-md-lead/` | The live OBGYN lead page (saved 30 Nov 2026) with its stylesheet and images. This is the architecture the Ophthalmology page follows. Serve the folder (for example `python -m http.server`) to view it; site head scripts were removed. |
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
- Testimonials are copied from the live product page, with the reviewers' supplied photos (square face crops).
- Images are the team's own Ophthalmology assets (app screens, printed-notes cover, Dr. Wise card, Chief Editor banner). The phone screenshot was edited: the user greeting and the time-bound "10% OFF / free printed notes" banner were replaced with a plain Ophthalmology MD Version 2.0 panel.
- Chief Editor credentials follow the supplied banner (DO, DNB, FRCOphth; Academic Director, Aravind Eye Care System). The master course register says DNB, FRCO and Director, so the content team should confirm which is current.
- Not used: the question-screen image (it shows an immunology question, not Ophthalmology).
- The sample lecture is the DigiNerve YouTube video `zW8lZNoHNv4` (glaucoma case, Dr N. Venkatesh Prajna); the thumbnail is the video's own.
- Open: one-line content-team confirmation of the Peyman's textbook line; Aravind logo clearance (logo not used); sample notes preview is not in the page yet.

## Architecture map (OBGYN reference to Ophthalmology page)

| Section | OBGYN reference | Ophthalmology page |
|---|---|---|
| Trust bar, nav | Same | Same, Ophthalmology copy |
| First fold | Light hero, brochure button, form lower on the page | Dark photo hero with the two-step form above the fold; same OTP flow |
| Stats strip | 6,000+ / 200+ / 420 / 285+ | 6,000+ / 100+ / 415+ / 230+ |
| Sample video | Yes | Yes (YouTube sample lecture) |
| Why you need this course (4 rows) | OBGYN rows | Same four-row pattern, Ophthalmology rows |
| Comparison table | Yes | Left out (no competitor comparisons) |
| Everything you practise with + printed notes | 9 tiles + notes card | 9 tiles + notes card |
| Faculty carousel | 8 editors | One card (Chief Editor); other faculty photos not supplied |
| Testimonials | 2 | 4, copied from the live product page |
| Lead form | Name, phone, email, consent, OTP, course and year | Same flow; course options MD/MS, DNB, Post MD/MS |
| About, FAQ, closing call to action, footer | Same | Same, Ophthalmology copy |

## A/B pair: Orthopedics and Pediatrics (added 1 Dec 2026)

| Page | Style | Path |
|---|---|---|
| Orthopedics MS | Same as the OBGYN lead page (light hero) | `orthopedics-ms/index.html` |
| Pediatrics MD (Residency) | Same as the Ophthalmology page (dark hero, form above the fold) | `pediatrics-md/index.html` |

Ophthalmology MD (moved 1 Dec 2026): https://mehulbhaliya.github.io/diginerve/ophthalmology-md/

Preview: https://mehulbhaliya.github.io/diginerve/orthopedics-ms/ and https://mehulbhaliya.github.io/diginerve/pediatrics-md/

Notes for the team:
- Pediatrics is built for the Residency product only. There are no testimonials (none supplied, none on the live page).
- Orthopedics: the banner numbers (6,000+ / 100+) are not used; the sample video title on YouTube says "UnderGrads", confirm it suits a PG page; the line about Dr Pandey's authored books needs content-team confirmation.
- Pediatrics: "10 years of PYQs" in the printed notes card and the step-2 course options need sign-off. The live page badge shows Version 1.
- Both pages use the same form endpoints and dataLayer events as the other pages (`specialization` = Orthopedics / Pediatrics, `contentGroup` = PostGrad).
- Orthopedics and Pediatrics are different courses, so comparing them is not a clean style test. For a clean test, build each course in both styles.

### Update 1 Dec 2026 (later)
- Orthopedics: CTA is "Get Course Guidance" everywhere (hero, sticky bar, form buttons). On mobile the first-fold image is Dr Vivek Pandey's banner. Testimonials are the five reviews on the live Orthopedics product page, with the reviewers' own photos (square face crops). The WhatsApp success message still mentions the brochure because that is what the shared backend sends; confirm with dev.
- Pediatrics: the "See the cases" row now shows the app's quiz screen, and the "Practise like the exam" row shows the test series screen. No testimonials: neither the Residency nor the Residency + SS live Pediatrics page has any.
- The Orthopedics banner carries "6,000+ questions / 100+ OSCEs", which does not match the page's own stats strip. Content team to confirm which numbers are current.

### Update 1 Dec 2026 (course PPT assets, reverted)
- The lecture-clip section built from the course PPTs was removed from all three pages (it looked odd). No `clips/` folders; every page is a single self-contained `index.html` again.
- Orthopedics testimonials now use the same swipe rail as Ophthalmology: dots on mobile, arrows and a counter on desktop.
- Ophthalmology lower form wording is "Get free course guidance", matching the other two pages.

### Update 1 Dec 2026 (Ortho desktop hero)
- Orthopedics desktop hero image is the app home screen with the "Test Series" chip. The supplied image was edited: the user greeting and the time-bound "10% OFF + free printed notes" text were removed, the "6,000+" chip now reads "5,750+" to match the stats strip, and the "OSCE Glaucoma" Continue Learning title was replaced with "Biomechanics of hip" (a title already visible in the same screen). Content team should confirm the edits are acceptable.

### Update 2 Dec 2026 (Pediatrics testimonials)
- Pediatrics now has three testimonials from the ads sheet (Dr. Raveendran, Dr. Sudipta Debnath, Dr. Surbhi Singhal) in the same swipe rail as Ophthalmology. No photos were supplied, so the cards use initials. One edit: an em dash in the second quote became a comma. The second quote says "Premium Course"; confirm that is the Residency product.

### Update 2 Dec 2026 (Ophthalmology first-fold copy)
- Headline is now "Know the theory. Still blank in the viva?" with the lead-in "Here is what closes the gap:" and four proof pills: Surgery, step by step / Real cases, not slides / 100+ OSCE stations / 6,000+ questions (numbers from the live Ophthalmology page). Desktop sub-line matches.
- Form heading is "Get your viva-ready plan", sub-line "Tell us your year. We map the course to your exam.", button "Show Me My Plan". Tracking names are unchanged (form_name stays "Get Course Guidance"). The nav button still says "Get Course Guidance".
- On a 375x812 phone the form button now ends at 801px, inside the first screen.

### Update 2 Dec 2026 (Ophthalmology fold copy, competitor-led rewrite)
- The "viva" headline was replaced after a read of the competitor ad research (Meta Ad Library, 26 Mar to 26 Sep 2026) and two live competitor pages. The long-running competitor ads name a plain situation ("Between OPD, duties & clinics... when are you supposed to revise?") or a concrete object; clever hooks and abstract lead-ins do not appear among them.
- Fold now: call-out "For MD and DNB Ophthalmology residents", headline "No time to study between OPD and OT?", pills Short exam videos / Surgery step by step / Real cases, not slides / OSCE stations (no numbers: they sit in the stats strip below). Form: "Get a plan that fits your duty hours", button "Get My Plan". Tracking names unchanged.

### Update 2 Dec 2026 (Ophthalmology fold: C.L.E.A.R. mnemonic)
- The "between OPD and OT" headline was dropped (it does not fit Ophthalmology). Fold is now: call-out "For MD and DNB Ophthalmology residents", problem headline "Not enough cases or surgeries to learn from?", lead-in "Learn it C.L.E.A.R. with DigiNerve", and five letter tiles: C Cases & surgery, L Live Classes, E Exam questions, A Ask Dr. Wise, R Rehearse OSCEs. Every tile maps to a feature on the live Ophthalmology page. Desktop shows the same tiles beside the Chief Editor line.
- Form: "Get your C.L.E.A.R. study plan", button "Get My C.L.E.A.R. Plan". Tracking names unchanged.
- Headline set to "Ophthalmology is visual. Your prep should be too." (keeps the specialty word; replaces the "cases or surgeries" question). Everything else in the fold is unchanged.
- Headline set to "You can't see every Ophthalmology case or surgery. The exam still asks about them." On mobile the headline is 24.5px with slightly tighter fold spacing so the form button still ends inside a 375x812 screen (802px).
- Fold text cut: headline "Can't see every Ophthalmology case? The exam still asks." (56 characters, was 82), lead-in "Learn it C.L.E.A.R.", form sub-line "Tell us your year. We'll map your plan." The form button now ends at 661px on a 375x812 screen.

### Update 2 Dec 2026 (Ophthalmology fold: headline and E.X.A.M.S.)
- Headline: "Learn Ophthalmology the way it's examined." Mnemonic changed from C.L.E.A.R. to E.X.A.M.S. so it matches the headline: E Exam questions, X eXamine real cases, A Ask Dr. Wise, M Mock OSCEs, S Surgery videos. Lead-in on mobile: "The DigiNerve way: E.X.A.M.S." The desktop sub-line spells out the five parts. Form: "Get your E.X.A.M.S. plan", button "Get My E.X.A.M.S. Plan". Live Classes no longer has a tile in the fold (it stays in the page body).
- Form button ends at 785px on a 375x812 screen.
- Mnemonic removed (features only). Fold now: call-out "For MD and DNB Ophthalmology residents", headline "Learn Ophthalmology the way it's examined.", four feature pills (Surgery videos, Real case lessons, Mock OSCEs, Exam-style questions), form "Get free course guidance", button "Get Course Guidance". Desktop sub-line: "Surgery videos, real case lessons, mock OSCEs and exam-style questions, taught by specialists." Form button ends at 775px on a 375x812 screen.
- Added the connector line "DigiNerve teaches it with:" between the headline and the four feature pills (mobile), and "DigiNerve teaches it with surgery videos, real case lessons, mock OSCEs and exam-style questions, led by specialists." as the desktop sub-line. Form button ends at 802px on a 375x812 screen.

### Update 2 Dec 2026 (Ophthalmology fold from the competitor research)
- Fold structure now: audience call-out, headline "Learn Ophthalmology the way it's examined.", one support line ("DigiNerve teaches it with surgery videos, real cases, mock OSCEs and exam-style questions."), the form, then the Chief Editor line under the form. The four feature pills were removed (mobile and desktop).
- Form title changed to "Talk to a counsellor, free" (the button stays "Get Course Guidance"). Tracking names unchanged.
- On a 375x812 phone the form button ends at 745px and the Chief Editor line starts at 782px, so part of it shows on the first screen.
- Not applied: one-field first step (needs backend confirmation), countdowns, discounts.
- The support line was replaced by buttons: lead-in "DigiNerve teaches it with:" and four chips (Surgery videos, Real cases, Mock OSCEs, Exam-style questions), on mobile and desktop. The form title "Talk to a counsellor, free" and the Chief Editor line stay. The form button ends at 792px on a 375x812 screen.
- Mobile fold spacing loosened: more room between the logo, call-out, headline, lead-in, chips and form (chip gap 10px, section gap 20px). The form button ends at 809px on a 375x812 screen.
- Polish from the competitor research: feature chips now carry an amber tick and a squarer, more solid look; the call-out is smaller; the form sub-line ("Tell us your year...") was dropped and a reassurance line sits under the button ("No payment needed. A counsellor will reach out."), as the competitor pages do. The whole form including that line now ends at 809px on a 375x812 screen.

### Update 2 Dec 2026 (Pediatrics fold, same as Ophthalmology)
- Fold structure matches the Ophthalmology page: call-out "For MD and DNB Pediatrics residents", headline "Learn Pediatrics the way it's examined.", lead-in "DigiNerve teaches it with:", four tick chips (Lectures with PYQs, Clinical cases, OSCE flashcards, QBank practice), form "Talk to a counsellor, free", the same button, and "No payment needed. A counsellor will reach out." under it. The Chief Editor line stays under the form. Every chip maps to a feature on the live Pediatrics page. On a 375x812 phone the whole form ends at 809px.
- Pediatrics fold now has a photo background like the Ophthalmology page: a stethoscope, baby mittens and a toy-block scene taken from the Pediatrics course PPT (the photo area only; slide text, logo and border were cropped out). It sits under a navy overlay with a text shadow on the call-out, headline and lead-in so they stay readable. Page size is about 590 KB.
- Pediatrics fold overlay darkened (navy layer now 80% to 91%, stronger text shadow) so the text reads clearly over the photo.

### Update 2 Dec 2026 (Ophthalmology feature blocks, PrepLadder-sized)
- The "How we help busy residents" section is now five feature blocks on mobile, each about 570 to 675px tall (PrepLadder's are about 648px): a 280px image on top, a problem chip, the title, a metric line and four tick bullets. The blocks stack normally on mobile (no sticky stacking). New OSCE block with a typographic "100+" panel (no screen image was available). Bullets come from the live page and the Ophthalmology course PPT (Recent Advances and Ophthalmic Trauma modules, 6 OSCE demonstration videos, 95+ OSCE flashcards). The Dr. Wise block has three bullets because only three are verified.
- OSCE block removed (it had no screen image). Four feature blocks remain; the OSCE line is a bullet again under "Practise the way you'll be examined" ("100+ OSCE stations: 6 videos and 95+ assessment-format stations"), replacing the "700+ Key References" bullet there.
- Feature block images resized to fit: the two tablet screenshots (video index, tests) were trimmed to the tablet itself (the empty pale margin was part of the image file) and the image area now follows each image's own shape instead of a fixed 280px box. Mobile blocks are now about 505 to 620px tall (images about 215 to 225px).

### Update 2 Dec 2026 (Pediatrics feature blocks, same as Ophthalmology)
- The Pediatrics "How we help busy residents" section now uses the same four PrepLadder-sized blocks: image on top, problem chip, title, metric line, four tick bullets. Mobile heights are about 585 to 620px, images about 215 to 225px, blocks stack normally (no sticky stacking). The three tablet screenshots were trimmed to the tablet. Bullets come from the live Pediatrics page and the Pediatrics course PPT: 450+ lecture notes with 10 years of university PYQs; compiled PYQ PDFs; 1,400+ PYQs; 260+ OSCE flashcards; 200+ DxTx cases with 300+ Nelson flowcharts and tables; 415+ drug entries; 900+ key references; Dr. Wise with 30+ books including 12 IAP publications; Live Classes; concise e-notes.

### Update 2 Dec 2026 (Ophthalmology: fewer repeats, tighter headings)
- Removed the "Everything you practise with" box grid (it repeated the stats strip and the feature blocks). The printed notes card stays on its own. Removed the two lead lines under the faculty and testimonial headings.
- Headings tightened: "Sample lecture / Watch a lecture first", "Your faculty / Meet your Chief Editor", "Resident reviews / What residents say". The page is about 8,300px tall on mobile.
- Pediatrics: same cleanup as Ophthalmology. The "Everything you practise with" box grid and the two lead lines are gone; the printed notes card stays; headings are now "Sample lecture / Watch a lecture first", "Your faculty / Meet your Chief Editor" and "Resident reviews / What residents say". The page is about 8,600px tall on mobile.
- Second form header (Ophthalmology and Pediatrics): now the title "Talk to a counsellor, free" plus one line, "Share your details and we'll map your plan." The "Fill this form..." line and the "Our counselling team will reach out to you soon." line were removed.
- Lower form (Ophthalmology and Pediatrics): the card no longer repeats "Talk to a counsellor, free" in step 1, because the section heading above already says it. Steps 2 and 3 still show their own card titles ("Almost done, one last step", "You're all set"). The top form keeps its title.
- "Everything you practise with" is back on Ophthalmology and Pediatrics with only the six boxes the stats strip does not already show. Ophthalmology: Surgical technique videos, 290+ Diagnosis & Treatments, 150+ drug chart entries, Ask Dr. Wise, 700+ Key References, Regular Live Classes. Pediatrics: 1,400+ previous year questions, 200+ Diagnosis & Treatments, 415+ drug chart entries, Ask Dr. Wise, 900+ Key References, Regular Live Classes. The Live Classes box, hidden on mobile before to keep an even grid of eight, now shows. The printed notes card follows the boxes.
- Pediatrics testimonials now carry photos instead of initials: Dr. Raveendran = the man with glasses, Dr. Sudipta Debnath = the selfie, Dr. Surbhi Singhal = the woman in the white coat. The name-to-photo mapping for the two men was my assumption from the order and the names, so it needs a check. The selfie carries a Gemini sparkle mark in the original file (cropped out of the face crop); confirm all three are the reviewers' own photos with their consent.
- Closing section button (Ophthalmology and Pediatrics): "Get Course Guidance" is now the same amber as the other CTAs (it was blue).

### Update 2 Dec 2026 (Preview notes button)
- All three pages (Ophthalmology, Pediatrics, Orthopedics) now have a "Preview notes" button in the printed notes card. It opens `sample-notes.pdf` in a new tab and pushes a `notes_preview` dataLayer event.
- The PDF is a placeholder: "A Clinical Approach to a Child with Intellectual Disability" (10 pages, Pediatrics topic, DigiNerve notes). Replace `sample-notes.pdf` in each page folder with the real specialty notes when the content team sends them (same file name, nothing else to change). Until then the Ophthalmology and Orthopedics pages preview an off-specialty sample.

- 2026-12-02 Pediatrics fold: call-out "For residents and SS aspirants", headline "Preparing for Pediatrics MD, NEET SS or INI SS? Start here." (mobile h1 25px so the form ends at 798px).
- 2026-12-02 Pediatrics fold: "Start here." moved to its own third line; mobile fold spacing tightened so the form still ends at 808px.
- 2026-12-02 Orthopedics: same research-led polish as Ophthalmology and Pediatrics, keeping the OBGYN-style layout and no form in the first fold. New headline "Preparing for Orthopedics MS, NEET SS or INI SS? Start here.", four tick chips, trimmed block images with verified Ortho bullets, six non-repeating tiles, shorter headings, "Talk to a counsellor, free" lower form header.
- 2026-12-02 Orthopedics banner image: stat tiles changed from 6,000+ questions / 100+ OSCEs to 5,750+ questions / 430+ OSCEs to match the stats row. CTA colours unchanged.
- 2026-12-02 Orthopedics mobile fold: photo background (AI-generated orthopedic desk scene, no text or people) with the same navy overlay as Ophthalmology and Pediatrics. Desktop unchanged.
- 2026-12-02 Notes "Preview notes" now opens an on-page viewer (modal with page images from notes-preview/) on Ophthalmology, Pediatrics and Orthopedics instead of a new tab. When the real notes PDF arrives, re-render it: pdftoppm -r 80 -jpeg <pdf> <page>/notes-preview/p and update the image count.
- 2026-12-02 Removed the "Your faculty / Meet your Chief Editor" section from Ophthalmology and Orthopedics (the About section still names the Chief Editor). Pediatrics: that section is now "Your faculty / Meet your editors" with the Chief Editor plus 14 section cards (18 editors) from the Section Editors List, Pediatrics sheet.
- 2026-12-02 Pediatrics section editors now scroll sideways like the testimonials (dots on mobile, arrows and a count on desktop, three cards visible on desktop).
- 2026-12-02 Pediatrics editors: Chief Editor is now the first card of the same swipe rail, followed by 14 section cards, each editor with a photo (13 official photos from the DigiNerve Pediatrics course page; initials for Dr Dheeraj Shah, Dr Rakesh Lodha, Dr Siddarth Ramji, Dr Sushil Kabra and Dr Narendra Bagri, who have no photo on that page).
- 2026-12-02 Feature block images replaced with the new app screens: Ophthalmology (video index, test series, clinical case question), Pediatrics (video index, test series, quiz question), Orthopedics (video index, question screen).
- 2026-12-02 Pediatrics editors: section titles removed; one centered card per person (photo, name, credentials) in the same rail, Chief Editor first. Dr Rakesh Lodha now appears once.
- 2026-12-02 Pediatrics editors without a photo now show a doctor icon avatar instead of initials.
- 2026-12-02 Pediatrics testimonials: replaced the reworded quotes with the learners' own words from the official DigiNerve testimonials page (Dr. Raveendran, Dr. Sudipta Debnath), shortened by dropping whole sentences, marked with an ellipsis. Removed the Surbhi Singhal quote because no public source was found.
- 2026-12-02 Pediatrics testimonials shortened further (still the learners' own words).
- 2026-12-02 Pediatrics numbers now follow the combined course page (Pediatrics Residency + SS, Version 2): 550+ hours, 745+ topics, 5,600+ QBank, 600+ recalls, 1,490+ key references, NEET SS-pattern tests; FAQ and page title updated. Ophthalmology numbers verified against the live course page; drug chart corrected from 150+ to 155+.
- 2026-12-02 Pediatrics logo: swapped to the combined "Pediatrics Residency + SS (NEET SS + INI SS)" logo from the Pediatrics PPT (white-text version for the dark fold). Not yet confirmed by the design team; the Logo Registry still has no Pediatrics logos.
- 2026-12-02 Pediatrics logo: fixed the "(NEET SS + INI SS)" text on the red band so it stays white and visible on the dark fold.
- 2026-12-02 Pediatrics video block: bullets cut from 4 to 3 and shortened.
- 2026-12-02 Feature block bullets shortened to 2-3 per block on Ophthalmology, Pediatrics and Orthopedics.
- 2026-12-02 Orthopedics: fixed the hero/nav/sticky/closing CTAs (scrollToEl was undefined, so clicks threw an error); they now scroll to the form. Desktop hero now has the photo background with a dark overlay.
- 2026-12-02 Headline test variants removed (not approved). Pediatrics and Ophthalmology keep their headlines; the call-out line above the headline is now a white pill with a green dot, same wording.
- 2026-12-02 Ophthalmology pill now reads "For MD and DNB residents".
- 2026-12-02 Pediatrics fold spacing loosened (logo, pill, headline, chips); form sits a little lower, button still inside the first screen at 375x812.
- 2026-12-02 Ophthalmology fold spacing loosened the same way as Pediatrics; whole form still ends at 806px at 375x812.
- 2026-12-02 Ophthalmology mobile course logo enlarged (about 36px to 46px tall); form still fits the first screen.
- 2026-12-02 Orthopedics fold line under the banner now reads "Built on Essential Orthopedics: Principles and Practice and Campbell's Operative Orthopedics" (source: the course PPT chief editor slide).
- 2026-12-02 Orthopedics desktop hero button is now amber like the other pages. Pediatrics: Dr. Surbhi Singhal testimonial restored (received from the learner, not yet on the website); wording is the version from the Pediatrics ads doc.
- 2026-12-02 PENDING: Dr. Surbhi Singhal Pediatrics testimonial (photo saved as img4/p_t_surbhi.jpg in the scratchpad build files) is held off the page until her original wording is confirmed and it appears on the DigiNerve testimonials page.
- 2026-12-02 NEW PAGES: /medicine-md/, /dermatology-md/ and /surgery-residency-ss/ built from the Pediatrics page. Numbers and editors from each live course page and the course PPT; no testimonials for Medicine and Surgery (none public); no notes preview (no sample notes yet). Hub updated.
- 2026-12-02 Medicine, Dermatology and Surgery pages: first fold reworked Ortho-style with the form plus a chief editors banner placeholder; single-editor chip removed from the fold; feature block images replaced with placeholders until the designs are ready; editors rail centred when it has few cards.
- 2026-12-02 Medicine, Dermatology and Surgery first fold: feature chips are back on mobile and the chief editors banner placeholder sits under them (Ortho order), with the form below. Form button now ends about 80px below the 812px line.
- 2026-12-02 Medicine, Dermatology and Surgery first fold spacing evened out (logo, pill, headline, chips, banner, form).
- 2026-12-02 Medicine, Dermatology and Surgery: chief editors banner placeholder is mobile only (hidden on desktop).
- 2026-12-02 Medicine, Dermatology and Surgery: Dr. Wise banner image restored in the fourth feature block; the other three blocks stay placeholders.
- 2026-12-02 Course logos: Pediatrics now uses the official combined lockup (`Creative Builder Kit/peds/lk_comb_white.png`); Ophthalmology uses the registered "Updated / Ophthalmology MD / Version 2.0" lockup (Logo Reference), recoloured white for the dark fold, so the "Updated" tag is back.
- 2026-12-14 Sample lecture videos and sample notes replaced on all three pages: Ophthalmology = Fungal Keratitis (Dr N. Venkatesh Prajna, youtu.be/1S9LVzdXGpw, 10-page notes), Pediatrics = Fever of Unknown Origin (Dr Piyush Gupta, youtu.be/kCI0C-_6-FU, 12-page notes), Orthopedics = Fluorosis (Dr Vivek Pandey, youtu.be/NzYsBmHDdp4, 4-page notes). Video thumbnails come from YouTube; notes open in the on-page viewer.
- 2026-12-21 Orthopedics headline changed to "Preparing for Orthopedics MS or Super Speciality (FNB)? Start here." Orthopedics has no SS entrance exam, so NEET SS and INI SS wording is removed.
