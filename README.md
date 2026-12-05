# Trip Spend: Cederberg road trip, 17 December 2026 to 2 January 2027

An offline expense tracker for the Durban to Cape Town road trip via the Cederberg.
Everything is stored on your own phone, so it works at Jamaka with no signal. Nothing is
sent anywhere unless you tap the backup button yourself.

Live at **https://vjkoekemoer.github.io/cederberg-tracker/**

## Getting it onto your phone

1. Open the address above in **Chrome** on your phone, with signal.
2. Tap **Install app** on the banner at the bottom. If there's no banner, tap the **⋮**
   menu (top right), then **Add to Home screen**, then **Install**.
3. Open it once from the new **Trip Spend** icon while you still have signal, so it's
   saved for offline use.

> The repository is public, which is what makes GitHub Pages free. There's no spending
> data in it: your entries live on your phone and in your backups, never here. What is
> public is the route, the places you're staying and the dates, since they're built into
> the app. People's names have been left out.

## How to use it

Three tabs, plus the **Add expense** button that's always at the bottom.

| Tab | What it's for |
|---|---|
| **Summary** | Total spent, petrol and tolls, the daily average, spend by category and by how you paid. Tap any row to see those expenses in the Log. |
| **Itinerary** | Each stop, where you're staying, the plan for each day, and what you spent there |
| **Log** | Every expense, newest first. Tap one to change or delete it. Backup is at the bottom. |

Every expense needs an amount, a category (Petrol & tolls, Groceries, Meals out, Tours &
activities, Shopping, Other) and how you paid (Cash, Debit card, Credit card). The app
remembers how you paid last time.

## Backup

The app keeps everything on your phone. If the phone is lost or wiped, so is the data.

- **Save backup** opens the share sheet. Pick **Drive** (or email it to yourself). Do this
  every couple of days; the line under the total turns yellow if it's been more than three.
- **Export for Excel** gives you a spreadsheet of every expense.
- **Restore a backup** brings everything back from a backup file, for example on a new
  phone.

## If you need to change something

The whole app is `index.html`, with `sw.js` making it work offline. The itinerary is the
`ITIN` block near the top of the script in `index.html`.

After changing anything, bump **both** `CACHE` at the top of `sw.js` and `APP_VERSION` in
`index.html` (`v1` to `v2`), then push:

```
git add -A
git commit -m "what you changed"
git push
```

GitHub Pages republishes within a minute or two. The version bump is what tells your phone
its saved copy is out of date. Open the app with signal and check the version under
Backup in the Log tab.
