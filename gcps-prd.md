

# Comprehensive PRD: Garden City Public School — Website Revamp 2026

---

## PART A: NON-TECHNICAL PRD

---

### 1. Executive Summary

**Project Title:** GCPS Website Revamp — NEP 2026 Compliant Digital Platform

**Client:** Garden City Public School (gardencitypublicschool.com)

**Objective:** Transform the current static/legacy school website into a modern, NEP 2020/2026-compliant, accessible, and performant web application that serves students, parents, teachers, and administrators — all within a ₹5,000 budget leveraging AI-powered agentic development.

**Current State Analysis of gardencitypublicschool.com:**

| Area | Current State | Problem |
|------|--------------|---------|
| **Design** | Outdated Bootstrap/static HTML, inconsistent typography, poor mobile experience | Looks unprofessional, high bounce rate |
| **Performance** | Unoptimized images (some >2MB), no lazy loading, render-blocking CSS/JS | Lighthouse score likely <40 |
| **Content Architecture** | Flat page structure, no hierarchy, content dumped as PDFs | Poor discoverability, not crawlable |
| **Admissions** | PDF download → print → fill → submit physically or basic Google Form | Zero digital workflow, parent frustration |
| **Academics Info** | Static text pages for curriculum, no mapping to NEP competencies | Non-compliant with 2026 standards |
| **Accessibility** | No alt-texts, no ARIA, no keyboard navigation, no language toggle | Excludes differently-abled users, fails WCAG |
| **SEO** | Missing meta tags, no structured data, no sitemap.xml | Poor search visibility |
| **Security** | Likely no SSL properly configured, no CSP headers, exposed admin paths | Vulnerable to attacks |
| **Mobile** | Partially responsive at best, hamburger menu broken on some pages | 70%+ traffic is mobile in India |
| **Compliance** | No privacy policy, no data handling disclosure, no POCSO compliance page | Legal risk |

---

### 2. Stakeholder Analysis

```
┌─────────────────────────────────────────────────────────────────┐
│                     STAKEHOLDER MAP                              │
├──────────────┬──────────────────────┬───────────────────────────┤
│  Stakeholder │     Primary Need     │     Key Frustration       │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Parents     │ Admission info,      │ Can't find info easily,   │
│  (Prospect)  │ fee structure,       │ have to call/visit for    │
│              │ school reputation    │ basic queries             │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Parents     │ Circulars, events,   │ Missed communications,    │
│  (Existing)  │ child's updates      │ PDF overload              │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Students    │ Homework, resources, │ No digital presence       │
│              │ achievements         │ for students              │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Teachers    │ Upload content,      │ Depend on admin for       │
│              │ manage updates       │ every website change      │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Admin Staff │ Manage admissions,   │ Manual data entry,        │
│              │ publish content      │ no CMS, depend on vendor  │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Management/ │ School branding,     │ Website doesn't reflect   │
│  Owners      │ compliance, growth   │ school quality            │
├──────────────┼──────────────────────┼───────────────────────────┤
│  Karnataka   │ NEP compliance,      │ School website lacks      │
│  Education   │ mandatory disclosure │ mandatory disclosures     │
│  Department/ │                      │                           │
│  Govt Auth   │                      │                           │
└──────────────┴──────────────────────┴───────────────────────────┘
```

---

### 3. NEP 2020 / 2026 Education Standards Compliance Requirements

The National Education Policy 2020 mandates several digital and pedagogical reforms with key milestones landing in 2025-2026:

#### 3.1 Mandatory Website Disclosures (Karnataka State Board Requirements)

```
MANDATORY PAGES (Karnataka State Board Compliance):
├── School Information
│   ├── SRN (School Registration Number) & validity
│   ├── Trust/Society registration certificate
│   ├── State Government recognition certificate
│   ├── Affiliation certificate (if applicable)
│   ├── Building safety certificate (with validity date)
│   ├── Fire safety certificate
│   ├── DEO (District Education Officer) certificate
│   ├── NOC from Gram Panchayat/Nagar Nigam
│   ├── Land certificate/lease deed
│   └── Fee structure (class-wise, component-wise breakdown)
│
├── Academic Information
│   ├── Staff details (Name, Qualifications, Experience)
│   ├── Principal details (Qualifications & experience)
│   ├── Student-teacher ratio by class
│   ├── Academic calendar
│   ├── School Management Committee/Governing Body details
│   ├── Textbooks & reference materials used
│   ├── Exam results (Class 10 board exam results for last 3 years)
│   ├── Pass percentage and top scorers
│   └── Details of co-curricular activities
│
├── Infrastructure & Facilities
│   ├── Total campus area (sq. meters)
│   ├── Classrooms & facilities by class
│   ├── Science & computer labs with inventory
│   ├── Library details (size, books, subscriptions)
│   ├── Sports facilities (indoor/outdoor)
│   ├── Auditorium/assembly hall capacity
│   ├── Parking & transport facilities
│   ├── Drinking water & sanitation facilities
│   ├── Disability-friendly infrastructure
│   └── Medical room & health services
│
└── Compliance & Safety Documents
    ├── Self-declaration certificate
    ├── POCSO (Protection of Children from Sexual Offences) declaration
    ├── Anti-bullying & discipline policy
    ├── Child safety & protection policy
    ├── Grievance redressal mechanism & contact
    ├── Parent-teacher association (PTA) details
    ├── Data protection & privacy policy
    ├── COVID-19 health & safety protocols (if applicable)
    └── Teacher recruitment procedure
```

#### 3.2 NEP 2026 Pedagogical Requirements (Website Representation)

| NEP Mandate | Website Feature |
|-------------|----------------|
| Competency-Based Education (CBE) | Curriculum pages showing learning outcomes, not just syllabus |
| Foundational Literacy & Numeracy (FLN) | Dedicated section for Pre-Primary & Classes 1-3 |
| 5+3+3+4 Structure | Academic pages restructured: Foundational/Preparatory/Middle/Secondary |
| Holistic Progress Card | Explain 360° assessment philosophy (not just marks) |
| Multilingual Education | Website in English + Hindi + Regional language (minimum 2) |
| Vocational Exposure | Page for skill-based/vocational programs (from Class 6) |
| Art-Integrated Learning | Gallery/showcase of art-integrated projects |
| Inclusive Education | Accessibility, special needs provisions documented |
| Digital & 21st Century Skills | Technology/coding/digital literacy program pages |
| Bagless Days & Experiential Learning | Events section highlighting these initiatives |

---

### 4. Feature Requirements (Prioritized — MoSCoW)

#### 4.1 MUST HAVE (P0) — Launch Blockers

| # | Feature | Description | User |
|---|---------|-------------|------|
| F01 | **Responsive Modern Homepage** | Hero section with school video/image carousel, quick stats (students, teachers, years), CTAs for admission & contact | All |
| F02 | **About Section** | Vision, Mission, Values, Principal's message, Management team, History/Timeline | All |
| F03 | **Academics Hub** | NEP 5+3+3+4 structured curriculum pages with learning outcomes, faculty profiles per department, pedagogy approach | Parents, Authorities |
| F04 | **Admissions Module** | Multi-step digital admission form with document upload, fee display, application tracking, downloadable prospectus | Prospect Parents |
| F05 | **State Board Mandatory Disclosure** | All 15+ mandatory documents/info as per Karnataka State Board requirements (see 3.1) | Authorities, Parents |
| F06 | **Contact & Enquiry** | Contact form, Google Maps embed, phone/email/WhatsApp, working hours | All |
| F07 | **News/Circulars/Notices** | CMS-driven announcement system with date, category, PDF attachment support | Parents, Students |
| F08 | **Gallery** | Photo & video gallery with albums (Events, Sports, Academics, Infrastructure) | All |
| F09 | **Admin CMS Panel** | Dashboard for school admin to manage all content without developer dependency | Admin Staff |
| F10 | **SEO & Performance** | Meta tags, OG tags, structured data (Schema.org School), sitemap, robots.txt, Core Web Vitals pass | Marketing |
| F11 | **Mobile-First Design** | Every page fully responsive with touch-optimized navigation | All (70%+ mobile) |
| F12 | **Accessibility (WCAG 2.1 AA)** | Alt texts, keyboard nav, screen reader support, contrast ratios, skip links | All |

#### 4.2 SHOULD HAVE (P1) — Sprint 2

| # | Feature | Description |
|---|---------|-------------|
| F13 | **Events Calendar** | Interactive calendar with upcoming events, past events archive |
| F14 | **Achievement Showcase** | Student/teacher achievements, board exam toppers, awards |
| F15 | **Virtual Tour** | 360° campus tour or video walkthrough |
| F16 | **Blog/Articles** | School blog for thought leadership, pedagogy articles |
| F17 | **FAQ Section** | Structured FAQ for admissions, fees, transport, uniform |
| F18 | **Multi-language Support** | English + Hindi toggle (minimum) |
| F19 | **Push Notifications** | Browser notifications for new circulars (PWA) |
| F20 | **Career/Jobs Page** | Teaching & non-teaching job listings |

#### 4.3 COULD HAVE (P2) — Future

| # | Feature | Description |
|---|---------|-------------|
| F21 | **Parent Testimonials** | Video + text testimonials with moderation |
| F22 | **Alumni Network** | Basic alumni registration and directory |
| F23 | **Online Fee Inquiry** | Fee structure calculator by class/category |
| F24 | **Chatbot** | AI-powered FAQ chatbot for instant answers |
| F25 | **Student Portfolio Showcase** | Public showcase of student projects |

#### 4.4 WON'T HAVE (Out of Scope)

- Full ERP/LMS (Fees collection, attendance, gradebook) — Use dedicated SaaS
- Live classes / video conferencing
- Full e-commerce / online fee payment gateway (requires compliance beyond budget)
- Native mobile apps (PWA will suffice)

---

### 5. User Journeys

#### 5.1 Prospective Parent — Admission Journey

```
                    ┌──────────────┐
                    │ Google Search │
                    │ "Best school  │
                    │  near [area]" │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   Landing    │
                    │   Homepage   │
                    │  (< 3 sec)   │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──┐  ┌──────▼──┐  ┌─────▼────┐
       │  About  │  │Academics│  │   Fee    │
       │  School │  │ & NEP   │  │Structure │
       └────┬────┘  └────┬────┘  └────┬─────┘
            │            │            │
            └────────────┼────────────┘
                         │
                  ┌──────▼───────┐
                  │   Virtual    │
                  │    Tour /    │
                  │   Gallery    │
                  └──────┬───────┘
                         │
                  ┌──────▼───────┐
                  │  Admission   │──── Convinced?
                  │   Enquiry    │      │
                  └──────┬───────┘    No ──→ Exit
                         │ Yes
                  ┌──────▼───────┐
                  │  Online      │
                  │  Application │
                  │  Form        │
                  └──────┬───────┘
                         │
                  ┌──────▼───────┐
                  │  Document    │
                  │  Upload      │
                  └──────┬───────┘
                         │
                  ┌──────▼───────┐
                  │ Confirmation │
                  │ Email/SMS +  │
                  │ Tracking ID  │
                  └──────────────┘
```

