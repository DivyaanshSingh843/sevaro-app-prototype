# Google Stitch Design System & Agent Specifications (DESIGN.md)
## Project: Sevaro (HARME — Hyperlocal Appliance Repair & Maintenance Ecosystem)
### Author: Divyansh Singh (Founder & Lead Architect)

---

## 1. Design Philosophy & Brand Identity
* **Core Philosophy**: "Institutional Trust in 35 Minutes". The design balances consumer-grade frictionless simplicity (like Blinkit / Swiggy) with rigorous industrial credibility (like Apple / Bosch).
* **Color Palette**:
  * **Primary Brand**: `#1E3A8A` (Deep Royal Navy) — evokes institutional trust, engineering reliability, and stability.
  * **Accent Color**: `#0D9488` (Teal) — signifies freshness, electrical verification, and certified precision.
  * **Action / Urgency**: `#EA580C` (Electric Orange) — triggers immediate call-to-action, instant dispatch, and active alerts.
  * **Success & Verified**: `#16A34A` (Emerald Green) — used for Aadhaar verification, tested OK states, and warranty badges.
  * **Neutral Backgrounds**: `#F8FAFC` (App Canvas), `#FFFFFF` (Surface Cards), `#0F172A` (Partner Dark Mode & OTP display).
* **Typography**:
  * **Font Family**: `Plus Jakarta Sans`, sans-serif.
  * **Scale**:
    * Display / OTP: 28px - 32px (Extra Bold / 800)
    * Screen Titles (H1): 18px - 20px (Bold / 800)
    * Card Headings (H2): 14px - 15px (Semi-Bold / 700)
    * Body Text: 12px - 13px (Medium / 500)
    * Caption & Micro-copy: 10px - 11px (Regular / 400)

---

## 2. Global Component Library (Design Tokens)
* **Surface Radii**:
  * Outer Phone Container: `44px`
  * Modal Sheets: `24px 24px 0 0`
  * Interactive Cards: `14px` - `16px`
  * Action Buttons: `12px`
  * Micro-Badges: `12px`
* **Elevations & Shadows**:
  * Card Shadow: `0 2px 6px rgba(0, 0, 0, 0.03)`
  * Floating CTA Shadow: `0 8px 20px rgba(30, 58, 138, 0.25)`
  * Frosted Navigation Bar: `rgba(255, 255, 255, 0.96)`, `backdrop-filter: blur(12px)`
  * Bottom Clearance Spacer: `.screen-spacer { height: 85px; min-height: 85px; flex-shrink: 0; }`

---

## 3. Screen-by-Screen Stitch Canvas Prompts (Customer Experience)

### Screen 1: Welcome Splash & Value Proposition (`SCR-01`)
* **Prompt**: Modern, high-trust splash screen. Royal navy brand icon with lightning glyph. Clean headline 'Sevaro — Hyperlocal Appliance Repair & Maintenance'. Three value proposition cards with emoji icons: 35-Minute Fast Doorstep Arrival, Locked Transparent Rate Card, 6-Month Replacement Guarantee. Prominent full-width button 'Get Started with Mobile Number →'.

### Screen 2: Mobile Number & OTP Verification (`SCR-02`)
* **Prompt**: High-conversion authentication screen. Country code pill (+91) with phone number input. Auto-reading SMS 4-digit OTP simulation box displaying '4 0 9 2' with 'Auto-Reading SMS...' emerald badge. Resend timer countdown. Full-width primary button 'Verify & Continue →'.

### Screen 3: Resident Profile & Gated Society Setup (`SCR-03`)
* **Prompt**: Onboarding profile screen. Full Name ('Divyansh Singh'), email address, gated society picker dropdown ('Prateek Fedora, Sector 62, Noida'), and flat/tower input field ('Flat 402, Tower B'). Emerald CTA 'Save & Enter Home Dashboard →'.

