# VHS Animal Wellness Center — System Documentation

> Last Updated: March 2026 | Version: 2.0 | Status: Frontend-Only (Backend-Ready)

---

## 1. Project Overview

VHS Animal Wellness Center is a veterinary clinic management system split into three layers:

| Layer | Directory | Audience |
|---|---|---|
| Public Website | `web-page/` | Pet owners / general public |
| User Dashboard | `user/` | Registered clients |
| Admin Dashboard | `admin/` | Clinic staff |

All scripts are **self-contained** — no `api.js` or `auth-check.js` dependency. Backend integration points are marked with comments throughout the code.

---

## 2. File Structure

```
VHS-System/
├── web-page/
│   ├── index.html              # Homepage (hero, services, team, CTA)
│   ├── services.html           # Services detail page
│   ├── about.html              # About / team page
│   ├── contact.html            # Contact form page
│   ├── script.js               # All website JS (modal, login, booking, chatbot)
│   ├── style.css               # Website styles
│   └── image/
│       ├── vhs-assets/vhs-logo.png
│       ├── section-image/      # section-cat.png, section-dog.png
│       └── service-bg-image/   # service-vaccine.jpg, service-vet-consult.jpg
│
├── admin/
│   ├── index.html              # Dashboard overview + stats
│   ├── accounts.html           # Pending registrations, staff, clients
│   ├── appointments.html       # Calendar + pending + all appointments
│   ├── clients-pets.html       # Pet owners + pets records
│   ├── website.html            # Announcements + service content mgmt
│   ├── admin-script.js         # All admin JS (modals, calendar, actions)
│   ├── admin-style.css         # Admin styles + responsive layout
│   └── admin-enhancements.css  # Additive visual enhancements (loaded after main)
│
├── clerk/
│   ├── index.html              # Clerk dashboard overview
│   ├── appointments.html       # Appointment management (approve/reject)
│   ├── clients.html            # Client registration + add new client
│   ├── clients-pets.html       # View clients & pets
│   ├── clerk-script.js         # Clerk JS (restricted permissions)
│   └── clerk-style.css         # Imports admin styles + teal accent override
│
├── user/
│   ├── index.html              # User dashboard (all sections in one page)
│   ├── user-script.js          # All user JS (profile, appointments, pets)
│   ├── user-style.css          # User styles + responsive layout
│   └── user-enhancements.css   # Additive visual enhancements (loaded after main)
│
├── shared/
│   ├── vhs-ui.css              # Enhanced toast + modal styles (used by all dashboards)
│   └── vhs-ui.js               # showToast(), confirmAction(), showPrompt(), showAlert(), showUnderWork()
│
└── SYSTEM_DOCUMENTATION.md
```

---

## 3. Authentication & Session

### Hardcoded Credentials (Replace with backend fetch)

| Role | Email | Password | Redirects To |
|---|---|---|---|
| Admin | `admin@vhs.com` | `admin123` | `../admin/index.html` |
| Clerk | `clerk@vhs.com` | `clerk123` | `../clerk/index.html` |
| User | `maria@vhs.com` | `user123` | `../user/index.html` |

### sessionStorage Key

```js
sessionStorage.setItem('vhs_user', JSON.stringify({ email, role }));
// role: 'admin' | 'user'
```

Key name: `vhs_user`
Set in: `web-page/script.js` → login form submit handler
Cleared in: `admin/admin-script.js` and `user/user-script.js` → logout handler (`sessionStorage.clear()`)

### Backend Swap Point (`web-page/script.js`)

```js
// REPLACE THIS BLOCK with a real fetch:
const USERS = {
  'admin@vhs.com': { password: 'admin123', role: 'admin' },
  'maria@vhs.com': { password: 'user123',  role: 'user'  }
};
// Replace with:
// const res = await fetch('/api/auth/login', { method: 'POST', body: JSON.stringify({ email, password }) });
// const data = await res.json();
// if (data.token) { sessionStorage.setItem('vhs_user', JSON.stringify(data.user)); ... }
```

---

## 4. Web-Page Script (`web-page/script.js`)

### Form Field IDs

#### Guest Booking Form (`#guestForm`)
| Field ID | Type | Description |
|---|---|---|
| `guestName` | text | Owner full name |
| `guestEmail` | email | Owner email |
| `guestPhone` | tel | 11-digit PH number (validated: `/^[0-9]{11}$/`) |
| `guestPetName` | text | Pet name |
| `guestPetSpecies` | select | Pet species/type |
| `guestService` | select | Service requested |
| `guestDate` | date | Appointment date (min: today) |
| `guestTime` | time | Appointment time |
| `guestNotes` | textarea | Additional notes |
| `guestAgreeTerms` | checkbox | Must be checked to submit |

