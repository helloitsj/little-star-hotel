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

## v5 additions

- **Guests:** Daddy, Mommy, Ollie, plus Charlie's classmates **Alexandra** and **Natasha**.
- **Guests with requests (Alexandra, Natasha):** a picture bubble shows what they want (nights, food, wake-up time, taxi/towels). Charlie must match it. Each classmate makes 3 requests in a row.
- **Multiple nights:** new Nights step (1 to 5) after choosing a door. Receipt shows `N nights x $price`.
- **Room board:** 4th button shows every room. Yellow = Charlie's guest (with face), bear = other guests, outlined icon = free.
- **Counting:** paying cash gives a tender ($20/$50/$100/$200) and Charlie taps $1/$5/$10/$20/$50 to give the right change. "Skip" finishes with exact change.

## v7

- **6th friend:** tap the green plus on "Who is here?" to pick Boy or Girl and spell a name. Saved on the tablet. Pencil badge edits it.
- **Home button = reset:** the house button clears the guest, bill, rooms and requests for a fresh start (the new friend and sound setting stay).

## v8

- **Character design:** the green plus now opens a Look tab (skin color, hair color, hair style, extra: none/glasses/bow/crown) with a big live preview, then a Name tab. Saved on the tablet; the pencil badge edits both. Friends saved before v8 keep their boy/girl look.
- Review fixes: selected choice turns yellow with a check, row icons, outlined hair, white eyes and lenses for dark skin tones, Save works with no name (the friend is called Star), unfinished designs are kept as a draft, and a red dot marks the Name tab until a name is typed. The name and look are stored on this iPad only; nothing is sent anywhere.
- **Edit the bottom row:** Alexandra and Natasha now have a pencil badge too. It opens Look and Name tabs and the new look and name show everywhere they appear. Saved on the iPad. Daddy, Mommy and Ollie keep their fixed art.
- **Ponytail:** Natasha now has a ponytail, and ponytail is a fifth hair style for everyone. Alexandra and Natasha each have an Original button on their edit screen that restores the first look and name.
- **Round 2 polish:** Original needs a second tap ("Sure?") so a stray tap cannot wipe a design; the keyboard has a space bar and the delete key sits inside it, so the name field is wider; the first letter typed replaces the old name; names are limited to letters and spaces (10 max); the Name-tab dot shows only for a new friend; glasses and crown redrawn; saving an unchanged classmate keeps the original art.

## Notes for grown-ups

- Looks, names and the new friend are saved in the browser on this iPad only. Nothing is sent anywhere.
- Open the app from the **Home Screen icon** and make changes there. The Home Screen app and the Safari tab keep separate saved data. Safari can clear saved data for a site that has not been opened for about a week, and clearing website data erases custom looks and names.
- In Private Browsing (or if storage is blocked) changes cannot be saved; the app shows a note saying so.
- Names accept the letters A to Z and spaces only (up to 10).