### Screen 4: Customer Home Dashboard (12 Appliance Verticals) (`SCR-04`)
* **Prompt**: Comprehensive hyperlocal home screen. Top sticky bar with active geopin ('Sector 62, Noida (Flat 402)') and 35-Min SLA pill. Active order tracker banner ('Ramesh Kumar En Route • ETA 11 Mins'). Gated Society Pass card with 'Active Plan' badge. Smart Diagnostic Triage banner. 12-item appliance catalog grid (Water Purifier, Washing Machine, Fans & Coolers, Refrigerator, Microwave, Inverter, Mixer Grinder, Geyser, etc.). Protection shield and 3-step workflow guide.

### Screen 5: Water Purifier Diagnostics (RO / UV) (`SCR-05`)
* **Prompt**: Granular diagnostic triage for RO/UV purifiers. Brand selector (Kent, Aquaguard, Pureit, Livpure) with TDS meter toggle. Radio list of common faults: filter choke, continuous reject water leak, booster pump motor dead, SV solenoid valve fault. Itemized rate preview with visiting fee waiver disclaimer.

### Screen 6: Washing Machine Diagnostics (`SCR-06`)
* **Prompt**: Dedicated diagnostic selector for washing machines. Machine type toggles: Front Load, Top Load, Semi-Automatic. Fault list: Drum shaking & loud noise (bearing overhaul), drain pump blocked, water inlet valve failure, motor capacitor weak. Transparent OEM spare parts preview.

### Screen 7: Ceiling Fan & Cooler Diagnostics (`SCR-07`)
* **Prompt**: Cooling appliances fault triage screen. Fault radio options: fan speed slow (capacitor change), hum noise / stiff blade (bush & bearing lubrication), water pump dead (submersible pump), full rewinding. Transparent Tibcon capacitor ₹75 + ₹60 labor breakdown.

### Screen 8: Fault Photo Upload & Locked Estimate (`SCR-08`)
* **Prompt**: Customer evidence and quotation lock screen. Dashed drag-and-drop photo attachment box displaying verified camera photo. Itemized pricing card locking Visiting Fee ₹99, OEM Spare Part ₹75, Fitting Labor ₹60, Total ₹135 with green reassurance badge.

### Screen 9: Address Geopin & Service Schedule (`SCR-09`)
* **Prompt**: Geolocation confirmation and booking scheduler. Saved address card with Google Maps pin preview ('Flat 402, Tower B, Prateek Fedora'). Booking time options: 'Instant Emergency Fix (Arrives in 35 Mins)' vs 'Schedule Specific Slot'. Button '⚡ Confirm & Dispatch Technician'.

### Screen 10: Nearby Technician Radar Broadcast (`SCR-10`)
* **Prompt**: Live PostGIS geospatial broadcast screen. Concentric radar sweep animation scanning 3 km radius around Sector 62. Status box displaying algorithm parameters: ST_DWithin 3000m, 4 mechanics within reach. Simulated action button 'Simulate Partner Accepts Job (12s) →'.

### Screen 11: Live En-Route GPS Telemetry (`SCR-11`)
* **Prompt**: Live turn-by-turn tracking map. Top half displays live courier map with rider bike icon heading toward customer pin with 'ETA 11 Mins' badge. Bottom card displays verified technician card: Ramesh Kumar (4.9★, Gupta Electronics), virtual phone bridge, and Emergency SOS button.

### Screen 12: Doorstep Biometric Check & Start OTP (`SCR-12`)
* **Prompt**: Doorstep arrival security handshake. Emerald badge 'Face Verified at Doorstep (Anti-Proxy Check Passed)'. Prominent dark navy box with 4-digit Start OTP '8492'. Clear instructions not to share OTP until technician is physically inside.