#### Login Form (`#loginForm`)
| Field ID | Type | Description |
|---|---|---|
| `loginEmail` | email | User email |
| `loginPassword` | password | User password |
| `loginError` | div | Error message display element |

#### Sign Up Form (`#signupForm`)
| Field ID | Type | Description |
|---|---|---|
| `signupName` | text | Full name |
| `signupEmail` | email | Email address |
| `signupPhone` | tel | 11-digit PH number |
| `signupPassword` | password | Min 8 chars, 1 number, 1 special char |
| `signupConfirmPassword` | password | Must match signupPassword |
| `signupAgreeTerms` | checkbox | Must be checked to submit |

### Data Objects Built on Submit

```js
// Guest Booking — POST to /api/appointments/guest
const guestData = {
  ownerName:  String,   // guestName
  email:      String,   // guestEmail
  phone:      String,   // guestPhone (11 digits)
  petName:    String,   // guestPetName
  petSpecies: String,   // guestPetSpecies
  service:    String,   // guestService
  date:       String,   // guestDate (YYYY-MM-DD)
  time:       String,   // guestTime (HH:MM)
  notes:      String    // guestNotes
};

// Sign Up — POST to /api/auth/register
const signupData = {
  fullName:        String,  // signupName
  email:           String,  // signupEmail
  phone:           String,  // signupPhone
  password:        String,  // signupPassword
  confirmPassword: String   // signupConfirmPassword
};
```

### Key Functions

| Function | Trigger | Description |
|---|---|---|
| `openModal()` | Book Now buttons | Opens booking modal, defaults to guest form |
| `closeModal()` | Close btn / backdrop / Escape | Closes modal |
| `showForm(el)` | Switch links | Hides all forms, shows target form |
| `resetModal()` | — | Resets all forms and shows guest form |
| `toggleMenu()` | Hamburger click | Opens/closes mobile nav |
| `closeMenu()` | Overlay / nav link click | Closes mobile nav |
| `openTermsPopup()` | `.terms-link` click | Shows T&C popup |
| `closeTermsPopup()` | Close btn / backdrop | Hides T&C popup |
| `sendMessage()` | Chatbot send btn / Enter | Sends chatbot message (placeholder) |
| `addMessage(text, sender)` | Internal | Appends message bubble to chat |
| `nextHeroPet()` | setInterval 5s | Advances hero pet carousel |
| `nextBgSlide()` | setInterval 5s | Advances about page background slideshow |

### Button IDs (Modal Triggers)
| ID | Location | Opens |
|---|---|---|
| `navGuestBtn` | Navbar | Guest form |
| `navLoginBtn` | Navbar | Login form |
| `heroGuestBtn` | Hero section | Guest form |
| `heroLoginBtn` | Hero section | Login form |
| `ctaGuestBtn` | CTA section | Guest form |
| `ctaLoginBtn` | CTA section | Login form |
| `servicesGuestBtn` | Services page | Guest form |
| `servicesLoginBtn` | Services page | Login form |

### Validation Rules
- Phone: `/^[0-9]{11}$/` — must be exactly 11 digits
- Password: min 8 chars + `/\d/` (number) + `/[!@#$%^&*(),.?":{}|<>]/` (special char)
- Confirm password: must match password
- Terms checkbox: must be checked

---

## 5. Admin Script (`admin/admin-script.js`)

### CalendarState Object

```js
const CalendarState = {
  currentMonth: Number,   // 0–11, initialized to new Date().getMonth()
  currentYear:  Number,   // initialized to new Date().getFullYear()
  currentView:  String,   // 'month' | 'week' | 'day'
  appointments: [
    {
      id:      Number,   // unique appointment ID
      date:    String,   // 'YYYY-MM-DD' — generated via _calDate(monthOffset, day)
      owner:   String,   // owner full name
      pet:     String,   // pet name
      service: String,   // service label
      type:    String    // 'vaccination' | 'checkup' | 'grooming' | 'deworming'
    }
  ]
};
```

`_calDate(monthOffset, day)` — helper that returns a date string relative to today's month. Used to keep mock data always near the current date.

### Key Functions

