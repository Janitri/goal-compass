[README.md](https://github.com/user-attachments/files/37058007/README.md)
# Goal Compass

**Buy what you want, without the regret.**

Goal Compass is a personal web app for planning purchase and experience goals, from a pair of earphones to a trip or a car. It tells you what is safe to buy right now and how much you need to earn each month to reach the rest on time.

**Live app:** https://saver-app-f282f.web.app

---

## The three rules

1. **Safety cushion.** A purchase is only "safe to buy" if a minimum balance (₹10,000 by default, or a goal's own cushion) still stays in your bank after paying for it and for this month's bills.
2. **Cool-off.** Fun and luxury buys wait a few days first. When the wait is over, the app asks, "Still want it?"
3. **Earning target.** From your goals, deadlines, bills and planned earnings, the app works out what you need to earn each month, and shows which goals slip if you fall short.

## Features

- **Goals:** things, trips and experiences, each with needs, fun or luxury priority, price ranges, deadlines and recurring goals.
- **Free to spend:** your bank balance minus bills due, goals due this month and your cushion.
- **Safe to buy now:** the best combination of goals you can afford this month, putting goals due this month first.
- **Month planner:** earnings and bills with dates, late salaries held for next month, EMIs, and future-month plans.
- **Achieved wall:** what you bought, what you let go, and how often you waited it out.
- **Google sign-in** with private, per-user data. Each person can only read their own goals.
- **Optional Gmail bank-alert sync:** read-only, limited to your bank's sender, and every balance change is reviewed by you before it applies.

## Built with

- A single-file HTML, CSS and JavaScript app (no framework)
- Firebase Hosting, Firebase Authentication (Google) and Cloud Firestore
- Gmail API (read-only) for bank alerts

## Project structure

```
public/
  index.html             the whole app: UI, styles and money logic
  fb.js                  bundled Firebase SDK
  firebase-config.js     Firebase web config (public by design)
  manifest.webmanifest   install-to-home-screen settings
  icon-*.png             app icons
firebase.json            hosting settings
firestore.rules          security rules: each user can only access their own data
```

## Run your own copy

1. Create a Firebase project and enable **Authentication → Google** and **Cloud Firestore**.
2. Replace the values in `public/firebase-config.js` with your project's web config.
3. Install the Firebase CLI and deploy:
   ```
   npx firebase-tools login
   npx firebase-tools deploy --only hosting,firestore:rules
   ```

---

Designed and built by Janitri, product designer.