#### 5.2 Existing Parent — Circular Check Journey

```
Notification/Habit → Homepage → News/Circulars → 
Filter by Class/Date → Read/Download PDF → Done
(Target: < 3 clicks, < 30 seconds)
```

#### 5.3 Admin — Content Update Journey

```
Login → Dashboard → Select Module (News/Gallery/Academics) → 
Create/Edit/Delete → Preview → Publish → Done
(Target: No developer needed, WYSIWYG where possible)
```

---

### 6. Content Strategy & Information Architecture

```
SITE MAP (Proposed)
│
├── 🏠 Home
│   ├── Hero (Video/Carousel)
│   ├── Quick Stats
│   ├── Why GCPS (USPs)
│   ├── Latest News (3 cards)
│   ├── Upcoming Events (3 cards)
│   ├── Testimonials Carousel
│   ├── Achievements Ticker
│   └── CTA: Admissions Open
│
├── 🏫 About Us
│   ├── Our Story / History
│   ├── Vision & Mission
│   ├── Principal's Message
│   ├── Management & Trust
│   ├── School Infrastructure
│   ├── Virtual Tour
│   └── Achievements & Awards
│
├── 📚 Academics
│   ├── Curriculum Overview (NEP 5+3+3+4)
│   │   ├── Foundational Stage (Pre-Primary + 1-2)
│   │   ├── Preparatory Stage (3-5)
│   │   ├── Middle Stage (6-8)
│   │   └── Secondary Stage (9-10)
│   ├── Pedagogy & Methodology
│   ├── Assessment Philosophy
│   ├── Faculty Directory
│   ├── Subjects & Electives
│   ├── Vocational Programs
│   ├── Digital & 21st Century Skills
│   ├── Art-Integrated Learning
│   ├── Book List (Class-wise)
│   └── Academic Calendar
│
├── 🎓 Admissions
│   ├── Process & Eligibility
│   ├── Fee Structure
│   ├── Online Application Form
│   ├── Application Tracker
│   ├── Download Prospectus
│   └── FAQs
│
├── 🏆 Beyond Academics
│   ├── Sports Programs
│   ├── Clubs & Societies
│   ├── Competitions & Olympiads
│   ├── Community Service
│   └── Student Achievements
│
├── 📰 News & Events
│   ├── Latest News / Circulars
│   ├── Events Calendar
│   ├── Newsletter Archive
│   └── Blog / Articles
│
├── 🖼️ Gallery
│   ├── Photo Albums
│   └── Video Gallery
│
├── 📋 State Board Compliance
│   └── (All 15+ mandatory items per Karnataka requirements)
│
├── 💼 Careers
│   └── Job Openings
│
├── 📞 Contact Us
│   ├── Contact Form
│   ├── Map & Directions
│   ├── Enquiry
│   └── Grievance Redressal
│
├── 📜 Policies
│   ├── Privacy Policy
│   ├── Child Safety Policy (POCSO)
│   ├── Anti-Bullying Policy
│   ├── Data Protection
│   └── Terms of Use
│
└── 🌐 Language Toggle (EN / HI)
```

---

### 7. Brand & Design Guidelines

| Element | Specification |
|---------|--------------|
| **Primary Color** | Extract from school logo (likely Green/Blue — representing growth/trust) |
| **Secondary Color** | Complementary warm tone (Gold/Orange for energy) |
| **Typography** | Inter (headings) + Nunito (body) — both Google Fonts, free |
| **Design System** | shadcn/ui components — consistent, accessible, modern |
| **Tone of Voice** | Warm, professional, trustworthy, aspirational |
| **Imagery** | Real school photos (high-quality), avoid stock photos |
| **Icons** | Lucide icons (bundled with shadcn/ui) |
| **Logo** | Retain existing logo, ensure SVG version available |
| **Spacing** | 8px grid system |
| **Border Radius** | 8px (cards), 6px (buttons) — modern, friendly |

---

### 8. Success Metrics (KPIs)

| Metric | Current (Est.) | Target | Measurement Tool |
|--------|---------------|--------|-----------------|
| Lighthouse Performance | <40 | >90 | Lighthouse CI |
| Lighthouse Accessibility | <50 | >95 | Lighthouse CI |
| Lighthouse SEO | <60 | >95 | Lighthouse CI |
| Mobile Responsiveness | Partial | 100% pages | Manual + BrowserStack free |
| Page Load Time (3G) | >8s | <3s | WebPageTest |
| Bounce Rate | ~70% (est.) | <40% | Google Analytics (free) |
| Admission Enquiries | Phone-only | 50%+ digital | Form submissions |
| Content Update Time | Days (vendor-dependent) | <30 minutes (self-serve) | Admin feedback |
| State Board Compliance | Partial | 100% | Checklist audit |
| WCAG 2.1 AA | Non-compliant | Compliant | axe-core |

---

### 9. Budget Breakdown (₹5,000 INR)

```
┌─────────────────────────────────────────────┐
│          BUDGET ALLOCATION (₹5,000)         │
├──────────────────────┬──────────────────────┤
│  Item                │  Cost                │
├──────────────────────┼──────────────────────┤
│  Domain Renewal      │  ₹800/year           │
│  (if needed)         │  (existing domain)   │
├──────────────────────┼──────────────────────┤
│  Hosting             │  ₹0                  │
│  (Vercel Free)       │  (Free tiers)        │
├──────────────────────┼──────────────────────┤
│  MongoDB Atlas       │  ₹0                  │
│  (M0 Free - 512MB)  │                      │
├──────────────────────┼──────────────────────┤
│  Cloudinary (Media)  │  ₹0                  │
│  (25GB free)         │                      │
├──────────────────────┼──────────────────────┤
│  Email Service       │  ₹0                  │
│  (Resend - 3K/month) │                      │
├──────────────────────┼──────────────────────┤
│  SSL Certificate     │  ₹0                  │
│  (Let's Encrypt /    │                      │
│   Vercel auto)       │                      │
├──────────────────────┼──────────────────────┤
│  Development Cost    │  ₹0                  │
│  (Antigravity IDE -  │                      │
│   Agentic coding)    │                      │
├──────────────────────┼──────────────────────┤
│  Testing Tools       │  ₹0                  │
│  (All open source)   │                      │
├──────────────────────┼──────────────────────┤
│  Buffer / Misc       │  ₹4,200              │
│  (Premium assets,    │                      │
│   or upgrade if      │                      │
│   free tiers exceed) │                      │
├──────────────────────┼──────────────────────┤
│  TOTAL               │  ₹800 - ₹5,000      │
└──────────────────────┴──────────────────────┘
```

> **Note:** With ₹5K budget, we MAXIMIZE free tiers. The buffer covers potential domain cost, or temporary upgrades during admission season if free-tier limits become tight (e.g., email volume).

---

### 10. Timeline & Milestones

```
WEEK 1-2: Foundation Sprint
├── Day 1-2:   Project setup, repo, CI/CD pipeline
├── Day 3-5:   Design system setup (shadcn/ui), layout components
├── Day 6-8:   Homepage, About Us, Contact pages
├── Day 9-10:  Academics pages (NEP structure)
└── Day 11-14: Admin CMS — auth, dashboard, CRUD setup

WEEK 3: Content & Admissions Sprint  
├── Day 15-17: Admissions module (form, tracking)
├── Day 18-19: Gallery, News/Circulars module
├── Day 20-21: State Board Compliance pages

WEEK 4: Polish & Launch Sprint
├── Day 22-23: SEO, performance optimization, accessibility audit
├── Day 24-25: Testing (E2E, load, accessibility)
├── Day 26-27: Content migration, admin training
├── Day 28:    LAUNCH 🚀
└── Day 29-30: Post-launch monitoring, bug fixes

WEEK 5+: Iteration
├── P1 features (Calendar, Blog, Multi-language)
└── Based on user feedback
```

---

## PART B: TECHNICAL PRD

---