| Function | Description | Backend Hook |
|---|---|---|
| `showToast(message, type)` | Shows toast notification. type: `success/error/warning/info` | — |
| `confirmAction(message, onConfirm)` | Custom confirm modal (no browser confirm) | — |
| `showPrompt(message, default, onConfirm)` | Custom input modal | — |
| `toggleSidebar()` | Opens/closes mobile sidebar | — |
| `initLogout()` | Binds logout button, clears session, redirects | `POST /api/auth/logout` |
| `removeRow(id)` | Fades out and removes a `tr[data-id]` | — |
| `updateBadge(selector, delta)` | Increments/decrements sidebar badge count | — |
| `approveAccount(id)` | Confirm → remove row → toast | `PATCH /api/accounts/:id/approve` |
| `rejectAccount(id)` | Prompt reason → remove row → toast | `PATCH /api/accounts/:id/reject` |
| `activateClient(id)` | Confirm → toast | `PATCH /api/clients/:id/activate` |
| `deactivateClient(id)` | Confirm → toast | `PATCH /api/clients/:id/deactivate` |
| `approveAppointment(id)` | Confirm → remove row → toast | `PATCH /api/appointments/:id/approve` |
| `rejectAppointment(id)` | Prompt reason → remove row → toast | `PATCH /api/appointments/:id/reject` |
| `markComplete(id)` | Confirm → toast | `PATCH /api/appointments/:id/complete` |
| `cancelAppointment(id)` | Confirm → toast | `DELETE /api/appointments/:id` |
| `openCreateStaffModal()` | Shows `#createStaffModal` | — |
| `submitStaffAccount(e)` | Validates + creates staff | `POST /api/staff` |
| `generateCalendar()` | Renders calendar grid from CalendarState | `GET /api/appointments?month=&year=` |
| `updateCalendarDisplay()` | Updates month label + re-renders | — |
| `previousMonth()` | Decrements month, re-renders | — |
| `nextMonth()` | Increments month, re-renders | — |
| `goToToday()` | Resets to current month | — |
| `setCalendarView(view)` | Sets month/week/day toggle | — |
| `addAnnouncement()` | Toast placeholder | `POST /api/announcements` |
| `editAnnouncement(id)` | Toast placeholder | `PATCH /api/announcements/:id` |
| `deleteAnnouncement(id)` | Confirm → toast | `DELETE /api/announcements/:id` |
| `setupSearch()` | Binds all `input[type="search"]` for table row filtering | — |
| `setupFilters()` | Binds all `select[id^="filter"]` for table row filtering | — |
| `setupTabs()` | Binds `.tab-btn` to show/hide `.tab-content` | — |
| `setupModals()` | Binds `.modal-overlay` backdrop close + `.modal-close` buttons | — |
| `autoLabelTables()` | Adds `data-label` to `td` for mobile card layout | — |

### Modal IDs (Admin)
| ID | Page | Purpose |
|---|---|---|
| `createStaffModal` | accounts.html | Create new staff account |
| `ownerProfileModal` | clients-pets.html | View owner profile |
| `petProfileModal` | clients-pets.html | View pet profile |

### Create Staff Form Fields (`#createStaffForm`)
| Field Name | Type | Description |
|---|---|---|
| `staffName` | text | Full name |
| `staffEmail` | email | Staff email |
| `staffRole` | select | Role/position |
| `staffPassword` | password | Password |
| `staffConfirmPassword` | password | Must match staffPassword |

---

## 6. User Script (`user/user-script.js`)

### _profileSnapshot Object

```js
let _profileSnapshot = {
  name:       String,   // value of #profileName at edit start
  email:      String,   // value of #profileEmail at edit start
  phone:      String,   // value of #profilePhone at edit start
  address:    String,   // value of #profileAddress at edit start
  avatarSrc:  String,   // img.src of #avatarPreviewImg at edit start
  avatarShow: Boolean   // whether avatar img was visible (not emoji fallback)
};
// null when not in edit mode
```

### Profile Field IDs
| ID | Type | Description |
|---|---|---|
| `profileName` | input | Full name (disabled outside edit mode) |
| `profileEmail` | input | Email (disabled outside edit mode) |
| `profilePhone` | input | Phone (disabled outside edit mode) |
| `profileAddress` | input | Address (disabled outside edit mode) |
| `avatarPreviewImg` | img | Profile picture preview in card |
| `avatarPreviewEmoji` | span | Emoji fallback when no image |
| `sidebarAvatarImg` | img | Sidebar avatar image |
| `sidebarAvatarEmoji` | span | Sidebar emoji fallback |
| `avatarInput` | file | Hidden file input for image upload |
| `editProfileBtn` | button | Enters edit mode |
| `avatarActions` | div | Upload/Remove buttons (hidden outside edit) |
| `passwordSection` | div | Change password section (hidden outside edit) |
| `profileFormActions` | div | Save/Cancel buttons (hidden outside edit) |
| `currentPassword` | input | Current password (optional, only validated if any pw field touched) |
| `newPassword` | input | New password (min 8 chars) |
| `confirmPassword` | input | Must match newPassword |

