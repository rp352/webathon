# 03. Click Map and Interaction States

## A) Click-to-Screen Mapping

| Source Screen | Element | Resulting Screen/State |
|---|---|---|
| Landing | Logo | Landing |
| Landing | Start Booking | Booking Interface |
| Landing | Login | User Login |
| Landing | Admin | Admin Login |
| User Login | Login (valid) | Booking Interface |
| User Login | Continue with Google | Booking Interface |
| User Login | Switch to Sign Up | Sign Up |
| User Login | Back to Home | Landing |
| Sign Up | Create Account (valid) | Booking Interface |
| Sign Up | Already have account | User Login |
| Booking Interface | Send | Chat updates + AI typing + preview refresh |
| Booking Interface | Mic (start) | Listening state with wave animation |
| Booking Interface | Mic (stop) | Transcript injected into composer |
| Booking Interface | Quick reply chip | Chat answer posted + preview refresh |
| Booking Interface | Edit | Editable form modal |
| Booking Interface | Confirm Booking | Confirmation Page |
| Confirmation | Return Home | Landing |
| Confirmation | View My Bookings | User Dashboard |
| Confirmation | Copy Booking ID | Clipboard success toast |
| User Dashboard | View Details | Booking detail modal |
| User Dashboard | Cancel Booking | Cancel confirmation modal |
| Admin Login | Login (valid) | Admin Dashboard |
| Admin Dashboard | Sidebar Bookings | Bookings table view |
| Admin Dashboard | Sidebar Users | Users table view |
| Admin Dashboard | Sidebar Logout | Landing (logged out) |
| Admin Dashboard | Row click | Admin detail modal |
| Admin Detail Modal | Mark Confirmed | Status updated to Confirmed |
| Admin Detail Modal | Mark Completed | Status updated to Completed |
| Admin Detail Modal | Delete Booking | Delete confirmation then row removed |

## B) Interaction State System

### 1. Hover
- Buttons brighten by 6-10% and raise by 1-2px
- Cards increase border opacity
- Table rows show tinted hover background

### 2. Focus
- 2px electric blue outline
- Input borders switch to accent-electric
- Focus ring always visible for keyboard users

### 3. Active/Pressed
- Button compresses slightly
- Glow reduces for tactile feedback

### 4. Disabled
- Opacity reduced to ~45%
- Cursor and click disabled
- No glow effect

### 5. Loading
- Buttons show spinner + label ("Loading..." or context-specific)
- Chat shows AI typing dots
- Tables show skeleton rows

### 6. Error
- Inline error text under field
- Form-level alert region for submission failures
- Retry actions visible

### 7. Empty State
- User Dashboard no bookings illustration + CTA
- Admin table no results message + clear filters option

### 8. Network Error
- Banner at top: "You are offline. Reconnect and retry."
- Persist unsent chat input locally (UI expectation)
- Retry button near failed action

## C) User Journey (End-to-End)

### Primary user path
1. Landing -> Start Booking
2. Booking chat -> AI clarifies details
3. User confirms booking
4. Confirmation screen shows booking ID
5. User opens dashboard to track status

### Alternate auth-first path
1. Landing -> Login or Sign Up
2. Auth success -> Booking Interface
3. Continue same booking flow

### Admin operations path
1. Admin Login
2. Admin Dashboard bookings table
3. Open modal from row
4. Mark Confirmed/Completed or Delete

## D) Component Hierarchy Summary

- `TopNav`
- `HeroSection`
- `HowItWorksCards`
- `VoiceShowcase`
- `TestimonialsMarquee`
- `AuthCard`
- `ChatPanel`
- `ChatComposer`
- `PreviewCard`
- `ConfirmationCard`
- `DataTable`
- `StatusBadge`
- `ActionModal`
- `Sidebar`

## E) Acceptance Checklist

- Full page coverage: Landing, Login, Sign Up, Booking, Confirmation, User Dashboard, Admin Login, Admin Dashboard
- Every required button has defined destination/state outcome
- Voice interaction visual states documented
- Testimonial directional animation documented
- State handling documented: hover, focus, active, disabled, loading, error, empty, network error
- Responsive desktop/tablet/mobile behavior documented

