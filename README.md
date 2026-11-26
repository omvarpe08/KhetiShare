# KhetiShare — Agricultural Equipment Rental Platform

**Tagline:** *Better Equipment. Higher Yields.*

KhetiShare connects Indian farmers who need modern agricultural machinery with local equipment owners who want to rent out their tractors, rotavators, harvesters, and cultivators and earn steady income.

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite
- **Styling & UI:** Tailwind CSS, Shadcn-style accessible components, Lucide React icons
- **Backend (Firebase Modular SDK):**
  - Firebase Authentication (Phone + Password & Password Reset)
  - Cloud Firestore (`users`, `equipment`, `bookings` collections + `firestore.rules`)
  - Firebase Storage (Multi-photo equipment uploads + `storage.rules`)
- **Testing:** Vitest

## Key Features Implemented

- **Landing Page:** Hero banner, search bar, categories, 3-step How It Works, Farmer & Owner benefits, testimonials, and contact footer.
- **Authentication:** Login/Sign Up tabs with phone number + password, role selection (`Farmer` / `Equipment Owner`), Forgot Password, WhatsApp support link, and one-click Demo Farmer / Demo Owner login.
- **Farmer Dashboard:** Search, category tiles, Popular equipment, Nearby equipment, Recently viewed equipment, and My Bookings snapshot.
- **Equipment Listing & Filters:** Filter by category, max daily price (₹), max distance (km), availability status, and equipment condition.
- **Equipment Details & Booking Flow:** Multi-photo carousel, technical specifications (HP, fuel type, condition), verified owner card with Call & WhatsApp buttons, live date availability check, and transparent **₹100 total platform commission** breakdown (**₹50 farmer fee + ₹50 owner fee**).
- **Booking State Machine & Overlap Prevention:** Bookings start as `Pending` until the equipment owner explicitly accepts (`Confirmed`) or rejects (`Rejected`). Overlapping `Confirmed` date ranges are blocked both at booking creation and at owner confirmation.
- **Owner Dashboard & Equipment Management:** KPIs (Total Listings, Active Bookings, Total Earnings), incoming booking request approvals, availability toggles, and Add/Edit Equipment forms with image upload.

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. *(Optional)* Connect your own Firebase project:
   - Copy `.env.example` to `.env` and fill in your Firebase Web App config keys.
   - Deploy `firestore.rules` and `storage.rules` to your Firebase project.
   - If `.env` is omitted, KhetiShare runs in interactive Local Demo Persistence mode using `localStorage` with realistic Indian sample equipment and bookings.
3. Run development server:
   ```bash
   npm run dev
   ```
4. Run unit tests & production build:
   ```bash
   npm test
   npm run build
   ```
