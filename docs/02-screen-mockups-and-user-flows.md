# 02. Screen Mockups and User Flows (High-Fidelity Spec)

This section defines every required screen, hierarchy, interaction, and responsive behavior.

## Global Navigation (All Public/User Screens)

Top fixed glass navbar:
- Left: SevaNow logo (click -> Landing Page)
- Right (logged out): Start Booking, Login, Admin
- Right (logged in): Start Booking, Profile, Logout

Navbar behavior:
- Scroll state adds stronger blur and border opacity
- Mobile transforms to compact top bar with right-side menu sheet

---

## 1) Landing Page

### Desktop layout (1440x1024 reference)
- Hero panel with gradient glow halo
- How It Works 3-step cards
- Voice Showcase with animated mic visualization mock
- Testimonials multi-row marquee
- Final CTA strip

### Component hierarchy
- `AppShell`
- `TopNav`
- `HeroSection`
- `HowItWorksSection`
- `VoiceShowcaseSection`
- `TestimonialsSection`
- `FinalCTASection`
- `Footer`

### Button interactions
- Start Booking -> Booking Interface
- Login -> User Login Page
- Admin -> Admin Login Page
- Logo -> Landing Page

### Motion notes
- Hero CTA fade/slide-in sequence
- Glow pulses behind primary CTA
- Testimonials rows auto-scroll alternating directions

---

## 2) User Login Page

### Layout
- Centered glass card over dark gradient
- Inputs: Email, Password
- Primary Login button
- Continue with Google secondary button
- Switch to Sign Up text link
- Back to Home text action

### Interaction outcomes
- Login valid -> Booking Interface
- Login invalid -> inline field or form-level error
- Continue with Google -> OAuth loading state (UI only), then Booking Interface
- Switch to Sign Up -> Sign Up Page
- Back to Home -> Landing Page

### Error state
- Inline error below failing input
- Form message: "Invalid email or password."

---

## 3) Sign Up Page

### Layout
- Same shell as login for visual consistency
- Inputs: Full Name, Email, Password, Confirm Password
- Create Account button
- Already have account link

### Interaction outcomes
- Create Account valid -> Booking Interface
- Password mismatch -> inline error under Confirm Password
- Already have account -> Login Page

---

## 4) Booking Interface (Core)

### Desktop layout
- Left (70%): scrollable chat transcript panel
- Bottom sticky composer:
  - Text input
  - Mic button
  - Send button
- Right (30%): live booking preview card

### Mobile layout
- Full-screen chat experience
- Preview card collapses into bottom sheet or inline expandable card
- Sticky composer remains pinned

### Chat flow sequence
1. User enters text or taps mic and speaks.
2. User message appears immediately.
3. AI typing indicator appears.
4. AI response bubble appears with parsed details.
5. Booking preview card updates fields:
   - Service Type
   - Issue
   - Date and Time
   - Urgency
   - Address

### Clarification flow
- If missing details, AI asks targeted question
- Quick reply chips appear (for example: "Today", "Tomorrow", "This weekend")
- Selection inserts answer and refreshes preview card

### Preview card actions
- Confirm Booking -> Confirmation Page
- Edit -> Editable form modal with all fields

### Voice interaction visuals
- Mic active state:
  - Electric ring pulse
  - Animated soundwave
  - "Listening..." label
  - Live transcript line appears above composer
- Mic tap again -> stop listening, convert transcript to draft message

---

## 5) Confirmation Page

### Layout
- Center success state card
- Large success icon with subtle pop animation
- Booking ID row + Copy button
- Booking summary card
- Return Home button
- View My Bookings button

### Interactions
- Copy button -> tooltip "Copied"
- Return Home -> Landing Page
- View My Bookings -> User Dashboard

---

## 6) User Dashboard

### Layout
- Header with user greeting and filter/search controls
- Table columns:
  - Booking ID
  - Service
  - Date
  - Status
  - Actions

### Actions
- View Details -> Booking details modal
- Cancel Booking -> confirmation modal
- Confirm cancel in modal -> row status changes to Cancelled

### Empty state
- Illustration + text: "No bookings yet. Start your first booking."
- CTA -> Start Booking

---

## 7) Admin Login Page

### Layout
- Minimal secure login card
- Email input
- Password input
- Login button
- Back to Home text link

### Interaction outcomes
- Valid login -> Admin Dashboard
- Invalid login -> inline error

---

## 8) Admin Dashboard

### Desktop layout
- Left sidebar (Bookings, Users, Logout)
- Main content booking management table

### Main table columns
- Booking ID
- User
- Service
- Urgency
- Status
- Date

### Row interaction
- Row click -> detail modal

### Detail modal actions
- Mark Confirmed
- Mark Completed
- Delete Booking

### Action results
- Mark Confirmed -> status badge updates to Confirmed
- Mark Completed -> status badge updates to Completed
- Delete Booking -> delete confirmation then row removed

### Mobile behavior
- Sidebar collapses into top drawer
- Table horizontally scrollable with sticky first column
- Critical actions pinned in modal footer

---

## Testimonials Animation Spec

Three marquee rows:
- Row 1 -> left
- Row 2 -> right
- Row 3 -> left

Card style:
- mixed widths (small/medium/large)
- glass blur backgrounds
- soft shadow depth
- infinite linear loop with seamless duplicate track

---

## Responsive Behavior Summary

- Landing sections stack vertically on mobile
- Booking chat occupies full screen on mobile
- Admin tables scroll horizontally on smaller widths
- Sticky bottom actions for chat and key CTAs
- Modals become full-height sheets on mobile

