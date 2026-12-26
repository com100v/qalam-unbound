# 📚 QalamUnbound 2027 — AI Book Studio & Indie Showcase

An all-in-one, zero-backend web application combining an **Indie Book Showcase** (with genre shelves and Amazon links) and an **AI Book Generation & KDP Formatting Studio** powered by Google Gemini API and Gumroad Licensing.

---

## ✨ Key Features
- **Indie Book Showcase & Registration:** Genre-filtered bookshelves, Kindle Unlimited filter, and self-service author book listing with referral link generation.
- **AI Book Generator (Gemini API):** Bilingual generation (English LTR & Arabic RTL) with custom chapter counts, word targets, copyright pages, interactive Table of Contents, and live Kindle/Paperback device preview.
- **Multi-Format Export:** Instant browser-based export to clean **HTML**, **EPUB** (Amazon KDP & Apple Books ready), and **Print-Ready PDF**.
- **KDP Cover Designer & Trim Calculator:** 1600×2560 px PNG cover generator plus exact spine width, full cover dimensions, and gutter margin calculations.
- **Gumroad PRO Licensing:** Built-in license key verification supporting 4 lifetime tiers ($29, $49, $79, $99).

---

## ⚙️ Pre-Deployment Checklist (Before Going Live)
Open `index.html` and replace these placeholders with your actual details:
1. **`YOUR_GUMROAD_PRODUCT_ID`** → Replace with your Gumroad Product ID (found in your Gumroad product settings).
2. **`https://YOUR_https://gumroad.com...`** → Replace the 4 tier links (`$29`, `$49`, `$79`, `$99`) inside `#page-pricing` with your actual Gumroad product/tier URLs.
3. **Gumroad Receipt Email:** Paste your deployed site URL into your Gumroad receipt message so buyers can activate their license keys immediately.

---

## 🚀 Option 1: Fast Deployment via Cloudflare Pages (Recommended)
1. Create a folder on your computer named `qalam-unbound` and place your final `index.html` file inside it.
2. Log in to your **Cloudflare Dashboard** and navigate to **Workers & Pages**.
3. Click **Create application** → select the **Pages** tab → click **Upload assets**.
4. Name your project (e.g., `qalam-unbound`), drag and drop your `qalam-unbound` folder, and click **Deploy site**.
5. Your site will be live within seconds on a free `*.pages.dev` domain with automatic SSL.

---

## 🐙 Option 2: Free Deployment via GitHub Pages
1. Create a new public repository on **GitHub** (e.g., `qalam-unbound`).
2. Upload your `index.html` file (and this `README.md`) to the root of the repository.
3. Go to the repository **Settings** → **Pages** (in the left sidebar).
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, select the `main` branch and `/ (root)` folder, then click **Save**.
5. Wait 1–2 minutes and refresh the page to get your live `https://<username>.github.io/qalam-unbound/` URL.
