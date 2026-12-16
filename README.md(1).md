# 🍛 NAWALA by KAZLISH – Every Bite Brings Hope

**Innovation & Entrepreneurship – Assignment 1: Innovation Pitch Landing Page**

NAWALA is a startup pitch website and working front-end prototype for a food donation platform. Restaurants and banquet halls post their surplus food, NGOs and old age homes request pickup, and volunteers deliver it, so good food reaches people in need instead of being thrown away.

- 🌐 **Live link:** file:///C:/Users/hp/Downloads/NAWALA_by_KAZLISH.html
- 🎥 **Demo video (2 min):** https://drive.google.com/file/d/1PbNsk6KhOBA3nddPfWiVOeQGY1sa-b5G/view?usp=drivesdk
- 💻 **Repository:**https://github.com/Kinzasaif01/NAWALA-By-KAZLISH

---

## 1. The Problem

Large amounts of cooked food are wasted at weddings and restaurants in Pakistan every day, while nearby NGOs and old age homes struggle to feed the people they care for. There is no simple, trusted, fast link between the two.

## 2. The Solution

NAWALA connects three groups on one platform:

| Role | What they do |
|------|--------------|
| 🍽️ Banquet Hall / Restaurant | Posts surplus food with quantity, best-before time and pickup address |
| 🏠 NGO / Old Age Home | Browses available food and requests pickup |
| 🙋 Volunteer | Accepts a pickup and delivers the food |

**Startup:** NAWALA, built by **KAZLISH GROUP**, a technology company creating digital products for social good.

---

## 3. Features

### Investor pitch landing page (all assignment requirements)
- **Hero section** with the startup name, a one-line promise and a call-to-action button
- **How? Why? What?**: three questions that led to the idea
- **3-I model panels**: Idea, Implementation and Impact, with one measurable impact (10,000 meals rescued in year one)
- **Innovation type tabs**: Incremental, Radical, Disruptive and Architectural. The idea is placed under **Disruptive**, with the reason given
- **Founder profile**: KAZLISH GROUP acting as an **entrepreneur**, with the reason
- **Business-model diagram** showing how the startup earns money
- **Validated waitlist form**: name, email, Pakistani phone number and role, with error messages and a duplicate-email check

### Platform prototype
- **Login and sign-up** with role selection (Volunteer, NGO / Old Age Home, Banquet Hall / Restaurant) and form validation
- **Donor dashboard**: post surplus food (validated) and track its status
- **NGO dashboard**: view available food, request pickup, mark food as received
- **Volunteer dashboard**: accept pickups and mark them delivered
- **Status flow**: `available → requested → assigned → delivered`, shown on every dashboard
- **Map directions**: each food post has **Directions** and **View map** buttons that open Google Maps for the pickup address
- **Demo account** button for each role, for quick testing

### General
- Responsive layout that works on phone and laptop
- Clean light theme
- No backend, no external libraries

---

## 4. Business Model

NAWALA is free for NGOs and volunteers. Revenue comes from the businesses that benefit:

1. **Donor subscription:** a monthly fee for a dashboard, donation receipts and CSR impact reports
2. **Sponsorships:** brands sponsor meals and receive impact reports
3. **Priority delivery:** an optional paid fast-pickup service for large events

*Prices shown on the site are assumptions for pitch purposes.*

---

## 5. Tech Stack

- **HTML5**: structure
- **CSS3**: styling, responsive layout (Grid and Flexbox)
- **JavaScript (vanilla)**: tabs, form validation, login and dashboards
- **localStorage**: saves accounts, food posts and waitlist entries in the browser (no backend)
- **Google Maps links**: pickup directions

---

## 6. Setup Instructions

### Run locally
1. Download or clone this repository:
   ```bash
   git clone https://github.com/Kinzasaif01/NAWALA-By-KAZLISH
   ```
2. Open the folder and double-click **`index.html`** (or open it in any modern browser).

No installation, server or build step is needed.

### Deploy with GitHub Pages
1. Push `index.html` to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then click **Save**.
4. After 1–2 minutes your live link appears at the top of the Pages screen.

---

## 7. How to Use the Demo

1. Open the site and scroll through the pitch sections.
2. Try the **waitlist form** with valid and invalid inputs.
3. Click **Login**, choose a role and tap **"Try a demo account for this role"**.
4. As a **Restaurant**, post a donation.
5. Log out, then log in as an **NGO** and request that pickup.
6. Log out, then log in as a **Volunteer**, accept the delivery and tap **Directions**.
7. Mark it delivered and watch the status change.

---

## 8. Project Structure

```
├── index.html   # complete website (HTML, CSS and JavaScript)
└── README.md    # project documentation
```

---

## 9. Limitations

- Front-end only. Data is stored per browser in `localStorage`, not on a server, so users on different devices do not see each other's posts.
- Passwords are stored in plain text in `localStorage` because this is a prototype. **Never use this approach in production.**
- Statistics and prices are illustrative.

## 10. Future Improvements

- Real backend and database with secure authentication
- Live map with the volunteer's route and tracking
- SMS and WhatsApp notifications
- NGO verification and food-safety checks
- Urdu language support

---

## 11. Author

**Kinza Saif**
BS CyberSecurity 
Course: Innovation & Entrepreneurship
Instructor: SYED ALI MASOOD
Startup: NAWALA by KAZLISH GROUP
Group Members:
1) Kashaf Batool F2024408126
2) Liaba Abrar F2024408129
3) Shayan raza f2024376367
4) Syed zain ul Abideen f2024376310
