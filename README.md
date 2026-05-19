# 🏥 Prudential Infotech — Doctor Appointment Platform

A mobile UI/UX design project for Prudential Infotech Ltd.
Designed by Aashvi Agarwal · FLAME University · 2025

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| 🎨 Figma Prototype | [Open Prototype](https://www.figma.com/proto/nsWOvdjtLF21F32lmkkEXp/Doctor-Appointment-Platform?node-id=0-1&t=gDdYO3Z3Ac7bSTMf-1) |
| 🖥️ Figma Design File | [Open Design File](https://www.figma.com/design/nsWOvdjtLF21F32lmkkEXp) |

---

## 📱 Project Overview

The Doctor Appointment Platform is a mobile application designed for the Indian healthcare market. It enables patients to search for verified doctors, view detailed profiles, book appointments, and receive booking confirmations — all in a streamlined, accessible interface.

**Platform:** iOS 
**Market:** India  
**Typography:** Bungee (headings) · Instrument Sans (body)

---

## 🎨 Colour Palette

| Swatch | Hex | Name | Usage |
|--------|-----|------|-------|
| 🟦 | `#226177` | Deep Teal | Headings, CTAs, active nav |
| 🩵 | `#89CCDB` | Brand Teal | Primary colour, icons |
| 🔵 | `#D2EAF0` | Teal Light | Surfaces, icon backgrounds |
| 🟠 | `#E87C1E` | Brand Orange | Accent, ratings, highlights |
| ⬜ | `#FFFFFF` | White | Screen backgrounds |
| 🔲 | `#F5F7F9` | Gray BG | Section backgrounds |
| ⬛ | `#1E2A2E` | Near Black | Body text |
| 🔘 | `#6B7F85` | Muted Gray | Labels, placeholders |

---

## 📲 Screens Designed

| Screen | Description |
|--------|-------------|
| Welcome Screen | Brand splash with Get Started CTA |
| Login / OTP | Phone number login + 6-digit OTP verification |
| Home Screen | Search, 8 specialty categories (horizontal scroll), upcoming appointment, nearby doctors |
| Doctor Listing | Filterable list with ratings, fees, and availability |
| Doctor Profile | Full bio, stats, availability calendar, time slots, reviews |
| Book Appointment | Date picker, time slots, patient details form |
| Booking Confirmed | Appointment summary, map preview, calendar/call actions |
| Profile Screen | User stats, account settings, preferences, logout |

---

## ♿ Accessibility Design Decisions

### 1. Readability
Typography choices were made deliberately to maximise legibility across age groups and screen sizes. **Bungee** is used exclusively for headings — its bold, wide letterforms create clear visual hierarchy. **Instrument Sans** is used for all body text for its clean, open letterforms optimised for small screens.

- Minimum body text size of **12px**, primary labels at **13–16px**
- Line height of **22px** for multi-line body text
- High contrast text: near-black (`#1E2A2E`) on white throughout
- Section labels use **uppercase + letter-spacing** to differentiate from content
- Doctor names in Bungee at 14–22px for immediate scanability

### 2. Button Accessibility
All interactive elements meet WCAG 2.1 minimum touch target size of **44×44px**. Primary buttons are full-width at **54px height**.

- Primary CTAs: **326×54px** with 27px radius — thumb-friendly
- Icon buttons: minimum **40×40px** touch targets
- Active/inactive states use **both colour AND shape** — no colour-only reliance
- OTP boxes: **46×46px** with clear active state (border + blinking cursor)
- Toggle switches: **44×24px** standard accessible sizing
- Book Now buttons contrast clearly against white card backgrounds

### 3. Navigation Simplicity
Flat, predictable navigation structure. Persistent bottom nav provides access to Home, Appointments, and Profile at all times. Core booking follows a strict linear flow.

- **3-tab bottom nav** — never more than one tap from any core destination
- Active tab shown with teal pill background — no ambiguity about location
- **3-step progress bar** on booking — users always know where they are
- Filter chips on Doctor Listing are clearly active/inactive
- **Horizontal scroll categories** with scroll indicator dots
- Confirmation screen gives **3 clear next actions** — no dead ends

### 4. Color Contrast
All text-on-background combinations meet **WCAG AA** standards. Brand teal is used decoratively — never as text on white.

| Pairing | Contrast Ratio | Standard |
|---------|---------------|----------|
| `#1E2A2E` on `#FFFFFF` | 14.5:1 | ✅ AAA |
| `#226177` on `#FFFFFF` | 6.8:1 | ✅ AA |
| `#FFFFFF` on `#226177` | 6.8:1 | ✅ AA |
| `#6B7F85` on `#FFFFFF` | 4.6:1 | ✅ AA |
| `#FFFFFF` on `#E87C1E` | 3.4:1 | ✅ AA Large |

- Error states use red (`#A83030` on `#FDECEA`) — distinct from all brand colours
- Available status shown in green + text label — dual indicator, not colour alone
- Input fields use off-white backgrounds to visually separate from card backgrounds
- Logout uses red background — universally understood as destructive action

---

## 🔄 Prototype Flow

```
Welcome → Login → Home → Doctor Listing → Doctor Profile → Book Appointment → Booking Confirmed
                  ↓                                                               ↓
               Profile Screen                                                  Back to Home
```

**Full connections:**
- Welcome → Get Started / Log in → **Login**
- Login → Send OTP / Google → **Home**
- Home → Search / See All → **Doctor Listing**
- Home → Doctor cards → **Doctor Profile**
- Doctor Listing → Doctor card → **Doctor Profile**
- Doctor Listing → Book Now → **Book Appointment**
- Doctor Profile → Book Appointment → **Book Appointment**
- Book Appointment → Confirm → **Booking Confirmed**
- Booking Confirmed → Back to Home → **Home**
- Profile → My Appointments → **Booking Confirmed**
- Profile → Saved Doctors → **Doctor Listing**
- Profile → Log Out → **Welcome**
- Bottom nav: Home / Appointments / Profile — all screens

---

## 📁 Repository Contents

```
├── README.md                              ← This file
├── moodboard.png                          ← Design direction + colour palette
├── Prudential_Infotech_All_Screens.pdf    ← All 8 screens exported
├── Prudential_Infotech_Doctor_App_README.docx  ← Full case study document
└── screens/
    ├── Welcome_Screen.png
    ├── login.png
    ├── homescreen.png
    ├── DOCTOR_LISTING.png
    ├── DOCTOR_PROFILE.png
    ├── booking.png
    ├── book_confirm.png
    └── PROFILE.png
```

---

## 👩‍🎨 Designer

**Aashvi Agarwal**  
2nd Year · Computer Science & Design  
FLAME University, Pune  