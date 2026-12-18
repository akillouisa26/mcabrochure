# MCA Placement Brochure Generator & Management System

A web application that collects student academic profiles and dynamically generates standardized, print-ready single-page placement brochures. It provides administrators with customizable form settings, real-time submission management, and automated PDF/print brochure formatting.

---

## Features

- **Student Submission Form (`/`)**:
  - Collects personal details, contact info, educational qualifications (UG, PG, and custom sub-categories), certifications, technical expertise, internships, projects, strengths, and custom admin-configured fields.
  - Built-in client-side profile image resizing/compression via HTML5 Canvas.
  - Automatic draft persistence (`localStorage`) so partially filled forms are restored if the user leaves and returns, and cleared upon submission.
- **Automated Brochure Rendering (`/brochure`, `/admin/[id]/print`)**:
  - Fixed-proportion brochure card layout with dynamic multi-column density auto-fitting.
  - Header typography scales dynamically so long student names stay on a single line strictly inside the blue header area.
  - Dedicated print/PDF export view.
- **Admin Dashboard (`/admin`, `/admin/login`)**:
  - Protected by Firebase Authentication and HTTP-only session cookies.
  - View, edit, sort (ascending by register number), and manage student submissions and generated brochures.
  - Dynamic **Form Settings** to enable/disable fields, toggle multiple-entry (`+`) fields, rename labels/sections, and add custom fields or education sub-categories that sync across the form, view/edit modals, and brochure.

---

## Tools & Technologies Used

- **Next.js 16** (App Router, API Routes, Middleware)
- **React & TypeScript**
- **Firebase Authentication**
- **Cloud Firestore**
- **CSS3** (Custom responsive & print layout styling)
- **HTML5 Canvas** (Client-side image compression)
- **Browser `localStorage`** (Form draft auto-save/auto-fill)
- **Node.js & Git / GitHub**

---

## Project Structure

```text
├── app/
│   ├── page.tsx                        # Student submission form
│   ├── brochure/page.tsx               # Brochure redirect / view
│   ├── admin/
│   │   ├── page.tsx                    # Admin dashboard (Submissions, Brochures, Form Settings)
│   │   ├── login/page.tsx              # Admin login page
│   │   └── [id]/
│   │       ├── page.tsx                # Individual student edit view
│   │       └── print/page.tsx          # Print / PDF export view
│   ├── api/
│   │   ├── auth/route.ts               # Session cookie authentication API
│   │   ├── logout/route.ts             # Logout API
│   │   ├── config/route.ts             # Dynamic form settings API
│   │   └── students/
│   │       ├── route.ts                # List & create student records
│   │       └── [id]/route.ts           # Get, update, delete student record
│   ├── components/
│   │   └── StudentBrochureCard.tsx     # Dynamic auto-fitting brochure card
│   ├── globals.css                     # Form, dashboard, brochure, and print styles
│   └── layout.tsx                      # Root layout
├── components/
│   └── Navbar.tsx                      # Top navigation bar
├── lib/
│   ├── firebase.ts                     # Firebase & Firestore initialization
│   ├── auth-check.ts                   # Server-side admin session validation
│   └── parsers.ts                      # Data parsers & link renderer
└── middleware.ts                       # Edge protection for /admin routes
```