### Screen 13: In-Service Quotation & Parts Approval (`SCR-13`)
* **Prompt**: Digital work order quotation sheet. Amber alert explaining technician identified worn-out capacitor. Scanned OEM barcode proof (#TB-2026-9481) with 6-month warranty badge. Total payable ₹135 with two clear options: 'Reject Repair' vs '✓ Approve ₹135'.

### Screen 14: Diagnostic Fee Summary (Repair Declined) (`SCR-14`)
* **Prompt**: Transparent checkout screen when customer declines repair. Summary of ₹99 visiting fee with explanation that ₹70 is credited into Customer Protection Fund for 30 days. Single-click UPI QR settlement button.

### Screen 15: Discontinued Component Sourcing (24h SLA) (`SCR-15`)
* **Prompt**: Rare/discontinued parts handling screen. Notification that rare motor bearing is out of stock in mobile kit. Sourcing from wholesale partner hub (Jain Electricals Wholesalers) within 24-hour SLA guarantee with live countdown timer.

### Screen 16: Digital Workshop Gatepass (In-Shop Lathe) (`SCR-16`)
* **Prompt**: Workshop asset custody gatepass screen. Digital chain-of-custody authorization for technician to take heavy appliance motor to lathe workshop. Digital Gatepass ID #GP-2026-9182 with handover OTP '7319' and tamper-evident barcode seal.

### Screen 17: Accidental In-Home Damage Protection (`SCR-17`)
* **Prompt**: Zero-friction platform insurance claim screen. Immediate resolution card for accidental damage. Instant ₹450 reimbursement credited to customer UPI from Sevaro Platform Protection Fund with zero deductibles.

### Screen 18: Service Completion & End OTP Verification (`SCR-18`)
* **Prompt**: Service completion and quality sign-off screen. Green badge 'Tested & Verified OK'. 4-digit End OTP '5109'. Final invoice card of ₹135 with UPI QR and cash payment options.

### Screen 19: Digital Warranty Certificate & Free Rework (`SCR-19`)
* **Prompt**: Digital warranty vault screen. Holographic emerald warranty card for installed Tibcon 2.5 µF Capacitor. Serial #TB-2026-9481 valid for 6 months. Single-click button '⚡ Request Complimentary Warranty Service' triggering zero-cost supervisor dispatch.

### Screen 20: Gated Society Care Pass Subscription (`SCR-20`)
* **Prompt**: RWA / Gated community membership portal. Purple gradient pass for Prateek Fedora Society. Active status displaying flat ₹149/month rate, unlimited complimentary diagnostic visits for 12 appliances, 10% parts discount, and 20-min priority dispatch.

### Screen 21: Customer Privacy & Emergency SOS Center (`SCR-21`)
* **Prompt**: Safety and security center. Exotel virtual telephony bridge details ensuring customer number is never revealed to technicians. High-visibility red Emergency SOS card triggering instant alerts to platform dispatch desk and Sector 62 police station.

### Screen 22: Booking Activity & Past Invoices (`SCR-22`)
* **Prompt**: Order history and document center. Filter tabs between Active (1) and Completed (3). Live card for ongoing Ceiling Fan order with tracking and SOS shortcuts. Historical list for Washing Machine (₹1,250), RO Purifier (₹850), and AC Jet Service (₹499) with PDF invoice downloads and 1-click warranty rebook actions.

### Screen 23: Customer Profile & Settings (`SCR-23`)
* **Prompt**: Customer account management screen. Profile header card for Divyansh Singh with Gold Member status. Shortcuts to Society Pass, Warranty Vault, Safety Center, Saved Addresses (2), UPI Payment Methods, Business GST Invoicing, and 24/7 WhatsApp Concierge Helpdesk.

---

## 4. Master Wireframe Interaction & Click-Flow Matrix (Customer Flow)

| Screen ID | Screen Name | Click Trigger / Button | Destination Screen | Behavioral Logic & Data Passed |
|:---|:---|:---|:---|:---|
| **SCR-01** | **Welcome Splash** | Tap *Get Started with Mobile Number* | `SCR-02` (Mobile Auth) | Initiates customer onboarding session. |
| **SCR-02** | **Mobile Auth & OTP** | Tap *Verify & Continue* | `SCR-03` (Profile Setup) | Validates 4-digit OTP '4092' and creates user session. |
| **SCR-03** | **Profile Setup** | Tap *Save & Enter Home Dashboard* | `SCR-04` (Customer Home) | Binds user Divyansh Singh to Flat 402, Prateek Fedora. |
| **SCR-04** | **Customer Home** | Tap *Ceiling Fan* or *Air Cooler* | `SCR-07` (Cooler/Fan Detail) | Preloads appliance metadata, loads capacitor/bearing/pump fault list. |
| **SCR-04** | **Customer Home** | Tap *RO Water Purifier* | `SCR-05` (RO Detail) | Preloads Kent/Aquaguard fault selector (filter choke, SV leak, pump). |
| **SCR-04** | **Customer Home** | Tap *Washing Machine* | `SCR-06` (WM Detail) | Preloads Semi/Fully Auto selector (spin motor, drum vibration, drain). |
| **SCR-04** | **Customer Home** | Tap *Mixer / Geyser / Fridge / Microwave / Inverter / Bundles* | `SCR-07` (Diagnostic Triage) | Dynamically customizes symptom card and rate card. |
| **SCR-04** | **Customer Home** | Tap *Ramesh Kumar En Route* (Tracker Banner) | `SCR-11` (Live Telemetry) | Directly opens active order GPS radar map and live ETA tracker. |
| **SCR-04** | **Customer Home** | Tap *Society Care Pass* (View) | `SCR-20` (Society Pass) | Opens gated society subscription card (Flat 402, Prateek Fedora). |
| **SCR-04** | **Customer Home** | Tap *Instant Emergency Fix (35m)* | `SCR-07` (Diagnostic) | Fast-tracks ticket to instant emergency dispatch queue. |
| **SCR-04** | **Customer Home** | Tap *Schedule* | `SCR-09` (Address & Slot) | Opens calendar time picker for post-office evening slot. |
| **SCR-05** | **RO Purifier Diagnostic** | Select Fault Radio Button | `Current Screen` | Live recalculates estimated price (₹250 - ₹1,400). |
| **SCR-05** | **RO Purifier Diagnostic** | Tap *Proceed to Photo & Quotation* | `SCR-08` (Photo & Quote) | Locks fault and advances to photo attachment & quote review. |
| **SCR-06** | **Washing Machine Diagnostic** | Select Fault Radio Button | `Current Screen` | Toggles spin dryer vs drain pump vs suspension rods. |
| **SCR-06** | **Washing Machine Diagnostic** | Tap *Proceed to Photo & Quotation* | `SCR-08` (Photo & Quote) | Locks fault and advances to photo attachment & quote review. |
| **SCR-07** | **Cooler & Fan Diagnostic** | Select Fault (Capacitor / Pump / Bearing) | `Current Screen` | Updates itemized breakdown (Tibcon 2.5 µF ₹75 + ₹60 labor). |
| **SCR-07** | **Cooler & Fan Diagnostic** | Tap *Proceed to Photo & Quotation* | `SCR-08` (Photo & Quote) | Binds SKU and advances to photo proof. |
| **SCR-08** | **Media Evidence & Locked Quote** | Tap *Continue to Address & Time Slot* | `SCR-09` (Address & Slot) | Uploads photo hash to S3 and moves to fulfillment scheduling. |
| **SCR-09** | **Address & Time Slot** | Tap *⚡ Confirm & Dispatch Technician* | `SCR-10` (3km Dispatch Radar) | Broadcasts ticket via PostGIS `ST_DWithin` to 3km radius. |
| **SCR-10** | **3km Dispatch Radar** | Tap *Simulate Partner Accepts Job* | `SCR-11` (Live Telemetry) | Ramesh Kumar (Gupta Electronics) accepts in 12s; starts GPS stream. |
| **SCR-11** | **Live Telemetry & Tracking** | Tap *Masked Call* | `SCR-21` (Safety & SOS) | Connects via Exotel virtual bridge (011-4091XXXX). |
| **SCR-11** | **Live Telemetry & Tracking** | Tap *🚨 SOS* | `SCR-21` (Safety & SOS) | Activates 24/7 security panic escalation. |
| **SCR-11** | **Live Telemetry & Tracking** | Tap *Technician Arrived (View Start OTP)* | `SCR-12` (Start OTP Handshake) | Arrived at door; triggers biometric face liveness match. |
| **SCR-12** | **Doorstep Start OTP Handshake** | Customer reveals OTP `8492` to tech | `SCR-13` (Parts Approval) | Tech enters OTP; service starts. Photos logged. |
| **SCR-12** | **Doorstep Start OTP Handshake** | Branch: *Reject Repair (₹99 Fee Exit)* | `SCR-14` (Diagnostic Fee Summary) | Diagnostic completed; customer opts out of rewinding. |
| **SCR-12** | **Doorstep Start OTP Handshake** | Branch: *Heavy Motor Lathe Gatepass* | `SCR-16` (Digital Workshop Gatepass) | Motor taken to workshop; handover OTP `7319` activated. |
| **SCR-13** | **In-Job Parts Approval Modal** | Tap *✓ Approve ₹135* | `SCR-18` (End OTP & Settlement) | Approved OEM part replacement. Tech installs & tests OK. |
| **SCR-13** | **In-Job Parts Approval Modal** | Tap *Reject* | `SCR-14` (Diagnostic Fee Summary) | Declines parts; settles ₹99 inspection visiting fee. |
| **SCR-13** | **In-Job Parts Approval Modal** | Tap *Simulate Rare Part Delay* | `SCR-15` (Component Sourcing Window) | Triggers 24-hour wholesale distributor SLA countdown. |
| **SCR-14** | **Diagnostic Fee Exit** | Tap *Pay ₹99 & Close Job* | `SCR-04` (Customer Home) | ₹99 UPI QR payment recorded; Platform Guarantee Fund ₹70 active. |
| **SCR-15** | **Rare Part Sourcing** | Tap *Wait for Part Delivery* | `Current Screen` | Locks 24h procurement slot with Jain Electricals Wholesalers. |
| **SCR-16** | **Asset Custody Gatepass** | Tap *Confirm Handover* | `Current Screen` | Custody register logged with 24-hour mandatory return timer. |
| **SCR-17** | **Damage Protection Claim** | Tap *Accept Claim Settlement* | `SCR-04` (Customer Home) | ₹450 credited to customer UPI from Platform Protection Fund. |
| **SCR-18** | **Job Complete & End OTP** | Customer reveals OTP `5109` | `SCR-19` (Warranty Vault) | Tested OK verified. ₹135 digital invoice settled. |
| **SCR-19** | **Digital Warranty Vault** | Tap *Claim Free Rework* | `Current Screen` | Dispatches supervisor at ₹0; deducts ₹200 liability from tech. |
| **SCR-20** | **Gated Society Care Pass** | Tap *Back to Home* | `SCR-04` (Customer Home) | Displays active ₹149/mo pass with unlimited ₹0 visits. |
| **SCR-21** | **Masked Call & SOS Center** | Tap *Back to Live Tracking* | `SCR-11` (Live Telemetry) | Returns to live GPS navigation map. |
| **SCR-22** | **Booking Activity & Invoices** | Tap *Live Track* or *Invoice PDF* | `SCR-11` / Alert | Opens real-time order tracking or generates GST invoice PDF. |
| **SCR-23** | **Customer Account & Settings** | Tap *Society Pass* / *Warranty* / *SOS* | `SCR-20` / `SCR-19` / `SCR-21` | Navigates to dedicated account and security modules. |
