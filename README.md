# Little Star Hotel

A pretend-play hotel front desk for a 5-year-old. The child is Charlie, owner and receptionist. The guests are Daddy, Mommy and Ollie.

Runs in a browser on an iPad. No accounts, no ads, no internet needed after the first load.

## What Charlie can do

- **Who is here?** Tap Daddy, Mommy or Ollie to ring the bell.
- **Check in**: pick a floor, then a room. Floor 30: 2 Penthouses. Floor 20: 4 Suites. Floor 10: 2 Singles and 4 Family rooms. Floor 5: 6 Singles. Taken rooms show a teddy bear. Rooms cost Single $10, Family $20, Suite $40, Penthouse $80, and the cost is added to the bill at check-in.
- **Food**: Breakfast, Lunch and Dinner tabs with 6 foods each. Tap to add, undo, send to the kitchen.
- **Phone**: call the guest, Kitchen, Housekeeping or Taxi; send picture messages; set a wake-up call (6, 7 or 8 o'clock).
- **Money**: pick Cash, Card or Phone, get a printed receipt that lists the room and each food, or use the calculator.
- **Check out** once the bill is paid. Glowing buttons show the next step; the stars at the top count progress.

Every button lifts, presses down and makes a sound. The speaker button turns sound off.

## Put it on the iPad

1. Enable GitHub Pages: repo **Settings → Pages → Deploy from a branch → `main` / `(root)`**.
2. Open `https://helloitsj.github.io/little-star-hotel/` in Safari on the iPad.
3. Tap Share → **Add to Home Screen**. It opens full screen like an app.

## Files

- `index.html` - the whole app (vanilla JS, sounds made with Web Audio, no files to download)
- `sw.js` - lets it work offline; updates show up on the next open
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` - home screen icon