### Key Functions

| Function | Description | Backend Hook |
|---|---|---|
| `showSection(name)` | Shows `#section-{name}`, updates sidebar active state | — |
| `showToast(message, type)` | Toast notification | — |
| `showConfirm(message, icon, title, onConfirm)` | Custom confirm modal | — |
| `closeConfirm()` | Closes confirm modal | — |
| `openModal(id)` | Shows modal by ID, sets date min to today | — |
| `closeModal(id)` | Hides modal, resets form | — |
| `initLogout()` | Confirm → clear session → redirect | `POST /api/auth/logout` |
| `toggleEditProfile()` | Snapshots state, unlocks fields, shows edit UI | — |
| `cancelEditProfile()` | Reverts all fields + avatar to snapshot | — |
| `saveProfile()` | Validates pw if touched, commits avatar to sidebar | `PATCH /api/users/me` |
| `handleAvatarUpload(e)` | FileReader → updates preview only (not committed until Save) | `POST /api/users/me/avatar` |
| `removeAvatar()` | Clears preview only (not committed until Save) | — |
| `_setAvatarDisplay(src, show)` | Internal — syncs preview + sidebar avatar | — |
| `openBookModal()` | Opens `#bookModal` | — |
| `submitBooking(e)` | Closes modal, shows toast | `POST /api/appointments` |
| `viewAppt(id)` | Toast placeholder | `GET /api/appointments/:id` |
| `rescheduleAppt(id)` | Confirm → open book modal | `PATCH /api/appointments/:id` |
| `cancelAppt(id)` | Confirm → fade remove row | `DELETE /api/appointments/:id` |
| `openAddPetModal()` | Resets form, opens `#petModal` | — |
| `openEditPetModal(id)` | Opens `#petModal` in edit mode | `GET /api/pets/:id` |
| `submitPet(e)` | Add or update pet | `POST /api/pets` or `PATCH /api/pets/:id` |
| `toggleHistory(id)` | Shows/hides pet history section by ID | — |
| `autoLabelTables()` | Adds `data-label` to `td` for mobile card layout | — |

### Modal IDs (User)
| ID | Purpose |
|---|---|
| `bookModal` | Book new appointment |
| `petModal` | Add / edit pet |
| `confirmModal` | Reusable confirm dialog |

### Confirm Modal Elements
| ID | Description |
|---|---|
| `confirmModal` | Modal overlay |
| `confirmIcon` | Emoji icon (e.g. `⚠️`, `👋`, `❌`) |
| `confirmTitle` | Modal title text |
| `confirmMessage` | Modal body message |
| `confirmOkBtn` | OK / confirm button |

### Appointment Table & Filter IDs
| ID | Description |
|---|---|
| `apptTable` | Appointments table (rows have `data-id`) |
| `searchAppts` | Search input — filters rows by text |
| `filterApptStatus` | Select — filters by status value |

---

## 7. CSS Variables Reference

Both `admin/admin-style.css` and `user/user-style.css` share the same `:root` variables:

