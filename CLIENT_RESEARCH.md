# Client Research — Salty Paws Animal Hospital

**Project:** salty-paws-animal-hospital
**Repo:** salty-paws-animal-hospital-site
**Client:** Salty Paws Animal Hospital
**Type:** Veterinary Hospital & Companion-Animal Care
**Location:** 208 N 2nd St, Flagler Beach, FL 32136
**Website:** https://saltypawsanimalhospital.com/
**Language:** English

---

## 1. Source Inspection

Crawled the following pages of the live GoDaddy Website Builder site (Copyright 2018 in the footer):

| Page | URL | Notes |
|---|---|---|
| Home | https://saltypawsanimalhospital.com/ | Hero collage, services teasers, phone-only CTA |
| About Us | https://saltypawsanimalhospital.com/about-us | Team roster + 4 doctor bios |
| Services | https://saltypawsanimalhospital.com/services | 10 service blocks, heavily duplicated headings |
| Useful Information | https://saltypawsanimalhospital.com/useful-information | Single link out to Veterinary Partner articles |
| Reviews | https://saltypawsanimalhospital.com/reviews | Empty page, no reviews embedded |
| Contact | https://saltypawsanimalhospital.com/contact | Address / phone |

Confirmed weaknesses: duplicated navigation blocks, repeated "Anesthetic Dentistry" / "Heather M." style headings caused by the builder's card templates, no appointment request flow, no embedded map, no service FAQ.

## 2. Extracted Business Details

- **Phone:** (386) 439-2200 → `tel:3864392200`
- **Text / SMS:** (386) 270-4793 → `sms:3862704793`
- **Email:** saltypawsanimalhospital@gmail.com (published on the Contact page)
- **Hours:** Monday–Saturday 8:00 AM – 6:00 PM, Sunday closed
- **Address:** 208 N 2nd St, Flagler Beach, FL 32136
- **Facebook:** https://www.facebook.com/people/Salty-Paws-Animal-Hospital/61554049362336/
- **Instagram:** https://www.instagram.com/saltypawsanimal
- **After-hours emergency:**
  - Allied Veterinary Specialists (AVS) — (386) 287-6500
  - St. Augustine Regional Veterinary Emergency Center (SARVEC) — (904) 797-5770

### Doctors (verbatim bios summarised, all real staff)
- **Dr. Carrie Coffey** — DVM, University of Florida 2011. Surgery, dental surgery, client education, disaster response.
- **Dr. Heather Rogers** — DVM, University of Florida 2011. Fear Free certified, disaster medicine, low-stress visits.
- **Dr. Lauren Peter** — DVM, University of Florida 2025. Shelter Medicine certificate, Fear Free certified, surgery.
- **Dr. Sophie Schecter** — DVM, University of Florida 2016. Dermatology, dentistry, internal medicine, preventive care.

### Care team (real roster from About page)
Dayna (Client Care Coordinator), Grace, Heather M., Kimberly, Nicholas (Client Service Representatives), Courtney W. (Practice Manager / Assistant Manager / Veterinary Technician), Alex (Head Veterinary Technician), Nina (Lead Surgery Technician), Alisha, Aliya, Catherine (Technician Assistant), Desirae, Heather R., Jesmarie, Julia, Kate, Lucy, Skylar, Zariah (Veterinary Technicians).

### Services (real, from the Services page)
Medicine & advanced diagnostics (ultrasound, radiography), Anesthetic Dentistry, Non-Anesthetic Dental Cleaning, Onsite Laboratory, Pain Management (medication, laser therapy), Puppy/Kitten Care, Emergency Medicine, Surgery (spays, neuters, soft tissue), Senior Pet Care, On Site Pharmacy, Health Certificates, Fear Free handling. Home delivery and compounded medications are promoted on the homepage.

## 3. Brand System

