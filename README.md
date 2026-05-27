# OrbitPharma — Static Website Starter Guide

A complete, production-ready homepage for your medical equipment brand. Built with plain HTML/CSS — no framework, no build step, no complications.

---

## What's Included

- ✅ Fully responsive homepage (mobile + desktop)
- ✅ Hero section with floating cards
- ✅ 4 product category cards (Surgical, Wheelchairs, Hospital Beds, CPAP)
- ✅ "Why Us" trust section
- ✅ Bulk enquiry CTA banner
- ✅ Complete footer with contact details
- ✅ Floating WhatsApp button
- ✅ Smooth scroll animations
- ✅ SEO meta tags
- ✅ Custom SVG logo + favicon (no external image needed)

---

## Step 1: Customize the Basics (15 minutes)

Open `index.html` in any text editor (VS Code recommended, free) and find/replace:

### Phone Number
**Find:** `+91 99999 99999` and `919999999999`
**Replace with:** Your actual phone number (keep the `91` country code prefix for the WhatsApp link)

### Email
**Find:** `hello@orbitpharma.in`
**Replace with:** Your business email

### Stats (optional)
**Find in hero section:** `500+`, `4.8★`, `24/7`
**Replace with:** Your real numbers when you have them

### Update the year if needed
**Find:** `© 2026 OrbitPharma`

---

## Step 2: Customize Colors (Optional)

At the top of the `<style>` section, you'll see CSS variables. To change the brand color, edit just these:

```css
--primary: #0B4D8C;        /* Main brand blue */
--accent: #00A896;         /* Healing teal accent */
```

**Other medical-friendly palette options:**
- Trust blue: `#1565C0` + `#26A69A`
- Calm teal: `#00695C` + `#FFA726`
- Premium navy: `#1A237E` + `#00BFA5`

---

## Step 3: Add More Pages

Create these additional files in the same folder using `index.html` as a template:

1. **about.html** — Your story, founder, mission, certifications
2. **contact.html** — Contact form + address + map embed
3. **surgical.html** — Product listings for surgical equipment
4. **wheelchairs.html** — Product listings for wheelchairs
5. **hospital-beds.html** — Product listings for hospital beds
6. **cpap.html** — Product listings for CPAP machines

**Tip:** Copy the `<header>` and `<footer>` from index.html into each new page to keep navigation consistent.

---

## Step 4: Add Real Products

For each product on category pages, use this card structure:

```html
<div class="product-card">
  <img src="images/product-name.jpg" alt="Product Name" />
  <h3>Product Name</h3>
  <p>Brief 1-line description</p>
  <div class="price">₹15,999</div>
  <a href="https://wa.me/919999999999?text=I%20want%20to%20buy%20Product%20Name" class="btn">Enquire on WhatsApp</a>
</div>
```

**Photography tips:**
- All product photos on pure white background
- Same dimensions across all products (e.g., 800x800px)
- Save as compressed JPG (use tinypng.com)

---

## Step 5: Add a Working Contact Form

Use **Web3Forms** (free, no signup needed for basic use):

1. Go to https://web3forms.com
2. Get your free access key
3. Add this form to contact.html:

```html
<form action="https://api.web3forms.com/submit" method="POST">
  <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
  <input type="text" name="name" placeholder="Your Name" required>
  <input type="email" name="email" placeholder="Your Email" required>
  <input type="tel" name="phone" placeholder="Phone Number" required>
  <textarea name="message" placeholder="What do you need?" required></textarea>
  <button type="submit" class="btn">Send Enquiry</button>
</form>
```

Submissions arrive in your email inbox automatically.

---

## Step 6: Deploy Online (Free)

### Option A: Netlify (Easiest — Drag & Drop)
1. Go to https://app.netlify.com/drop
2. Drag your entire `orbitpharma` folder onto the page
3. Done — you get a free URL like `orbitpharma.netlify.app`
4. To use your own domain: Site Settings → Domain Management → Add custom domain

### Option B: Cloudflare Pages (Best Performance)
1. Sign up at https://pages.cloudflare.com
2. Connect via GitHub or direct upload
3. Free SSL + global CDN + custom domain

### Option C: GitHub Pages (If you use Git)
1. Push folder to a GitHub repo
2. Repo Settings → Pages → Deploy from main branch
3. Free at `username.github.io/orbitpharma`

---

## Step 7: Connect Your Domain

Once you buy `orbitpharma.in` from GoDaddy/Namecheap (~₹800/year):

1. Go to your domain registrar's DNS settings
2. Add the records your host (Netlify/Cloudflare) shows you
3. Wait 5–30 minutes for DNS to propagate
4. SSL/HTTPS is enabled automatically

---

## Step 8: SEO Essentials

Before launching, add these to every page's `<head>`:

```html
<meta property="og:title" content="OrbitPharma — Medical Equipment You Can Trust">
<meta property="og:description" content="Wheelchairs, hospital beds, CPAP machines, and surgical equipment across India.">
<meta property="og:image" content="https://orbitpharma.in/og-image.jpg">
<meta property="og:url" content="https://orbitpharma.in">
<meta name="twitter:card" content="summary_large_image">
```

**Create a 1200x630px "og-image.jpg"** — this shows when your link is shared on WhatsApp/Facebook.

**Then:**
1. Submit to Google Search Console: https://search.google.com/search-console
2. Set up Google Business Profile: https://business.google.com
3. Add Google Analytics tag (optional but useful)

---

## Step 9: Launch Checklist

- [ ] All phone numbers/emails updated
- [ ] WhatsApp link tested (opens chat correctly)
- [ ] Tested on mobile (iPhone/Android)
- [ ] All buttons/links work
- [ ] Privacy Policy + Terms pages created (use https://www.termsfeed.com — free generators)
- [ ] Contact form tested with real submission
- [ ] Google Search Console verified
- [ ] Google Business Profile created
- [ ] Domain SSL active (https://)

---

## When to Upgrade to Shopify

Move to Shopify when:
- You're getting 10+ enquiries/day (manual handling becomes hard)
- You want online payments (Razorpay/UPI checkout)
- You need inventory tracking
- You want customer accounts + order history
- Monthly revenue > ₹2 lakh

Until then, the static site + WhatsApp combo is faster, cheaper, and converts well for medical equipment buyers in India who prefer talking before buying.

---

## Need Help?

Common next steps you might want help with:
- "Build the contact page for me"
- "Build the wheelchairs product listing page"
- "Make the logo as a downloadable SVG"
- "Write the About Us copy"
- "Create privacy policy + terms"

Just ask.
