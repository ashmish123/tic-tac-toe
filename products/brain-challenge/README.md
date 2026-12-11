# 30-Day Brain Challenge: a digital product you can sell

`index.html` is the whole product: one file that opens in any browser, works offline and needs no
account. Buyers download it, double-click it, and play.

## What's inside

- **30 days, 90 puzzles.** Each day has three: a riddle, a logic puzzle and a speed round.
- **Riddles:** 30 handwritten brain teasers, with a hint and a reveal for each.
- **Logic puzzles** rotate between number sequences, mini sudoku (4×4, then 6×6 from week 3)
  and word scrambles. The content for each day is fixed, so every buyer gets the same day 12.
- **Speed rounds** alternate between 60 seconds of mental maths and a memory grid.
- **Difficulty rises each week:** warm-up, steady, tricky, expert.
- **Progress tracking:** stars (out of 90), days completed and a daily streak, saved in the
  buyer's browser.
- **Certificate** that unlocks after day 30, with the buyer's name, ready to print.
- Light and dark mode, and works on phones.

## Try it

Open `index.html` in a browser. Tick **Open every day** to jump around while testing, and use
**Reset progress** at the bottom to start over.

## Selling it

1. **Pick a platform.** Gumroad, Payhip, Etsy (digital download) or Ko-fi all accept a single
   file. Zip it first (`30-day-brain-challenge.zip`) so email clients and browsers don't try to
   open the HTML directly.
2. **Add a short "How to open" note** to the zip, e.g. `START HERE.txt`:
   > Unzip, then double-click index.html. It opens in your web browser. Keep using the same
   > browser on the same device so your progress and streak are saved.
3. **Screenshots for the listing:** the 30-day board, a sudoku day, the memory grid, and the
   certificate (tick "Open every day" and finish day 30, or describe it).
4. **Pricing:** similar puzzle downloads commonly sell for a few dollars; test a low price and a
   bundle (for example with a printable version) before settling.

### Listing copy (edit to taste)

**Title:** 30-Day Brain Challenge: Daily Riddles, Logic Puzzles and Memory Games

**Description:**
Give your brain a daily workout. Every day for 30 days you get three new puzzles: a riddle, a
logic puzzle (number sequences, mini sudoku or word scrambles) and a speed round (mental maths
or a memory grid). They start easy and get harder each week. Earn up to 90 stars, keep your
streak going, and unlock a printable certificate when you finish.

- Instant download: one file, opens in any web browser
- Works offline, on computer, tablet or phone
- No app, no account, no ads
- Great for adults, teens, classrooms and family challenges

## Customising

All content is near the top of the `<script>` block in `index.html`:

- `RIDDLES`: 30 entries, one per day. `q` question, `h` hint, `a` accepted answers (lower case,
  no spaces), `n` a numeric answer, `s` the answer shown on reveal.
- `WORDS`: four word lists, one per week's difficulty.
- Colours are CSS variables at the top of `<style>` (`--brand`, `--acc`, `--soft`).
- Change the title in `<title>` and `<h1>` to rebrand.

Progress is stored under the browser key `brain30.v1`; if you sell a second edition, change
the key so editions don't share progress.
