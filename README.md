# Campus Freelancing Platform

A role-based **campus freelance marketplace** connecting student freelancers, campus clients, and platform administrators—built with modular **HTML/CSS/JavaScript**, **Supabase** (Authentication, PostgreSQL & Row-Level Security), and edge/cloud hosting via **Cloudflare** and **Firebase Hosting**.

---

## Overview

The **Campus Freelancing Platform** streamlines how students discover, apply for, and deliver campus-level freelance projects while giving administrators full oversight over freelancer verification, client requests, and active work matching.

### Role-Based Portals

- **Freelancer (`pages/freelancers/`, `js/freelancers/`):**
  - Registration & onboarding (`register.html`)
  - Explore available campus gigs (`explore.html`)
  - Manage incoming requests, active works, and portfolio profile (`requests.html`, `works.html`, `profile.html`, `user-manual.html`)
- **Client (`pages/client/`, `js/client/`):**
  - Create and publish project requests (`create-request.html`)
  - Track submitted requests and project details (`my-requests.html`, `request-details.html`)
- **Admin (`pages/admin/`, `js/admin/`):**
  - Review and approve freelancer applications & client requests (`freelancer-review.html`, `request-review.html`)
  - Match freelancers to projects (`matching.html`, `matching-details.html`)
  - Monitor active works, users, and campus profiles (`active-works.html`, `users.html`, `campus-profile.html`)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, CSS3 (Modular stylesheets), Vanilla ES Modules |
| **Backend & Auth** | Supabase (PostgreSQL, Auth, Row-Level Security via `@supabase/supabase-js`) |
| **Hosting & Edge** | Cloudflare (`wrangler.jsonc`), Firebase Hosting (`firebase.json`) |

---

## Repository Structure

```text
├── index.html                    # Landing & authentication entrypoint
├── pages/
│   ├── dashboard.html            # Unified dashboard router
│   ├── campus-profile.html       # Campus profile view
│   ├── profile-setup.html        # Initial profile onboarding
│   ├── admin/                    # Admin review, matching & user management views
│   ├── client/                   # Client request creation & tracking views
│   └── freelancers/              # Freelancer registration, explore & work views
├── js/
│   ├── config/supabase.js        # Supabase client initialization (browser-safe publishable key)
│   ├── auth/                     # Login, signup, logout, auth guards
│   ├── admin/                    # Admin workflows & guards
│   ├── client/                   # Client request workflows
│   ├── freelancers/              # Freelancer workflows
│   ├── profile/                  # Profile setup & campus profile logic
│   └── utils/                    # Shared helpers & navigation
├── css/                          # Role-specific & responsive stylesheets
├── assets/                       # Icons, images & logos
├── supabase/                     # Database schema
├── firebase.json                 # Firebase Hosting config
├── wrangler.jsonc                # Cloudflare deployment config
└── README.md
```

---

## Security Note

`js/config/supabase.js` uses **only the browser-safe Supabase publishable key** (`sb_publishable_...`). No `service_role` keys, database passwords, or private server secrets are stored in client-side code—data access is enforced through **Supabase Auth** and **PostgreSQL Row-Level Security (RLS)** policies.

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Antony-Rojes/campus-freelancing-platform.git
   cd campus-freelancing-platform
   ```

2. **Run locally:**
   Serve the root directory using any static server (e.g., VS Code **Live Server**, `npx serve .`, or `firebase serve`) so ES module imports load properly.

3. **Deploy:**
   - **Cloudflare:** `npx wrangler deploy`
   - **Firebase Hosting:** `firebase deploy`