| Variable | Value | Usage |
|---|---|---|
| `--primary` | `#6d4ab1` | Main purple — buttons, accents, sidebar active |
| `--primary-dark` | `#5a3d94` | Hover states, darker purple |
| `--primary-light` | `#8b5cf6` | Light purple accents |
| `--secondary` | `#ffaa00` | Gold/yellow — highlights, badges, CTA |
| `--secondary-dark` | `#f59e0b` | Darker gold |
| `--dark` | `#170741` | Deep navy-purple — navbar gradient start |
| `--text` | `#fdfefd` | Light text (on dark backgrounds) |
| `--text-dark` | `#1a202c` | Dark text (on light backgrounds) |
| `--text-dim` | `rgba(26,32,44,0.7)` | Muted/secondary text |
| `--bg-light` | `#f8f9fa` | Page background |
| `--bg-white` | `#ffffff` | Card/panel background |
| `--border` | `#e2e8f0` | Borders, dividers |
| `--success` | `#10b981` | Success states, green toasts |
| `--warning` | `#f59e0b` | Warning states, yellow toasts |
| `--error` | `#ef4444` | Error states, red toasts |
| `--info` | `#3b82f6` | Info states, blue toasts |
| `--shadow-sm` | `0 2px 8px rgba(0,0,0,0.04)` | Subtle card shadow |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,0.08)` | Default card shadow |
| `--shadow-lg` | `0 8px 24px rgba(0,0,0,0.12)` | Elevated shadow |
| `--shadow-xl` | `0 20px 60px rgba(0,0,0,0.15)` | Modal/overlay shadow |
| `--radius` | `0.75rem` | Default border radius |
| `--radius-sm` | `0.5rem` | Small radius |
| `--radius-lg` | `1rem` | Large radius |
| `--transition` | `0.3s cubic-bezier(0.4,0,0.2,1)` | Standard transition |
| `--sidebar-width` | `260px` | Sidebar expanded width |
| `--sidebar-collapsed` | `70px` | Sidebar collapsed (admin only) |
| `--navbar-height` | `70px` | Fixed top navbar height |

---

## 8. Clinic Information

| Field | Value |
|---|---|
| Name | VHS Animal Wellness Center |
| Address | 834 Aurora Blvd cor Driod St, Kaunlaran, Cubao, Quezon City, 1111 |
| Phone | 0917 108 4174 |
| Email | vhs.animalwellness@gmail.com |
| Hours (Mon–Thu) | 9:00 AM – 6:00 PM |
| Hours (Fri–Sun) | 10:00 AM – 7:00 PM |

---

## 9. Responsive Breakpoints

| Breakpoint | Behavior |
|---|---|
| `> 768px` | Sidebar always visible, hamburger hidden |
| `≤ 768px` | Sidebar hidden, slides in from left on hamburger click |
| `≤ 480px` | Stat cards go 2×2 grid, tables become horizontal card carousel |
| `min-width: 320px` | Minimum supported width |

---

## 10. Backend Integration Checklist

When connecting a backend, replace these frontend stubs:

### Authentication
- [ ] `web-page/script.js` — `USERS` object → `POST /api/auth/login`
- [ ] `admin/admin-script.js` `initLogout()` → `POST /api/auth/logout`
- [ ] `user/user-script.js` `initLogout()` → `POST /api/auth/logout`
- [ ] Replace `sessionStorage` with proper JWT/cookie session management

### Appointments
- [ ] Guest booking submit → `POST /api/appointments/guest`
- [ ] User booking submit → `POST /api/appointments`
- [ ] `approveAppointment(id)` → `PATCH /api/appointments/:id/approve`
- [ ] `rejectAppointment(id)` → `PATCH /api/appointments/:id/reject`
- [ ] `markComplete(id)` → `PATCH /api/appointments/:id/complete`
- [ ] `cancelAppointment(id)` / `cancelAppt(id)` → `DELETE /api/appointments/:id`
- [ ] `generateCalendar()` → `GET /api/appointments?month=&year=`

### Accounts
- [ ] Sign up submit → `POST /api/auth/register`
- [ ] `approveAccount(id)` → `PATCH /api/accounts/:id/approve`
- [ ] `rejectAccount(id)` → `PATCH /api/accounts/:id/reject`
- [ ] `activateClient(id)` → `PATCH /api/clients/:id/activate`
- [ ] `deactivateClient(id)` → `PATCH /api/clients/:id/deactivate`
- [ ] `submitStaffAccount(e)` → `POST /api/staff`

### User Profile
- [ ] `saveProfile()` → `PATCH /api/users/me`
- [ ] `handleAvatarUpload(e)` → `POST /api/users/me/avatar` (multipart/form-data)
- [ ] Load profile on page init → `GET /api/users/me`

### Pets
- [ ] `submitPet(e)` add → `POST /api/pets`
- [ ] `submitPet(e)` edit → `PATCH /api/pets/:id`
- [ ] `openEditPetModal(id)` → `GET /api/pets/:id`

### Content Management
- [ ] `addAnnouncement()` → `POST /api/announcements`
- [ ] `editAnnouncement(id)` → `PATCH /api/announcements/:id`
- [ ] `deleteAnnouncement(id)` → `DELETE /api/announcements/:id`

---

## 11. Security Notes (Production Checklist)

- Replace hardcoded credentials with hashed passwords (bcrypt)
- Use HTTPS/SSL
- Implement JWT or session-based auth with refresh tokens
- Add CSRF protection on all POST/PATCH/DELETE endpoints
- Sanitize all user inputs server-side
- Store credentials in environment variables, never in source code
- Add rate limiting on login endpoint
- Validate file uploads server-side (type, size, virus scan)

---

## 12. Browser Support

Chrome, Firefox, Safari, Edge, Opera — last 2 major versions. JavaScript and CSS3 required.
