# 📢 How to Advertise on fdv.lol

Want to feature your token on fdv.lol?  
We keep things simple, transparent, and community-friendly. Follow the steps below to get your project listed in our rotating ad slot.

---

## 🛠️ Step 1 — Clone the Repo

First, fork or clone the fdv.lol repository:

```bash
git clone https://github.com/builders-toronto/fdv.lol.git
cd fdv.lol
```

---

## 📝 Step 2 — Add Your Token to ads.json

Open [ads.json](https://github.com/builders-toronto/fdv.lol/blob/main/ads.json?utm_source=chatgpt.com)  
and add your token entry in this format(ADD IT TO THE LIST):

```json
[
  {
    "mint": "BrEiwuaLCuG7nG9bMuDg9ihp6sisvD6DCqNjrudHxmzg",
    "symbol": "RENO",
    "name": "RENOVATION",
    "tagline": "Community pick of the day.",
    "logo": "https://raw.githubusercontent.com/builders-toronto/renovation.reviews/refs/heads/main/assets/reno_logo_200.png",
    "website": "https://renovation.reviews",
    "socials": [
      {"platform":"x","url":"https://x.com/lfbuilders"},
      {"platform":"telegram","url":"https://t.me/renovationcommunity"}
    ],
    "cta": "Learn",
    "weight": 2
  }
]
```

---

## ✅ Rules for Ads

- **CTA button must be formal.**  
  Allowed: `Learn`, `Visit`, `More`.  
  ❌ Not allowed: hype or egregious language (e.g., “Pump It!”, “Moon Now!”, “Buy Buy Buy”).  

- **Tagline limit:** 6 words max. Keep it short and punchy.  
- **Logo:** Must be a valid HTTPS link to a 200×200px (or larger) PNG/SVG.  
- **Weight:** Controls how often your ad rotates. Higher = more impressions.  

---

## 📍 Step 3 — Add Your Mint to the Static List

Next, open [mints.json](https://github.com/builders-toronto/fdv.lol/blob/main/tools/static/mints.json?utm_source=chatgpt.com)  
and add your token’s mint address:

```json
[
  "BrEiwuaLCuG7nG9bMuDg9ihp6sisvD6DCqNjrudHxmzg",
  "HBoNJ5v8g71s2boRivrHnfSB5MVPLDHHyVjruPfhGkvL"
]
```

---

## 📤 Step 4 — Submit a Pull Request

Commit your changes:

```bash
git checkout -b add-your-token
git commit -am "Add [YOUR TOKEN NAME] to ads.json and mints.json"
git push origin add-your-token
```

Open a Pull Request against `main` on GitHub.  
Our team will review and approve if it meets the guidelines.

---

## 💡 Tips for Acceptance

- Keep your tagline professional, clear, and ≤ 6 words.  
- Ensure all links (logo, socials, website) are valid and HTTPS.  
- Be honest about what your project does — misleading ads will be rejected.  
- Contribute back! The more you support the fdv.lol ecosystem, the more visibility we’ll happily provide.  

---

## 💬 Need Help?

If you run into issues, join the conversation in the [Giscus discussion board](https://github.com/builders-toronto/fdv.lol/discussions).  
The community and devs are happy to assist.