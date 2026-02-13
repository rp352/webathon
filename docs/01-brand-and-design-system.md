# 01. SevaNow Brand and Design System

## 1) Brand Foundation

- Brand name: **SevaNow**
- Tagline: **Book services. Just speak.**
- Tone: premium, warm, reliable, non-technical, multilingual-friendly
- Visual style: dark navy/deep blue gradient, glassmorphism, electric blue accents, soft glow depth

## 2) Color Tokens

| Token | Hex | Usage |
|---|---|---|
| `bg-900` | `#060B1A` | Primary page background |
| `bg-800` | `#0B1430` | Secondary dark layers |
| `bg-gradient-start` | `#09132A` | Gradient top |
| `bg-gradient-end` | `#102E6B` | Gradient bottom |
| `glass-fill` | `rgba(255,255,255,0.08)` | Glass surfaces |
| `glass-stroke` | `rgba(255,255,255,0.20)` | Glass borders |
| `accent-electric` | `#2EA8FF` | Primary CTA, focus, active states |
| `accent-electric-strong` | `#1591F2` | Hover/pressed CTA |
| `accent-glow` | `rgba(46,168,255,0.45)` | Glow shadows |
| `success` | `#22C55E` | Confirmed/success states |
| `warning` | `#F59E0B` | Urgency medium/warning |
| `danger` | `#EF4444` | Error/cancel/delete |
| `text-primary` | `#F4F8FF` | High-contrast text |
| `text-secondary` | `#B9C7E6` | Supporting text |
| `text-muted` | `#8B98B8` | Placeholder/metadata |

Background treatment:
- Base page uses vertical gradient from `bg-gradient-start` to `bg-gradient-end`
- Layered radial glows behind hero/chat preview using `accent-glow`

## 3) Typography System

Primary font family:
- `Inter`, `Manrope`, `Segoe UI`, sans-serif fallback

Type scale (desktop):
- Display: 56/64, weight 700
- H1: 44/52, weight 700
- H2: 32/40, weight 700
- H3: 24/32, weight 600
- Body L: 18/28, weight 400
- Body M: 16/24, weight 400
- Body S: 14/20, weight 400
- Caption: 12/16, weight 500

Type scale (mobile):
- Display: 36/42
- H1: 30/38
- H2: 24/32
- Body M remains 16/24

## 4) Spacing, Sizing, Radius, Elevation

8px spacing grid:
- `space-1=8`, `space-2=16`, `space-3=24`, `space-4=32`, `space-5=40`, `space-6=48`, `space-8=64`

Corner radii:
- Small controls: 10
- Inputs/buttons/cards: 14
- Modal/sheet: 20
- Pill badges: 999

Shadow depth:
- `depth-1`: subtle ambient shadow for cards
- `depth-2`: stronger glass panel lift
- `depth-glow`: electric blue outer glow for active mic/CTA

## 5) Grid and Breakpoints

Breakpoints:
- Mobile: 320-767
- Tablet: 768-1023
- Desktop: 1024+

Layout:
- Desktop: 12-column grid, max width 1280
- Tablet: 8-column grid
- Mobile: 4-column stacked layout

## 6) Core Components (Library)

### Buttons

Variants:
- Primary (electric blue fill)
- Secondary (glass outline)
- Tertiary (text only)
- Danger (red accent)

States:
- Default, Hover, Focus-visible, Active, Disabled, Loading

### Inputs

Types:
- Text, Email, Password, Date, Multiline text area, Search

States:
- Default, Hover, Focus, Filled, Error, Disabled

Error presentation:
- Inline message below field in `danger`
- Red border + red icon optional

### Chat Bubbles

Variants:
- User bubble (right aligned, electric tint)
- AI bubble (left aligned, glass background)
- System bubble (centered status)

### Cards

Types:
- Service card
- Booking preview card
- Testimonial glass card
- Summary card

### Modals

Types:
- Editable booking form modal
- Booking detail modal
- Cancel confirmation modal
- Admin booking action modal

### Navigation

- Fixed top nav with glass blur
- Left logo click returns to landing
- Right actions: Start Booking, Login, Admin, Profile, Logout (contextual)

### Sidebar (Admin)

Items:
- Bookings
- Users
- Logout

Active item has electric border and glow strip.

### Tables

- Used in User Dashboard and Admin Dashboard
- Sticky header
- Status badges inside rows
- Horizontal scroll enabled on mobile

### Tags and Badges

Status badges:
- Pending (neutral blue-gray)
- Confirmed (green)
- Completed (accent blue)
- Cancelled (red)

Urgency tags:
- Low, Medium, High mapped to green/amber/red

## 7) Accessibility Rules

- Minimum contrast: WCAG AA for body text and controls
- Focus ring always visible on keyboard navigation
- Touch target min size: 44x44
- Voice controls include transcript fallback text
- Form labels always visible (no label-only placeholders)

## 8) Microcopy Library

- Chat starter: "I need an electrician tomorrow evening."
- Confirmation success: "Your booking has been successfully scheduled."
- Generic error: "Something went wrong. Please try again."
- Network error: "You are offline. Reconnect and retry."

