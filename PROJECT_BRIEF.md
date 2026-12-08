PROJECT_NAME: salty-paws-animal-hospital
REPO_NAME: salty-paws-animal-hospital-site
CLIENT_NAME: Salty Paws Animal Hospital
CLIENT_TYPE: Veterinary Hospital & Companion-Animal Care
CLIENT_CITY: Flagler Beach, FL
CLIENT_ADDRESS: 208 N 2nd St, Flagler Beach, FL 32136
CLIENT_URL: https://saltypawsanimalhospital.com/
CLIENT_EMAIL: saltypawsanimalhospital@gmail.com
CLIENT_PHONE_PRIMARY: (386) 439-2200
CLIENT_PHONE_TEXT: (386) 270-4793
WHATSAPP_NUMBER: 13864392200
LANGUAGE: English

CURRENT_SITE_WEAKNESSES:
- Older template (Copyright 2018) with repeated navigation/headers and duplicate "Experienced Veterinarians" blocks that make scanning difficult on mobile and desktop.
- Services, FAQs, and appointment request paths are not organized into a clear, modern flow that converts local pet owners into booked appointments.

BUSINESS_DETAILS:
- Reputation: Strong local reputation on Google Maps in Flagler Beach, FL; welcoming, compassionate team treating pets like family.
- Hours:
  - Monday – Saturday: 8:00 AM – 6:00 PM
  - Sunday: Closed
- Services & Highlights:
  - Preventive & Wellness Care (personalized health plans across life stages)
  - Veterinary Care & Experienced Veterinarians / Caring Support Team
  - Online Pharmacy & Home Delivery (including compounded medications)
  - Clear New Patient & Service FAQ section
- After-Hours Emergency Contacts:
  - Allied Veterinary Specialists (AVS): (386) 287-6500
  - St. Augustine Regional Veterinary Emergency Center (SARVEC): (904) 797-5770

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Crawl `https://saltypawsanimalhospital.com/` during `client-research` to inspect/download any real logo or clinic photos into `public/images/client/` and mark every asset truthfully as `[REAL]` or `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md`.
- Build a clean, modern, coastal-inspired veterinary hospital website in `public/` (`public/index.html` + `public/data/content.json`) with clear service cards, an interactive FAQ accordion, prominent click-to-call `(386) 439-2200` and text/SMS `(386) 270-4793` options, an interactive Appointment Request form (routing to WhatsApp `13864392200` or direct inquiry), and Google Maps for `208 N 2nd St, Flagler Beach, FL 32136`.
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://salty-paws-animal-hospital.pages.dev` — NEVER `*.workers.dev`).
- Create Gmail outreach draft to `saltypawsanimalhospital@gmail.com` strictly following `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md` (highlighting their strong Flagler Beach reputation, gently noting how an older/cluttered site makes services and appointment requests harder to navigate, presenting `https://salty-paws-animal-hospital.pages.dev` with clear services, FAQs, and appointment flow, honestly disclosing photo sources, zero em-dashes/bullets/pricing/admin mentions, and using the fixed Anis / Anixis signature).