- **Primary teal:** `#2AA3AD` (site theme colour, logo paw)
- **Deep teal:** `#1D7D85` (link hover / dark accent)
- **Ink / slate:** `#3F4548` (logo wordmark grey)
- **Sand background:** `#F7F4EC`
- **Sea foam:** `#D9FAFE` (builder's soft panel colour)
- **Typography:** Gentium Basic (serif headings & body on the live site) + Dancing Script accent. Prototype keeps Gentium Basic for headings, adds Inter for legible UI body text.
- **Logo:** horizontal teal paw + "SALTY PAWS Animal Hospital" wordmark, transparent PNG.

## 4. Asset Verification Table

All files live in `public/images/client/`. Every file below was downloaded from the client's own GoDaddy media library (`img1.wsimg.com/isteam/ip/6142a077-...`), i.e. published by Salty Paws Animal Hospital.

| File | Tag | What it is | Source |
|---|---|---|---|
| `logo.png` | **[REAL]** | Official Salty Paws logo, transparent PNG | `.../logo/f73a632b-4640-48fb-8733-de508ae520ff.png` |
| `hero-collage.jpg` | **[REAL]** | Client-made collage of patients + their Flagler Beach building | `.../BeFunky-collage3.jpg` (og:image) |
| `dog-phone.jpg` | **[REAL]** | Client photo used on their "call us" block | `.../Dog phone.jpg` |
| `online-pharmacy.png` | **[REAL]** | Client's online pharmacy icon (vet + cat line art) | `.../online pharm.png` |
| `surgery.jpg` | **[REAL]** | Client surgery / procedure photo | `.../Surgery.jpg` |
| `team-schecter.jpg` | **[REAL]** | Dr. Sophie Schecter holding a terrier mix (matches bio: Keira) | `.../Schecter.jpg` |
| `team-alex.jpg` | **[REAL]** | Staff portrait, Alex | `.../Alex.jpg` |
| `team-alisha.jpg` | **[REAL]** | Staff portrait, Alisha | `.../Alisha.jpg` |
| `team-aliya.jpg` | **[REAL]** | Staff portrait, Aliya | `.../Aliya.jpg` |
| `team-catherine.jpg` | **[REAL]** | Staff portrait, Catherine | `.../Catherine.jpg` |
| `team-dayna.jpg` | **[REAL]** | Staff portrait, Dayna | `.../Dayna2.jpg` |
| `team-grace.jpg` | **[REAL]** | Staff portrait, Grace | `.../Grace.jpg` |
| `team-zariah.jpg` | **[REAL]** | Staff portrait, Zariah | `.../Zariah2.jpg` |
| `clinic-1.jpg` | **[REAL]** | Team member in clinic hallway (about gallery) | `.../IMG_5833.jpeg` |
| `clinic-2.jpg` | **[REAL]** | Team member in clinic hallway (about gallery) | `.../IMG_6041.jpeg` |
| `clinic-3.jpg` | **[REAL]** | Team member in clinic hallway (about gallery) | `.../IMG_6043.jpeg` |
| `clinic-4.jpg` | **[REAL]** | Team member in clinic hallway (about gallery) | `.../IMG_6331.jpeg` |
| `clinic-5.jpg` | **[REAL]** | Team member in clinic hallway (about gallery) | `.../IMG_6373.jpg` |
| `care-1.jpg` | **[REAL]** | Technician examining a goldendoodle on the floor | `.../fb_1115902992534800_1536x2048.jpg` |
| `care-2.jpg` | **[REAL]** | Client care photo from the Services page | `.../fb_922674441857657_720x960.jpg` |

**Generic stock used: none.** Every image shipped in the prototype is the client's own asset. The GoDaddy stock library images (`isteam/stock/...`) present on the old site were deliberately **not** reused. No Unsplash/Wikimedia placeholders were needed because the client already had sufficient real photography.

## 5. Prototype Decisions

- Replaced the duplicated builder blocks with one clear service grid, one pharmacy feature, one team block, one FAQ accordion.
- Added an interactive appointment request form that composes a WhatsApp message to the clinic's published WhatsApp number, with click-to-call and click-to-text fallbacks.
- Added embedded Google Map, structured hours table, and a separate always-visible after-hours emergency panel.
- No `public/admin.html` created (deferred to `/add-admin`).
