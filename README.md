# Spandan Spices — Deploy Guide (GitHub + Firebase Hosting)

Static site. `index.html` is the entry point; images live in `images/`.

## Change the WhatsApp number (important)
Open `index.html` and find the block near the bottom:

```js
/* WHATSAPP CONFIG — the ONLY place you need to edit */
const WA_NUMBER  = '917798121551';   // country code + number, no +, no spaces
const WA_MESSAGE = 'Namaste Spandan! I would like to know more about your spices.';
```

Edit `WA_NUMBER` once — every WhatsApp button (nav, hero bands, footer,
floating button, "send basket on WhatsApp") reads from it automatically.

## 1) Push to GitHub
```bash
git init && git add . && git commit -m "Launch Spandan website"
gh repo create spandan-spices --public --source=. --push   # GitHub CLI
```
Or create an empty repo at github.com/new, then:
```bash
git remote add origin https://github.com/<you>/spandan-spices.git
git branch -M main && git push -u origin main
```

## 2) Deploy on Firebase Hosting (free)
```bash
npm install -g firebase-tools
firebase login
cd spandan
firebase init hosting
# public directory → .     single-page app → No     overwrite index.html → No
firebase deploy
```
Live at `https://<project-id>.web.app` and `https://<project-id>.firebaseapp.com`.
Custom domain: Firebase Console → Hosting → Add custom domain.

## Notes
- All paths are relative, so it also works on GitHub Pages / Netlify as-is.
- Cart persists in the visitor's browser (localStorage). Checkout is a front-end demo flow — wire `checkoutBtn` to Razorpay/Shopify/etc. for real payments.
- Phone/FSSAI/address in the footer are the brand details to double-check before going live.