### 11. System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        SYSTEM ARCHITECTURE                              │
│                                                                         │
│  ┌─────────────┐     ┌──────────────────────────────────────────────┐  │
│  │   Client    │     │              VERCEL (Free Tier)              │  │
│  │  (Browser)  │────▶│  ┌────────────────────────────────────────┐  │  │
│  │             │     │  │         NEXT.JS 14 (App Router)        │  │  │
│  │  - Desktop  │     │  │                                        │  │  │
│  │  - Mobile   │     │  │  ┌──────────┐  ┌───────────────────┐  │  │  │
│  │  - Tablet   │     │  │  │  SSG     │  │   SSR / ISR       │  │  │  │
│  │             │     │  │  │ (Static  │  │ (Dynamic pages    │  │  │  │
│  │             │     │  │  │  pages:  │  │  with revalidate: │  │  │  │
│  │             │     │  │  │  About,  │  │  News, Gallery,   │  │  │  │
│  │             │     │  │  │  State   │  │  Admissions)      │  │  │  │
│  │             │     │  │  │  Policy) │  │                   │  │  │  │
│  │             │     │  │  └──────────┘  └───────────────────┘  │  │  │
│  │             │     │  │                                        │  │  │
│  │             │     │  │  ┌──────────────────────────────────┐  │  │  │
│  │             │     │  │  │     shadcn/ui + Tailwind CSS     │  │  │  │
│  │             │     │  │  │     (Component Library)          │  │  │  │
│  │             │     │  │  └──────────────────────────────────┘  │  │  │
│  └─────────────┘     │  │                                        │  │  │
│                      │  │  ┌──────────────────────────────────┐  │  │  │
│                      │  │  │   Next.js Route Handlers         │  │  │  │
│                      │  │  │   /api/* (public/admin/forms)  │  │  │  │
│                      │  │  │   + middleware.ts (RBAC/rate/CAPTCHA) │  │  │  │
│                      │  │  └──────────┬───────────────────────┘  │  │  │
│                      │  └─────────────┼──────────────────────────┘  │  │
│                      └────────────────┼─────────────────────────────┘  │
│                                       │                                │
│                                       │ REST API                       │
│                                       │                                │
│                      ┌────────────────▼─────────────────────────────┐  │
│                      │   Next.js Backend (Unified)               │  │
│                      │  ┌────────────────────────────────────────┐  │  │
│                      │  │   Next.js Route Handlers            │  │  │
│                      │  │                                        │  │  │
│                      │  │  ┌─────────┐  ┌──────────┐            │  │  │
│                      │  │  │  Auth   │  │  CRUD    │            │  │  │
│                      │  │  │  (JWT)  │  │  APIs    │            │  │  │
│                      │  │  └─────────┘  └──────────┘            │  │  │
│                      │  │  ┌─────────┐  ┌──────────┐            │  │  │
│                      │  │  │  File   │  │  Email   │            │  │  │
│                      │  │  │ Upload  │  │ Service  │            │  │  │
│                      │  │  │→Cloud.  │  │ →Resend  │            │  │  │
│                      │  │  └─────────┘  └──────────┘            │  │  │
│                      │  └────────────────┬───────────────────────┘  │  │
│                      └───────────────────┼──────────────────────────┘  │
│                                          │                             │
│                           ┌──────────────▼──────────────┐              │
│                           │   MongoDB Atlas (M0 Free)   │              │
│                           │                             │              │
│                           │  Collections:               │              │
│                           │  ├── users                  │              │
│                           │  ├── admissions             │              │
│                           │  ├── news                   │              │
│                           │  ├── events                 │              │
│                           │  ├── gallery                │              │
│                           │  ├── pages                  │              │
│                           │  ├── faculty                │              │
│                           │  ├── enquiries              │              │
│                           │  ├── achievements           │              │
│                           │  └── site_config            │              │
│                           └─────────────────────────────┘              │
│                                                                        │
│  ┌─────────────────┐   ┌──────────────┐   ┌────────────────────────┐  │
│  │  Cloudinary     │   │   Resend     │   │  Google Analytics 4   │  │
│  │  (Media CDN)    │   │   (Email)    │   │  (Free)               │  │
│  │  Free: 25GB     │   │   Free: 3K   │   │                       │  │
│  └─────────────────┘   └──────────────┘   └────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

### 12. Technology Stack Decision Matrix

#### 12.1 Why This Stack

| Layer | Choice | Reasoning |
|-------|--------|-----------|
| **Frontend** | Next.js 14 (App Router) | SSG for static pages (fast), ISR for dynamic content, great SEO, Vercel free hosting, React ecosystem |
| **UI Library** | shadcn/ui + Tailwind CSS | Not a dependency (copy-paste components), accessible by default (Radix primitives), beautiful, customizable, no bundle bloat |
| **Backend** | Next.js Route Handlers + `middleware.ts` | Unified single deployment, stateless JWT RBAC, centralized rate limiting + CAPTCHA gate for `/api/*` |
| **Database** | MongoDB Atlas (M0) ONLY | Sufficient for this use case — no complex relational data, document model fits CMS content perfectly, free tier generous enough |
| **Media Storage** | Cloudinary | Free 25GB, auto-optimization, responsive images, video support, CDN |
| **Email** | Resend | Free 3K emails/month, modern API, great DX |
| **Hosting - FE** | Vercel (Free/Hobby) | Native Next.js support, edge network, auto-SSL, preview deployments |
| **Hosting - BE** | Vercel (same project) | Route handlers deploy alongside the frontend (no extra service cost/ops) |
| **Analytics** | Google Analytics 4 | Free, comprehensive, school stakeholders familiar with it |

#### 12.2 Why NOT a Dedicated Backend

| Factor | Unified Next.js backend | Dedicated backend (FastAPI/Node) |
|--------|--------------------------|----------------------------------|
| Cost/ops | Single deployment, fits free tiers | Extra hosting cost and operational surface |
| Complexity | One repo + one auth model | Two stacks, two failure modes |
| Reliability | No separate service cold-start risk | Additional service sleep/cold-start risk |
| Implementation | Next.js middleware for RBAC/rate limiting/CAPTCHA | Separate auth + rate limit plumbing |

> **Verdict:** Unified Next.js backend is the safe bet for keeping everything under ₹5,000 INR.

#### 12.3 Why MongoDB ONLY (No Postgres Needed)

Analyzing the data relationships:

```
Relational Analysis:
├── Faculty → Departments:        1:N  → Embed department in faculty doc
├── News → Categories:            N:N  → Array of category strings
├── Gallery → Albums:             1:N  → Album as a doc, images as array
├── Admissions → Documents:       1:N  → Embed in admission doc
├── Users → Roles:                1:1  → Embed role in user doc
├── Events → Calendar:            1:1  → Single collection with date index
└── Pages → Sections:             1:N  → Embed sections in page doc

Verdict: ALL relationships are simple 1:N or 1:1
         No complex JOINs, no transactions needed
         MongoDB's document model is IDEAL here
         ✅ MongoDB ONLY — No Postgres needed
```

---

### 13. Database Schema Design (MongoDB)

```javascript
// ============================================
// Collection: users
// Purpose: Admin/staff authentication
// ============================================
{
  _id: ObjectId,
  email: String,                    // unique, indexed
  password_hash: String,            // bcrypt
  name: String,
  role: "super_admin" | "admin" | "editor",
  avatar_url: String | null,
  is_active: Boolean,
  last_login: Date,
  created_at: Date,
  updated_at: Date
}

// ============================================
// Collection: admissions  
// Purpose: Online admission applications
// ============================================
{
  _id: ObjectId,
  application_id: String,          // unique, indexed: "GCPS-2026-0001"
  academic_year: String,           // "2026-27"
  status: "submitted" | "under_review" | "approved" | "rejected" | "waitlisted",
  
  // Student Info
  student: {
    name: String,
    dob: Date,
    gender: "male" | "female" | "other",
    blood_group: String,
    aadhaar: String | null,        // encrypted
    photo_url: String,
    applying_for_class: String     // "Nursery", "1", "2"...
  },
  
  // Parent Info
  father: {
    name: String,
    occupation: String,
    phone: String,
    email: String
  },
  mother: {
    name: String,
    occupation: String,
    phone: String,
    email: String
  },
  
  // Address
  address: {
    line1: String,
    line2: String,
    city: String,
    state: String,
    pincode: String
  },
  
  // Documents (Cloudinary URLs)
  documents: [
    {
      type: "birth_certificate" | "aadhaar" | "report_card" | "transfer_certificate" | "photo" | "other",
      url: String,
      public_id: String,           // Cloudinary public_id for deletion
      uploaded_at: Date
    }
  ],
  
  // Previous School
  previous_school: {
    name: String | null,
    board: String | null,
    class_completed: String | null
  },
  
  // Meta
  submitted_at: Date,
  reviewed_by: ObjectId | null,    // ref: users
  review_notes: String | null,
  created_at: Date,
  updated_at: Date
}
// Indexes: { application_id: 1 }, { status: 1 }, { academic_year: 1, status: 1 }

// ============================================
// Collection: news
// Purpose: Circulars, notices, announcements
// ============================================
{
  _id: ObjectId,
  title: String,
  slug: String,                    // unique, indexed
  content: String,                 // Rich text (HTML)
  excerpt: String,                 // 160 chars for SEO
  category: "circular" | "notice" | "event" | "achievement" | "general",
  target_classes: [String],        // ["All", "1", "2", "10"] or empty for all
  cover_image_url: String | null,
  attachments: [
    {
      name: String,
      url: String,
      type: String                 // "pdf", "doc"
    }
  ],
  is_published: Boolean,
  is_pinned: Boolean,
  published_at: Date,
  author: ObjectId,                // ref: users
  created_at: Date,
  updated_at: Date
}
// Indexes: { slug: 1 }, { is_published: 1, published_at: -1 }, { category: 1 }

// ============================================
// Collection: events
// Purpose: School calendar events
// ============================================
{
  _id: ObjectId,
  title: String,
  description: String,
  event_date: Date,                // indexed
  end_date: Date | null,
  event_type: "academic" | "sports" | "cultural" | "holiday" | "exam" | "pta",
  is_holiday: Boolean,
  location: String | null,
  created_at: Date,
  updated_at: Date
}
// Indexes: { event_date: 1 }, { event_type: 1 }

// ============================================
// Collection: gallery
// Purpose: Photo & video albums
// ============================================
{
  _id: ObjectId,
  title: String,
  slug: String,                    // unique
  description: String,
  category: "academic" | "sports" | "cultural" | "infrastructure" | "events",
  cover_image_url: String,
  media: [
    {
      type: "image" | "video",
      url: String,
      thumbnail_url: String,
      public_id: String,
      caption: String | null,
      order: Number
    }
  ],
  is_published: Boolean,
  event_date: Date,
  created_at: Date,
  updated_at: Date
}
// Indexes: { slug: 1 }, { is_published: 1, event_date: -1 }

// ============================================
// Collection: faculty
// Purpose: Teacher profiles
// ============================================
{
  _id: ObjectId,
  name: String,
  designation: String,             // "Principal", "Vice Principal", "PGT", "TGT", "PRT"
  department: String,              // "Mathematics", "Science", "English"
  qualification: String,           // "M.Sc., B.Ed."
  experience_years: Number,
  photo_url: String | null,
  specialization: String | null,
  order: Number,                   // display order
  is_active: Boolean,
  created_at: Date,
  updated_at: Date
}
// Indexes: { department: 1, order: 1 }, { is_active: 1 }

// ============================================
// Collection: pages
// Purpose: CMS-managed static pages
// ============================================
{
  _id: ObjectId,
  title: String,
  slug: String,                    // unique: "about-us", "vision-mission"
  page_type: "about" | "academic" | "policy" | "disclosure" | "custom",
  content: String,                 // Rich text HTML
  meta_title: String,
  meta_description: String,
  sections: [                      // For structured pages
    {
      heading: String,
      content: String,
      image_url: String | null,
      order: Number
    }
  ],
  is_published: Boolean,
  created_at: Date,
  updated_at: Date
}
// Indexes: { slug: 1 }, { page_type: 1 }

// ============================================
// Collection: enquiries
// Purpose: Contact form & admission enquiries
// ============================================
{
  _id: ObjectId,
  type: "general" | "admission" | "career" | "grievance",
  name: String,
  email: String,
  phone: String,
  child_class: String | null,      // for admission enquiries
  message: String,
  status: "new" | "responded" | "closed",
  responded_by: ObjectId | null,
  response_notes: String | null,
  created_at: Date,
  updated_at: Date
}
// Indexes: { type: 1, status: 1 }, { created_at: -1 }

// ============================================
// Collection: achievements
// Purpose: Student/school achievements
// ============================================
{
  _id: ObjectId,
  title: String,
  description: String,
  achiever_name: String,           // Student/teacher name
  achiever_type: "student" | "teacher" | "school",
  class_section: String | null,    // "10-A"
  category: "academic" | "sports" | "cultural" | "competition",
  image_url: String | null,
  achievement_date: Date,
  is_featured: Boolean,
  is_published: Boolean,
  created_at: Date
}
// Indexes: { is_published: 1, achievement_date: -1 }, { is_featured: 1 }

// ============================================
// Collection: site_config
// Purpose: Global site configuration
// ============================================
{
  _id: ObjectId,
  key: String,                     // unique: "hero_slides", "contact_info", "social_links"
  value: Mixed,                    // Flexible schema for different configs
  updated_at: Date
}
// Examples:
// { key: "hero_slides", value: [{ image_url, title, subtitle, cta_text, cta_link }] }
// { key: "contact_info", value: { phone: [...], email: [...], address, map_embed_url } }
// { key: "social_links", value: { facebook, instagram, youtube, twitter } }
// { key: "admission_status", value: { is_open: true, academic_year: "2026-27", last_date } }
// { key: "stats", value: { students: 1200, teachers: 80, years: 25, awards: 50 } }

// ============================================
// Collection: careers
// Purpose: Job listings
// ============================================
{
  _id: ObjectId,
  title: String,                   // "PGT Mathematics"
  department: String,
  description: String,
  requirements: [String],
  employment_type: "full-time" | "part-time" | "contractual",
  is_active: Boolean,
  last_date: Date,
  created_at: Date
}
```

---

### 14. API Design (Next.js Route Handlers)

#### 14.1 API Route Structure

```
BASE URL: https://www.gardencitypublicschool.com/api/v1

PUBLIC ENDPOINTS (No Auth):
├── GET    /health                          → Health check
├── GET    /pages/{slug}                    → Get page content
├── GET    /news                            → List published news (paginated)
├── GET    /news/{slug}                     → Get single news item
├── GET    /events                          → List upcoming events
├── GET    /gallery                         → List published albums
├── GET    /gallery/{slug}                  → Get album with media
├── GET    /faculty                         → List active faculty
├── GET    /achievements                    → List published achievements
├── GET    /careers                         → List active job openings
├── GET    /config/{key}                    → Get site config
├── POST   /enquiries                       → Submit enquiry form
├── POST   /admissions                      → Submit admission application
├── GET    /admissions/track/{application_id} → Track application status
│
ADMIN ENDPOINTS (JWT Auth Required):
├── POST   /auth/login                      → Admin login
├── POST   /auth/refresh                    → Refresh token
├── GET    /auth/me                         → Get current user
│
├── GET    /admin/dashboard/stats           → Dashboard statistics
│
├── CRUD   /admin/news                      → Manage news
├── CRUD   /admin/events                    → Manage events
├── CRUD   /admin/gallery                   → Manage gallery
├── CRUD   /admin/faculty                   → Manage faculty
├── CRUD   /admin/pages                     → Manage CMS pages
├── CRUD   /admin/achievements              → Manage achievements
├── CRUD   /admin/careers                   → Manage careers
├── CRUD   /admin/config/{key}              → Manage site config
│
├── GET    /admin/admissions                → List all applications
├── PATCH  /admin/admissions/{id}/status    → Update application status
├── GET    /admin/admissions/{id}           → View application detail
│
├── GET    /admin/enquiries                 → List all enquiries
├── PATCH  /admin/enquiries/{id}            → Update enquiry status
│
├── POST   /admin/upload                    → Upload file to Cloudinary
├── DELETE /admin/upload/{public_id}        → Delete file from Cloudinary
│
└── POST   /admin/revalidate               → Trigger ISR revalidation
```

#### 14.2 Key API Contracts

```python
# ---- Admission Application Submit ----
# POST /v1/admissions
# Content-Type: multipart/form-data

# Request (multipart):
{
    "student_name": "Aarav Sharma",
    "student_dob": "2019-05-15",
    "student_gender": "male",
    "applying_for_class": "1",
    "father_name": "Rajesh Sharma",
    "father_phone": "+919876543210",
    "father_email": "rajesh@email.com",
    "father_occupation": "Software Engineer",
    "mother_name": "Priya Sharma",
    "mother_phone": "+919876543211",
    "mother_email": "priya@email.com",
    "mother_occupation": "Teacher",
    "address_line1": "123, Green Park",
    "city": "Bangalore",
    "state": "Karnataka",
    "pincode": "560001",
    "previous_school_name": "ABC Kindergarten",
    # File uploads
    "birth_certificate": <File>,
    "photo": <File>,
    "aadhaar": <File>  # optional
}

# Response: 201
{
    "success": true,
    "data": {
        "application_id": "GCPS-2026-0042",
        "status": "submitted",
        "message": "Application submitted successfully. Track using your application ID.",
        "submitted_at": "2025-01-15T10:30:00Z"
    }
}

# ---- News Listing ----
# GET /v1/news?page=1&limit=10&category=circular

# Response: 200
{
    "success": true,
    "data": {
        "items": [
            {
                "id": "...",
                "title": "Annual Day Celebration 2026",
                "slug": "annual-day-celebration-2026",
                "excerpt": "Join us for the grand annual day...",
                "category": "event",
                "cover_image_url": "https://res.cloudinary.com/...",
                "published_at": "2025-12-01T00:00:00Z",
                "has_attachment": true
            }
        ],
        "pagination": {
            "page": 1,
            "limit": 10,
            "total": 45,
            "total_pages": 5
        }
    }
}
```

---

### 15. Frontend Architecture (Next.js 14)

#### 15.1 Project Structure

```
gcps-website/
├── app/
│   ├── (public)/                    # Public layout group
│   │   ├── layout.tsx               # Header + Footer
│   │   ├── page.tsx                 # Homepage
│   │   ├── about/
│   │   │   ├── page.tsx             # About overview
│   │   │   ├── principal-message/
│   │   │   ├── vision-mission/
│   │   │   ├── infrastructure/
│   │   │   └── virtual-tour/
│   │   ├── academics/
│   │   │   ├── page.tsx             # Curriculum overview
│   │   │   ├── foundational/        # Pre-Primary + 1-2
│   │   │   ├── preparatory/         # 3-5
│   │   │   ├── middle/              # 6-8
│   │   │   ├── secondary/           # 9-10
│   │   │   ├── faculty/
│   │   │   └── calendar/
│   │   ├── admissions/
│   │   │   ├── page.tsx             # Admissions info
│   │   │   ├── apply/               # Multi-step form
│   │   │   ├── track/               # Application tracker
│   │   │   └── fee-structure/
│   │   ├── news/
│   │   │   ├── page.tsx             # News listing
│   │   │   └── [slug]/page.tsx      # Individual news
│   │   ├── events/
│   │   │   └── page.tsx             # Events calendar
│   │   ├── gallery/
│   │   │   ├── page.tsx             # Album grid
│   │   │   └── [slug]/page.tsx      # Album detail
│   │   ├── achievements/
│   │   │   └── page.tsx
│   │   ├── beyond-academics/
│   │   │   └── page.tsx
│   │   ├── state-board-compliance/
│   │   │   └── page.tsx
│   │   ├── careers/
│   │   │   └── page.tsx
│   │   ├── contact/
│   │   │   └── page.tsx
│   │   ├── policies/
│   │   │   ├── privacy-policy/
│   │   │   ├── child-safety/
│   │   │   └── terms/
│   │   └── faq/
│   │       └── page.tsx
│   │
│   ├── admin/                       # Admin layout group
│   │   ├── layout.tsx               # Admin sidebar layout
│   │   ├── login/page.tsx
│   │   ├── dashboard/page.tsx
│   │   ├── news/
│   │   │   ├── page.tsx             # List
│   │   │   ├── new/page.tsx         # Create
│   │   │   └── [id]/edit/page.tsx   # Edit
│   │   ├── gallery/
│   │   ├── admissions/
│   │   ├── enquiries/
│   │   ├── faculty/
│   │   ├── pages/
│   │   ├── events/
│   │   ├── achievements/
│   │   ├── careers/
│   │   └── settings/
│   │
│   ├── api/                         # Next.js API routes (BFF)
│   │   ├── revalidate/route.ts      # On-demand ISR
│   │   └── og/route.tsx             # Dynamic OG images
│   │
│   ├── layout.tsx                   # Root layout
│   ├── globals.css
│   ├── not-found.tsx
│   ├── error.tsx
│   ├── loading.tsx
│   └── sitemap.ts                   # Dynamic sitemap generation
│
├── components/
│   ├── ui/                          # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   ├── navigation-menu.tsx
│   │   ├── sheet.tsx                # Mobile nav
│   │   ├── skeleton.tsx
│   │   ├── table.tsx
│   │   ├── tabs.tsx
│   │   ├── toast.tsx
│   │   ├── carousel.tsx
│   │   └── ...
│   ├── layout/
│   │   ├── header.tsx
│   │   ├── footer.tsx
│   │   ├── mobile-nav.tsx
│   │   ├── admin-sidebar.tsx
│   │   └── breadcrumbs.tsx
│   ├── home/
│   │   ├── hero-section.tsx
│   │   ├── stats-section.tsx
│   │   ├── why-gcps.tsx
│   │   ├── latest-news.tsx
│   │   ├── upcoming-events.tsx
│   │   ├── testimonials.tsx
│   │   ├── achievements-ticker.tsx
│   │   └── cta-admission.tsx
│   ├── admissions/
│   │   ├── admission-form.tsx       # Multi-step
│   │   ├── step-student-info.tsx
│   │   ├── step-parent-info.tsx
│   │   ├── step-documents.tsx
│   │   ├── step-review.tsx
│   │   └── application-tracker.tsx
│   ├── gallery/
│   │   ├── album-grid.tsx
│   │   └── lightbox.tsx
│   ├── shared/
│   │   ├── page-header.tsx
│   │   ├── section-heading.tsx
│   │   ├── rich-text-renderer.tsx
│   │   ├── pdf-viewer.tsx
│   │   ├── whatsapp-fab.tsx
│   │   ├── back-to-top.tsx
│   │   └── loading-spinner.tsx
│   └── admin/
│       ├── data-table.tsx
│       ├── rich-text-editor.tsx
│       ├── file-upload.tsx
│       ├── stat-card.tsx
│       └── status-badge.tsx
│
├── lib/
│   ├── api-client.ts                # Axios/fetch wrapper for Next.js API route handlers
│   ├── auth.ts                      # JWT token management
│   ├── utils.ts                     # cn(), formatDate(), etc.
│   ├── validations.ts               # Zod schemas
│   └── constants.ts                 # App constants
│
├── hooks/
│   ├── use-api.ts                   # SWR/React Query hooks
│   ├── use-auth.ts
│   ├── use-media-query.ts
│   └── use-toast.ts
│
├── types/
│   └── index.ts                     # TypeScript interfaces
│
├── public/
│   ├── images/
│   ├── fonts/
│   ├── favicon.ico
│   ├── robots.txt
│   └── manifest.json               # PWA manifest
│
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── components.json                  # shadcn/ui config
└── package.json
```

#### 15.2 Rendering Strategy

```
┌──────────────────────────────────────────────────────────┐
│                RENDERING STRATEGY                         │
├────────────────────┬─────────────┬───────────────────────┤
│     Page           │   Method    │   Reasoning           │
├────────────────────┼─────────────┼───────────────────────┤
│ Homepage           │ ISR (60s)   │ News/events update    │
│ About pages        │ SSG         │ Rarely changes        │
│ Academics pages    │ SSG         │ Changes yearly        │
│ State Board Comp.  │ SSG         │ Static compliance     │
│ Policy pages       │ SSG         │ Rarely changes        │
│ News listing       │ ISR (60s)   │ Updated frequently    │
│ News detail        │ ISR (300s)  │ Once published, stable│
│ Gallery listing    │ ISR (300s)  │ Updated occasionally  │
│ Gallery detail     │ ISR (3600s) │ Rarely changes        │
│ Events             │ ISR (300s)  │ Updated periodically  │
│ Achievements       │ ISR (300s)  │ Updated periodically  │
│ Admissions info    │ ISR (3600s) │ Changes seasonally    │
│ Admission form     │ CSR         │ Interactive form      │
│ Application tracker│ CSR         │ Real-time status      │
│ Contact            │ SSG + CSR   │ Static + form         │
│ FAQ                │ SSG         │ Rarely changes        │
│ Careers            │ ISR (3600s) │ Updated occasionally  │
│ Admin (all)        │ CSR         │ Dynamic, auth-gated   │
│ Sitemap            │ SSG         │ Generated at build    │
└────────────────────┴─────────────┴───────────────────────┘
```

---

### 16. Backend Architecture (Next.js Route Handlers)

#### 16.1 Project Structure

```
gcps-website/ (Next.js)
├── app/
│   ├── api/
│   │   └── v1/
│   │       ├── health/route.ts
│   │       ├── pages/[slug]/route.ts
│   │       ├── news/route.ts
│   │       ├── news/[slug]/route.ts
│   │       ├── events/route.ts
│   │       ├── gallery/route.ts
│   │       ├── gallery/[slug]/route.ts
│   │       ├── enquiries/route.ts
│   │       ├── admissions/route.ts
│   │       ├── admissions/track/[application_id]/route.ts
│   │       ├── auth/
│   │       │   ├── login/route.ts              # CAPTCHA required (admin login)
│   │       │   ├── refresh/route.ts
│   │       │   └── me/route.ts
│   │       ├── admin/...                       # RBAC-protected CRUD
│   │       └── revalidate/route.ts            # Trigger ISR revalidation
│   └── middleware.ts                              # JWT RBAC + rate limiting for all `/api/*` + CAPTCHA gate
│
├── tests/
│   ├── api-public.test.ts
│   └── api-admin.test.ts

├── lib/
│   ├── mongo.ts
│   ├── auth.ts
│   ├── validations.ts
│   └── sanitize.ts
```

#### 16.2 Key Dependencies

```txt
# package.json (server-side)
jose                             # JWT
bcryptjs                          # Password hashing
zod                               # Validation
mongodb (or mongoose)           # MongoDB access
resend                            # Email service
cloudinary                        # Media uploads (admin actions)
dompurify (or sanitize-html)     # Rich-text sanitization (XSS)
captcha verifier (reCAPTCHA/hCaptcha)
```

---

### 17. Component Design (shadcn/ui Based)

#### 17.1 Key UI Components & Usage

```
COMPONENT MAPPING
┌──────────────────────────────────────────────────────────────┐
│  Page Section          │  shadcn/ui Components Used          │
├────────────────────────┼─────────────────────────────────────┤
│  Navigation            │  NavigationMenu, Sheet (mobile),    │
│                        │  Button, DropdownMenu               │
├────────────────────────┼─────────────────────────────────────┤
│  Hero Section          │  Carousel, Button, Badge            │
├────────────────────────┼─────────────────────────────────────┤
│  Stats Section         │  Card (custom animated counters)    │
├────────────────────────┼─────────────────────────────────────┤
│  News Cards            │  Card, CardHeader, CardContent,     │
│                        │  Badge, Skeleton (loading)          │
├────────────────────────┼─────────────────────────────────────┤
│  Admission Form        │  Form, Input, Select, DatePicker,   │
│                        │  RadioGroup, Textarea, Progress,    │
│                        │  Button, Toast                      │
├────────────────────────┼─────────────────────────────────────┤
│  Gallery               │  Dialog (lightbox), AspectRatio,    │
│                        │  Tabs (categories)                  │
├────────────────────────┼─────────────────────────────────────┤
│  Events Calendar       │  Calendar, Card, Badge              │
├────────────────────────┼─────────────────────────────────────┤
│  FAQ                   │  Accordion                          │
├────────────────────────┼─────────────────────────────────────┤
│  Contact Form          │  Form, Input, Textarea, Button,     │
│                        │  Toast                              │
├────────────────────────┼─────────────────────────────────────┤
│  Admin Data Tables     │  Table, DataTable (TanStack),       │
│                        │  Pagination, Badge, DropdownMenu    │
├────────────────────────┼─────────────────────────────────────┤
│  Admin Forms           │  Form, Input, Select, Switch,       │
│                        │  Textarea (+ TipTap for rich text)  │
├────────────────────────┼─────────────────────────────────────┤
│  Admin Sidebar         │  Sheet, Button, Separator,          │
│                        │  Avatar, Badge                      │
├────────────────────────┼─────────────────────────────────────┤
│  Notifications/Alerts  │  Toast (sonner), Alert              │
└────────────────────────┴─────────────────────────────────────┘
```

#### 17.2 Admission Form — Multi-Step Component Design

```
┌─────────────────────────────────────────────────────────────┐
│                ONLINE ADMISSION FORM                         │
│                                                              │
│  ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                  │
│  │  1  │───▶│  2  │───▶│  3  │───▶│  4  │                  │
│  │Stud.│    │Par. │    │Docs │    │Rev. │                  │
│  │Info │    │Info │    │Upld │    │Subm.│                  │
│  └─────┘    └─────┘    └─────┘    └─────┘                  │
│   ████░░░░░░░░░░░░░░░  Progress: 25%                       │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Step 1: Student Information                          │  │
│  │                                                       │  │
│  │  Full Name *          ┌─────────────────────────┐     │  │
│  │                       │                         │     │  │
│  │                       └─────────────────────────┘     │  │
│  │                                                       │  │
│  │  Date of Birth *      ┌──────────────┐               │  │
│  │                       │  📅 Pick date │               │  │
│  │                       └──────────────┘               │  │
│  │                                                       │  │
│  │  Gender *             ○ Male  ○ Female  ○ Other      │  │
│  │                                                       │  │
│  │  Applying for Class * ┌──────────────┐               │  │
│  │                       │ Select ▼     │               │  │
│  │                       └──────────────┘               │  │
│  │                                                       │  │
│  │  Blood Group          ┌──────────────┐               │  │
│  │                       │ Select ▼     │               │  │
│  │                       └──────────────┘               │  │
│  │                                                       │  │
│  │         ┌──────────┐          ┌──────────────┐       │  │
│  │         │  Back    │          │  Next Step → │       │  │
│  │         └──────────┘          └──────────────┘       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

Validation: Zod schema per step, validated on "Next"
State: React Hook Form + Zustand (persist across steps)
Files: Cloudinary direct upload with progress bar
Submit: Single POST to /v1/admissions on final step
```

---

### 18. Performance & Scaling Strategy

#### 18.1 Normal Days (<1,000 MAUs)

```
INFRASTRUCTURE (Free Tier — Perfect Fit)
┌────────────────────────────────────────────────┐
│  Vercel Free Tier Limits:                      │
│  ├── 100GB Bandwidth/month    ✅ Plenty        │
│  ├── Serverless: 100GB-hrs    ✅ Plenty        │
│  ├── Edge: 500K invocations   ✅ Plenty        │
│  └── Builds: 6000 min/month   ✅ Plenty        │
│                                                 │
│  Notes (unified Next.js backend):              │
│  ├── Route Handlers are stateless             │
│  ├── Keep API requests short (<10s)         │
│  └── Heavy work avoided; uploads go directly │
│     to Cloudinary                            │
│                                                 │
│  MongoDB Atlas M0:                              │
│  ├── 512MB storage            ✅ Enough        │
│  ├── 500 connections          ✅ Plenty        │
│  └── Shared cluster           ✅ Fine          │
│                                                 │
│  Cloudinary Free:                               │
│  ├── 25 credits (≈25GB)      ✅ Enough        │
│  ├── CDN delivery             ✅ Fast          │
│  └── Auto-optimization        ✅ Great         │
└────────────────────────────────────────────────┘
```

#### 18.2 Admission Season (5K-10K MAUs, March-June)

```
SCALING PLAN (Budget: Use ₹4,200 buffer)

Problem Areas:
├── 1. Higher API request volume during admissions
│      Solution: Most pages are ISR/SSG — no API hit
│               Only admission form and tracker hit API
│               Route handlers stay lightweight; heavy work avoided
│               MongoDB Atlas M0 handles the load
│      VERDICT: No action needed ✅
│
├── 2. File Upload Surge (Admission documents)
│      Solution: Cloudinary direct upload from browser
│               → Bypasses our backend entirely
│               → 25GB free should handle ~5000 applications
│               → (5 docs × 500KB × 5000 = 12.5GB)
│      VERDICT: Free tier sufficient ✅
│
├── 3. Email Volume Surge
│      Solution: Resend free tier = 3K emails/month
│               → Might exceed during admissions
│               → Option: Queue non-critical emails
│               → Or: Upgrade to Resend Pro ($20/mo) for 1 month
│      BUDGET: ₹1,660 for one month if needed
│
└── 4. Bandwidth Spike
       Solution: Vercel has 100GB/month free
                → Most assets on Cloudinary CDN
                → ISR reduces origin hits
       VERDICT: Should be fine ✅

TOTAL SCALING COST (Admission Season):
├── Resend Pro × 1 month (as needed): ₹1,660
├── Better: Use free Resend + batch/queue non-critical emails
│
REALISTIC COST: ₹0 to ₹1,660 (email upgrade only if needed)
REMAINING BUFFER: ₹1,880
```

#### 18.3 Performance Optimization Techniques

```
FRONTEND PERFORMANCE:
├── Next.js Image Component
│   └── Auto WebP/AVIF, lazy loading, responsive srcset
├── Cloudinary Transformations
│   └── f_auto,q_auto,w_800 → auto format, quality, resize
├── Font Optimization
│   └── next/font with display: swap, subset Latin
├── Bundle Size
│   └── shadcn/ui = tree-shaken (only import what you use)
│   └── No heavy libraries (no moment.js, use date-fns)
├── Code Splitting
│   └── App Router auto-splits per route
│   └── Dynamic imports for admin modules
├── Prefetching
│   └── Next.js Link auto-prefetches visible links
└── Service Worker (PWA)
    └── Cache static assets, offline shell

BACKEND PERFORMANCE:
├── MongoDB Indexes (defined in schema section)
├── Async Operations (motor driver, async/await)
├── Response Caching (Cache-Control headers)
├── Pagination (cursor-based for large lists)
├── Connection Pooling (motor default)
└── Gzip Compression (uvicorn middleware)
```

---

### 19. Security Design

```
SECURITY LAYERS
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  Layer 1: Transport                                         │
│  ├── HTTPS everywhere (Vercel auto-SSL)                  │
│  ├── HSTS header                                           │
│  └── TLS 1.2+ only                                        │
│                                                             │
│  Layer 2: Application                                       │
│  ├── CORS: Whitelist only frontend domain                  │
│  ├── CSP headers (Content Security Policy)                 │
│  ├── Rate limiting: enforced for all `/api/*` routes        │
│  ├── Rate limiting: 100 req/min per IP (public endpoints) │
│  ├── Rate limiting: 10 req/min for sensitive endpoints     │
│  ├── Input validation: Zod schemas (server-side)          │
│  ├── Input validation: Zod schemas (client-side)           │
│  ├── XSS prevention: Sanitize rich text input (DOMPurify)  │
│  ├── File upload: Type validation, size limit (5MB)        │
│  └── No injection risks: MongoDB + strict validation = safe│
│                                                             │
│  Layer 3: Authentication & Authorization                    │
│  ├── JWT with short expiry (15 min access, 7 day refresh)  │
│  ├── HttpOnly cookies for refresh token                    │
│  ├── Role-based access (super_admin, admin, editor)        │
│  ├── Password: bcrypt with salt                            │
│  ├── CAPTCHA: required for admin auth routes (e.g. `/api/v1/auth/login`) │
│  └── Admin routes: /admin/* — all require valid JWT        │
│                                                             │
│  Layer 4: Data Protection                                   │
│  ├── Aadhaar numbers: Encrypted at rest (AES-256)          │
│  ├── PII: Minimal collection, purpose-stated               │
│  ├── MongoDB Atlas: Encrypted at rest (default)            │
│  ├── Cloudinary: Signed uploads for admin                  │
│  ├── Environment variables: Never in code                  │
│  └── No sensitive data in client-side JS/localStorage      │
│                                                             │
│  Layer 5: POCSO & Child Safety Compliance                   │
│  ├── Student photos: Only with parental consent            │
│  ├── No individual student identification on public pages  │
│  ├── Gallery: Only group photos or with explicit consent   │
│  ├── Contact forms: Log & audit trail                      │
│  └── Grievance system with clear escalation path           │
│                                                             │
│  Layer 6: Monitoring                                        │
│  ├── Vercel Analytics (free - basic)                       │
│  ├── Vercel request/deploy logs (free)                     │
│  ├── MongoDB Atlas monitoring (free)                       │
│  └── UptimeRobot (free - downtime alerts)                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### 20. SEO Technical Specification

```typescript
// app/layout.tsx — Root metadata
export const metadata: Metadata = {
  metadataBase: new URL('https://www.gardencitypublicschool.com'),
  title: {
    template: '%s | Garden City Public School',
    default: 'Garden City Public School — Nurturing Tomorrow\'s Leaders',
  },
  description: 'Karnataka state board school in [City] offering holistic education aligned with NEP 2020. Admissions open for 2026-27.',
  keywords: ['Karnataka state board school', 'best school in [area]', 'NEP 2020', 'admissions open'],
  openGraph: {
    type: 'website',
    locale: 'en_IN',
    siteName: 'Garden City Public School',
    images: [{ url: '/og-image.jpg', width: 1200, height: 630 }],
  },
  twitter: {
    card: 'summary_large_image',
  },
  robots: {
    index: true,
    follow: true,
  },
  verification: {
    google: 'google-site-verification-code',
  },
};

// Schema.org Structured Data (JSON-LD)
const schoolSchema = {
  "@context": "https://schema.org",
  "@type": "School",
  "name": "Garden City Public School",
  "url": "https://www.gardencitypublicschool.com",
  "logo": "https://www.gardencitypublicschool.com/logo.png",
  "image": "https://www.gardencitypublicschool.com/campus.jpg",
  "description": "Karnataka state board school...",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "...",
    "addressLocality": "...",
    "addressRegion": "...",
    "postalCode": "...",
    "addressCountry": "IN"
  },
  "telephone": "+91-...",
  "email": "info@gardencitypublicschool.com",
  "foundingDate": "...",
  "numberOfStudents": "...",
  "affiliation": "Karnataka State Board of Education"
};
```

```
SEO CHECKLIST:
✅ Unique title & meta description per page
✅ Open Graph tags for social sharing
✅ Schema.org School markup
✅ Dynamic sitemap.xml (next-sitemap or app/sitemap.ts)
✅ robots.txt
✅ Canonical URLs
✅ Image alt texts (enforced via ESLint)
✅ Semantic HTML (h1, h2, nav, main, article, footer)
✅ Internal linking strategy
✅ Page speed > 90 (Core Web Vitals)
✅ Mobile-first indexing ready
✅ Breadcrumb schema
✅ FAQ schema on FAQ page
✅ Event schema on events
```

---

### 21. Accessibility (WCAG 2.1 AA) Specification

```
ACCESSIBILITY REQUIREMENTS:
├── Perceivable
│   ├── All images have meaningful alt text
│   ├── Video content has captions (if any)
│   ├── Color contrast ratio ≥ 4.5:1 (normal text)
│   ├── Color contrast ratio ≥ 3:1 (large text)
│   ├── Content doesn't rely on color alone
│   ├── Text resizable up to 200% without loss
│   └── Responsive down to 320px width
│
├── Operable
│   ├── All interactive elements keyboard accessible
│   ├── Skip-to-content link (first tab stop)
│   ├── Visible focus indicators (ring-2 ring-offset-2)
│   ├── No keyboard traps
│   ├── Page titles describe page purpose
│   ├── Focus order follows visual order
│   └── Touch targets ≥ 44x44px on mobile
│
├── Understandable
│   ├── Language declared (lang="en")
│   ├── Form labels associated with inputs
│   ├── Error messages descriptive & visible
│   ├── Required fields clearly indicated
│   ├── Consistent navigation across pages
│   └── Form validation inline, not just on submit
│
└── Robust
    ├── Valid HTML (semantic elements)
    ├── ARIA landmarks (banner, nav, main, contentinfo)
    ├── ARIA labels where needed
    ├── Works with screen readers (NVDA, VoiceOver)
    └── Progressive enhancement approach

shadcn/ui ADVANTAGE:
└── Built on Radix UI primitives = ARIA-compliant by default
    ├── Dialog: Focus trap, Esc to close, aria-labelledby
    ├── NavigationMenu: Arrow key navigation
    ├── Accordion: Space/Enter to toggle, aria-expanded
    ├── Select: Typeahead, arrow keys, screen reader labels
    └── Tabs: Arrow key switching, role="tablist"
```

---

### 22. Testing Strategy & Free Tools

#### 22.1 Testing Pyramid

```
                    ┌─────────┐
                    │   E2E   │  ← 10-15 critical flows
                    │Playwright│
                   ┌┴─────────┴┐
                   │Integration │  ← API endpoint testing
                   │  Pytest +  │
                   │   httpx    │
                  ┌┴────────────┴┐
                  │  Unit Tests   │  ← Component & utility tests
                  │  Vitest +     │
                  │  React Testing│
                  │  Library      │
                 ┌┴───────────────┴┐
                 │  Static Analysis │  ← Linting, type checking
                 │  ESLint + TSC +  │
                 │  Prettier        │
                └───────────────────┘
```

#### 22.2 Recommended Free Testing Tools

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FREE TESTING TOOLS                                │
├──────────────┬──────────────┬────────────────────────────────────────┤
│  Category    │  Tool        │  Usage                                │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Unit Test   │  Vitest      │  Frontend unit tests (fast, Vite-     │
│  (Frontend)  │              │  native, Jest-compatible API)         │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Component   │  React       │  Test React components with user-     │
│  Testing     │  Testing     │  centric queries (getByRole, etc.)    │
│              │  Library     │                                        │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Unit Test   │  Pytest      │  Backend unit & integration tests     │
│  (Backend)   │  + httpx     │  with async support                   │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  E2E         │  Playwright  │  Cross-browser E2E testing            │
│              │              │  (Chromium, Firefox, WebKit)           │
│              │              │  Auto-wait, trace viewer, FREE        │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  API Testing │  Thunder     │  VS Code extension for API testing    │
│              │  Client      │  (free alternative to Postman)        │
│              │  OR Hoppscotch│  Open-source, web-based              │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Performance │  Lighthouse  │  Chrome DevTools / CI integration     │
│              │  CI          │  Performance, A11y, SEO, Best Prac.   │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Performance │  WebPageTest │  Free online tool, real devices,      │
│  (Deep)      │  .org        │  waterfall analysis, 3G simulation    │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Load Test   │  k6          │  Open-source load testing by          │
│              │  (Grafana)   │  Grafana. Script in JavaScript.       │
│              │              │  Test admission season load.           │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Accessibility│ axe-core    │  Automated a11y testing library       │
│              │  (Deque)     │  + axe DevTools browser extension     │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Accessibility│ Pa11y      │  CLI-based a11y testing, CI-friendly  │
│  (CI)        │              │                                        │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Accessibility│ WAVE       │  Browser extension by WebAIM           │
│  (Manual)    │              │  Visual accessibility checker         │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Security    │  OWASP ZAP  │  Free security scanner                │
│              │              │  (automated + manual pen testing)     │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Security    │  Snyk (Free)│  Dependency vulnerability scanning    │
│              │              │  Free for open-source                 │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Visual      │  Playwright  │  Built-in screenshot comparison       │
│  Regression  │  Screenshots │  (toHaveScreenshot)                   │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Code Quality│  SonarQube  │  Community Edition (free, self-hosted) │
│              │  OR SonarLint│  IDE plugin (free)                    │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Uptime      │  UptimeRobot│  Free: 50 monitors, 5-min intervals   │
│  Monitoring  │              │  Email/Slack alerts on downtime       │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Error       │  Sentry     │  Free tier: 5K errors/month           │
│  Tracking    │  (Free)     │  Error tracking with stack traces     │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Bundle      │  Bundlephobia│  Check npm package sizes before       │
│  Analysis    │  + next-     │  adding. Webpack bundle analyzer.     │
│              │  bundle-     │                                        │
│              │  analyzer    │                                        │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Mobile      │  Chrome      │  Device mode in DevTools               │
│  Testing     │  DevTools +  │  + BrowserStack free (1 parallel,     │
│              │  BrowserStack│  real devices)                        │
│              │  (free trial)│                                        │
├──────────────┼──────────────┼────────────────────────────────────────┤
│  Static      │  ESLint +   │  Linting, formatting, type safety     │
│  Analysis    │  Prettier +  │  All free, all essential              │
│              │  TypeScript  │                                        │
└──────────────┴──────────────┴────────────────────────────────────────┘
```

#### 22.3 Critical E2E Test Scenarios (Playwright)

```typescript
// tests/e2e/critical-flows.spec.ts

// 1. Homepage loads and is interactive
test('homepage loads within 3 seconds on 3G', async ({ page }) => {
  // Throttle to 3G
  // Navigate to /
  // Assert hero visible, nav functional, CTA clickable
  // Assert Lighthouse performance > 80
});

// 2. Admission form complete flow
test('parent can submit admission application', async ({ page }) => {
  // Navigate to /admissions/apply
  // Fill Step 1: Student info
  // Fill Step 2: Parent info
  // Fill Step 3: Upload documents (mock files)
  // Step 4: Review and submit
  // Assert confirmation screen with application ID
  // Assert tracking works with that ID
});

// 3. News/circulars accessible
test('parent can view and download circular', async ({ page }) => {
  // Navigate to /news
  // Click on a circular
  // Assert content renders
  // Assert PDF attachment downloadable
});

// 4. Admin can publish news
test('admin can create and publish news', async ({ page }) => {
  // Login to /admin
  // Navigate to /admin/news/new
  // Fill form with title, content, category
  // Publish
  // Assert visible on public /news page (after ISR revalidation)
});

// 5. Mobile navigation works
test('mobile navigation menu opens and navigates', async ({ page }) => {
  // Set viewport to 375x667 (iPhone SE)
  // Assert hamburger visible
  // Click hamburger
  // Assert menu opens
  // Click "Admissions"
  // Assert navigated to /admissions
});

// 6. Contact form submission
test('user can submit contact enquiry', async ({ page }) => {
  // Navigate to /contact
  // Fill form
  // Submit
  // Assert success toast
  // Assert admin can see enquiry in dashboard
});

// 7. State Board Compliance page completeness
test('State board compliance has all required items', async ({ page }) => {
  // Navigate to /state-board-compliance
  // Assert all 12+ mandatory items present
  // Assert documents downloadable
});

// 8. Accessibility automated check
test('homepage passes axe accessibility audit', async ({ page }) => {
  // Navigate to /
  // Run axe-core
  // Assert 0 violations at AA level
});

// 9. Application tracking
test('parent can track admission application', async ({ page }) => {
  // Navigate to /admissions/track
  // Enter application ID
  // Assert status displayed
});

// 10. Gallery loads with images
test('gallery page loads albums and lightbox works', async ({ page }) => {
  // Navigate to /gallery
  // Assert albums render with thumbnails
  // Click an album
  // Assert images load
  // Click image → lightbox opens
  // Assert next/prev navigation
});
```

#### 22.4 Load Testing Script (k6)

```javascript
// tests/load/admission-season.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 50 },   // Ramp up to 50 users
    { duration: '5m', target: 100 },   // Stay at 100 users (admission peak)
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'],  // 95% requests under 2s
    http_req_failed: ['rate<0.01'],     // <1% failure rate
  },
};

export default function () {
  // Simulate typical admission season traffic pattern
  
  // 60% - Browse public pages (cached/ISR)
  let homepage = http.get('https://www.gardencitypublicschool.com/');
  check(homepage, { 'homepage 200': (r) => r.status === 200 });
  
  let admissions = http.get('https://www.gardencitypublicschool.com/admissions');
  check(admissions, { 'admissions 200': (r) => r.status === 200 });
  
  // 30% - API calls (news, tracking)
  let news = http.get('https://www.gardencitypublicschool.com/api/v1/news?limit=10');
  check(news, { 'news API 200': (r) => r.status === 200 });
  
  // 10% - Form submission (heaviest)
  if (Math.random() < 0.1) {
    let enquiry = http.post('https://www.gardencitypublicschool.com/api/v1/enquiries', 
      JSON.stringify({
        type: 'admission',
        name: 'Load Test Parent',
        email: 'test@test.com',
        phone: '+919999999999',
        message: 'Load test enquiry'
      }),
      { headers: { 'Content-Type': 'application/json' } }
    );
    check(enquiry, { 'enquiry submitted': (r) => r.status === 201 });
  }
  
  sleep(1);
}
```

---

### 23. DevOps & CI/CD Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD PIPELINE                            │
│                 (GitHub Actions — FREE)                      │
│                                                             │
│  ┌──────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │ Push │───▶│  Lint +   │───▶│   Test   │───▶│  Build   │ │
│  │ / PR │    │TypeCheck  │    │  (Unit + │    │          │ │
│  └──────┘    │           │    │   E2E)   │    │          │ │
│              └──────────┘    └──────────┘    └────┬─────┘ │
│                                                    │       │
│                                         ┌──────────▼─────┐ │
│                              ┌──────────┤  Deploy?       │ │
│                              │          └──────┬─────────┘ │
│                              │                 │           │
│                     ┌────────▼──────┐  ┌──────▼────────┐  │
│                     │ PR → Preview  │  │ main → Prod   │  │
│                     │  (Vercel      │  │  (Vercel +    │  │
│                     │   Preview)    │  │   Backend)    │  │
│                     └───────────────┘  └───────────────┘  │
│                                                           │
│  Frontend: Vercel auto-deploys on git push (zero config)  │
│  Backend:  Vercel auto-deploys on git push (same project)│
│                                                           │
│  COST: $0 (GitHub Actions free for public repos,          │
│         2000 min/month for private)                       │
└─────────────────────────────────────────────────────────────┘
```

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm run lint
      - run: npm run type-check
      - run: npm run test           # Vitest
      - run: npm run build
      - name: Lighthouse CI
        uses: treosh/lighthouse-ci-action@v11
        with:
          urls: |
            http://localhost:3000/
            http://localhost:3000/admissions
          budgetPath: ./lighthouse-budget.json

  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci
      - run: npm run test           # Vitest (covers API route handlers too)

  e2e:
    needs: [frontend]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npx playwright install
      - run: npx playwright test
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

---

### 24. Environment Variables

```bash
# ============================================
# FRONTEND (.env.local)
# ============================================
NEXT_PUBLIC_API_URL=https://www.gardencitypublicschool.com/api/v1
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=gcps-media
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET=gcps-unsigned
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
NEXT_PUBLIC_SITE_URL=https://www.gardencitypublicschool.com
REVALIDATION_SECRET=<random-32-char-string>

# ============================================
# SERVER (.env)
# ============================================
# Database
MONGODB_URI=mongodb+srv://gcps-admin:<password>@cluster0.xxxxx.mongodb.net/gcps?retryWrites=true
DATABASE_NAME=gcps

# Auth
JWT_SECRET=<random-64-char-string>
JWT_ALGORITHM=HS256
JWT_ACCESS_EXPIRE_MINUTES=15
JWT_REFRESH_EXPIRE_DAYS=7

# Cloudinary
CLOUDINARY_CLOUD_NAME=gcps-media
CLOUDINARY_API_KEY=xxxxxxxxxxxx
CLOUDINARY_API_SECRET=xxxxxxxxxxxxxxxxxx

# Email
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxxx
FROM_EMAIL=admissions@gardencitypublicschool.com

# Frontend URL (for CORS & ISR revalidation)
FRONTEND_URL=https://www.gardencitypublicschool.com
REVALIDATION_SECRET=<same-as-frontend>

# App
ENV=production
DEBUG=false
```

---

### 25. Monitoring & Observability (All Free)

```
┌────────────────────────────────────────────────────────────┐
│              MONITORING STACK (₹0 Cost)                    │
├──────────────────┬─────────────────────────────────────────┤
│  What            │  Tool                                   │
├──────────────────┼─────────────────────────────────────────┤
│  Uptime          │  UptimeRobot (Free)                    │
│  Monitoring      │  50 monitors, 5-min checks              │
│                  │  Monitors: Website, API, MongoDB        │
│                  │  Alerts: Email + Slack                  │
├──────────────────┼─────────────────────────────────────────┤
│  Error Tracking  │  Sentry (Free)                         │
│                  │  5K events/month                        │
│                  │  Frontend + Backend integration         │
│                  │  Stack traces, breadcrumbs               │
├──────────────────┼─────────────────────────────────────────┤
│  Analytics       │  Google Analytics 4 (Free)             │
│                  │  Page views, user flow, demographics    │
│                  │  Conversion tracking (form submissions) │
├──────────────────┼─────────────────────────────────────────┤
│  Performance     │  Vercel Analytics (Free - basic)       │
│                  │  Core Web Vitals, Real User Metrics     │
├──────────────────┼─────────────────────────────────────────┤
│  Infrastructure  │  Vercel Dashboard (Free)               │
│  Logs            │  Application logs, deploy logs          │
├──────────────────┼─────────────────────────────────────────┤
│  Database        │  MongoDB Atlas Dashboard (Free)        │
│  Monitoring      │  Queries, connections, storage usage    │
├──────────────────┼─────────────────────────────────────────┤
│  Search Console  │  Google Search Console (Free)          │
│                  │  Indexing, search performance, errors   │
└──────────────────┴─────────────────────────────────────────┘
```

---

### 26. Migration & Content Strategy

```
CONTENT MIGRATION PLAN:
├── Phase 1: Extract from Current Website
│   ├── Download all images (gallery, faculty photos, logo)
│   ├── Copy all text content (about, academics, etc.)
│   ├── List all PDFs (circulars, forms, documents)
│   ├── Note current URL structure (for redirects)
│   └── Tool: wget --mirror or HTTrack (free)
│
├── Phase 2: Content Transformation
│   ├── Rewrite content for NEP 2026 alignment
│   ├── Restructure academics (5+3+3+4 format)
│   ├── Compress images (TinyPNG — free 500/month)
│   ├── Upload media to Cloudinary
│   ├── Create state board compliance content
│   └── Draft policies (privacy, child safety)
│
├── Phase 3: Data Seeding
│   ├── Seed MongoDB with CMS content
│   ├── Create admin user accounts
│   ├── Upload gallery albums
│   ├── Import faculty data
│   └── Set up site configuration
│
├── Phase 4: DNS Migration
│   ├── Point domain to Vercel
│   ├── Set up API subdomain (if custom domain)
│   ├── Verify SSL certificates
│   └── Set up 301 redirects (old URLs → new URLs)
│
└── Phase 5: Post-Launch
    ├── Submit sitemap to Google Search Console
    ├── Verify in Bing Webmaster Tools
    ├── Monitor 404 errors (old links)
    ├── Train admin staff on CMS
    └── Create admin user guide (simple PDF/video)
```

---

### 27. Risk Assessment & Mitigation

```
┌─────────────────┬──────────┬────────────────────────────────────┐
│     Risk        │ Severity │  Mitigation                        │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Vercel serverless│ HIGH     │ Keep API requests short (<10s).   │
│ cold start/timeouts│         │ Avoid heavy work in route handlers│
│ risk (timeouts)│          │ Uploads go directly to Cloudinary │
├─────────────────┼──────────┼────────────────────────────────────┤
│ MongoDB 512MB   │ MEDIUM   │ Monitor storage. Gallery images    │
│ limit exceeded  │          │ on Cloudinary (not in DB). PDFs    │
│                 │          │ on Cloudinary. Only metadata in DB.│
│                 │          │ Est. usage: 50-100MB (safe).       │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Cloudinary      │ LOW      │ 25GB free = ~50K images at 500KB   │
│ limit exceeded  │          │ auto-optimized. Monitor monthly.   │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Admin can't     │ MEDIUM   │ Create video tutorials. Keep UI    │
│ use CMS         │          │ simple. Test with actual admin      │
│                 │          │ during development.                │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Content not     │ MEDIUM   │ Provide NEP content templates.     │
│ NEP-aligned     │          │ Use AI (ChatGPT) to help school    │
│                 │          │ rewrite content.                   │
├─────────────────┼──────────┼────────────────────────────────────┤
│ SEO rankings    │ MEDIUM   │ 301 redirects from old URLs.       │
│ drop after      │          │ Submit sitemap immediately.        │
│ migration       │          │ Monitor Search Console weekly.     │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Security        │ HIGH     │ OWASP ZAP scan pre-launch.        │
│ vulnerabilities │          │ Snyk for dependencies. Rate        │
│                 │          │ limiting. Input validation.        │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Budget overrun  │ LOW      │ Everything on free tiers. Only     │
│                 │          │ email/media upgrade during peak.   │
│                 │          │ Total worst case: ₹3,500.         │
├─────────────────┼──────────┼────────────────────────────────────┤
│ Vercel hobby    │ LOW      │ Hobby plan allows 1 commercial    │
│ plan limits     │          │ project. School site qualifies.   │
│ for commercial  │          │ If issues, deploy to Netlify free. │
└─────────────────┴──────────┴────────────────────────────────────┘
```

---

### 28. Antigravity IDE — Agentic Development Strategy

```
AGENTIC CODING WORKFLOW:
├── Agent Task Decomposition:
│   ├── "Create the complete Next.js project with shadcn/ui setup"
│   ├── "Build the responsive header with mega-menu navigation"
│   ├── "Create homepage with all 8 sections"
│   ├── "Build multi-step admission form with Zod validation"
│   ├── "Create admin dashboard with CRUD for all modules"
│   ├── "Build Next.js API routes + middleware RBAC, rate limiting, CAPTCHA for admin auth"
│   ├── "Write Playwright E2E tests for critical flows"
│   └── "Optimize for Lighthouse 90+ score"
│
├── Prompt Engineering Tips for Antigravity:
│   ├── Provide this PRD as context
│   ├── Reference shadcn/ui component names explicitly
│   ├── Specify file paths matching project structure
│   ├── Include MongoDB schema in prompts for backend
│   ├── Ask for TypeScript strict mode compliance
│   └── Request accessibility attributes in every component
│
├── Quality Checkpoints:
│   ├── After each major component: Run Lighthouse
│   ├── After each form: Run axe-core accessibility check
│   ├── After backend routes: Run API route tests (Vitest/Supertest)
│   ├── After full page: Playwright screenshot test
│   └── Before launch: Full OWASP ZAP scan
│
└── Estimated Agentic Development Time:
    ├── Frontend (all pages + admin): ~8-12 hours of prompting
    ├── Backend (Next.js API routes + MongoDB):  ~4-6 hours of prompting
    ├── Testing & fixing:            ~4-6 hours
    ├── Content migration:           ~2-3 hours
    ├── Optimization & polish:       ~2-3 hours
    └── TOTAL: ~20-30 hours over 4 weeks
        (highly efficient with agentic coding)
```

---

### 29. Final Deliverables Checklist

```
PRE-LAUNCH CHECKLIST:
├── ✅ All P0 features implemented and tested
├── ✅ Lighthouse: Performance > 90, A11y > 95, SEO > 95
├── ✅ WCAG 2.1 AA: Zero axe-core violations
├── ✅ Mobile: Tested on 3+ screen sizes (320px, 375px, 768px, 1024px, 1440px)
├── ✅ Browsers: Chrome, Firefox, Safari, Edge (latest)
├── ✅ State Board Compliance: All 15+ items present
├── ✅ NEP 5+3+3+4 structure reflected in academics
├── ✅ Privacy Policy & Child Safety Policy published
├── ✅ Admission form: End-to-end tested
├── ✅ Admin CMS: All modules functional, admin trained
├── ✅ SEO: Sitemap submitted, structured data validated
├── ✅ Security: OWASP ZAP scan passed, no critical issues
├── ✅ Monitoring: UptimeRobot + Sentry configured
├── ✅ Analytics: GA4 configured with conversion tracking
├── ✅ Backup: MongoDB Atlas auto-backup enabled (free)
├── ✅ DNS: Domain pointed, SSL active, old URLs redirected
├── ✅ Documentation: Admin guide created
└── ✅ Post-launch: 1-week monitoring period, bug fixes
```

---

### 30. Appendix: Page-by-Page Wireframe Descriptions

#### Homepage Wireframe

```
┌─────────────────────────────────────────────────────────────────┐
│ [Logo]  Home  About  Academics  Admissions  Gallery  Contact   │
│                                              [Apply Now]  🌐   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │          HERO CAROUSEL / VIDEO                          │   │
│  │   "Empowering Minds, Shaping Futures"                   │   │
│  │                                                         │   │
│  │   [Admissions Open 2026-27]     [Virtual Tour →]       │   │
│  │          ◄  ●  ○  ○  ►                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐              │
│  │  1200+ │  │   80+  │  │   25+  │  │   50+  │              │
│  │Students│  │Teachers│  │ Years  │  │ Awards │              │
│  └────────┘  └────────┘  └────────┘  └────────┘              │
│                                                                 │
│  ── Why Garden City Public School ──────────────────────       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ 🎯 NEP  │  │ 🔬 STEM │  │ 🎨 Arts │  │ 🏆 Sports│      │
│  │ Aligned  │  │  Labs   │  │Integrated│  │Excellence│      │
│  │          │  │         │  │          │  │          │      │
│  │ [More →] │  │ [More →]│  │ [More →] │  │ [More →] │      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
│                                                                 │
│  ── Latest News ────────────────────────── [View All →]        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐        │
│  │  📰 Title   │  │  📰 Title   │  │  📰 Title   │        │
│  │  Excerpt... │  │  Excerpt... │  │  Excerpt... │        │
│  │  Jan 15     │  │  Jan 12     │  │  Jan 10     │        │
│  └──────────────┘  └──────────────┘  └──────────────┘        │
│                                                                 │
│  ── Upcoming Events ──────────────────── [View All →]          │
│  ┌──────────────────────────────────────────────────────┐     │
│  │  📅 Jan 25  │  Annual Day Celebration                │     │
│  │  📅 Feb 01  │  Parent-Teacher Meeting               │     │
│  │  📅 Feb 15  │  Science Exhibition                   │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                                 │
│  ── What Parents Say ────────────────────────                  │
│  ┌──────────────────────────────────────────────────────┐     │
│  │  ⭐⭐⭐⭐⭐                                        │     │
│  │  "Best decision we made for our child's education"   │     │
│  │   — Parent Name, Class X Parent                      │     │
│  │          ◄  ●  ○  ○  ○  ►                           │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                                 │
│  ┌──────────────────────────────────────────────────────┐     │
│  │          🎓 ADMISSIONS OPEN 2026-27                  │     │
│  │    Limited seats available. Apply now!                │     │
│  │              [Apply Online]                           │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  [Logo]                                                         │
│  📍 Address | 📞 Phone | ✉️ Email                              │
│  Quick Links: About | Academics | Admissions | State Board Compliance │
│  Policies: Privacy | Child Safety | Terms                      │
│  Social: FB | IG | YT | Twitter                                │
│  © 2026 Garden City Public School. All rights reserved.        │
│  [WhatsApp FAB 💬]                              [↑ Back to Top]│
└─────────────────────────────────────────────────────────────────┘
```

---

> **This PRD is designed to be directly fed into Antigravity IDE as context for agentic coding. Each section provides enough specificity for an AI coding agent to implement without ambiguity. The combination of free-tier services, ISR-heavy rendering, and MongoDB document model ensures the ₹5,000 budget is more than sufficient while delivering a production-grade, NEP 2026-compliant school website.**