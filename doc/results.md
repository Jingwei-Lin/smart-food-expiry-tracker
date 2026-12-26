# Results

## What was delivered

All five planned features work: barcode scan, reminders, donation points, recipes and the summary. The app was tested on iOS and Android.

## User study

We ran a Think Aloud study with four students on the clickable prototype. Each person tried three tasks: add food, set a reminder, and find a recipe. All of them finished every task without help.

| What we heard | What we did |
| --- | --- |
| Choosing an exact reminder date is awkward | The user chooses how many days before the expiry date |
| The reminder setting was hard to find | It is now part of the form for adding food |
| Two packs of the same product look the same | The item page shows the date it was added |
| A mistake should be easy to remove | The user can swipe a row to delete it |

We did not add photos of items, because two equal products look the same in a photo.

## Tests

- Unit tests cover storage, dates, reminders, the summary, donation data and AI replies.
- Screen tests cover the main pages.
- No test needs the internet or an AI key.

## Limitations

- **The study was small.** Four students used a prototype, not the final app. It does not show whether the app reduces food waste.
- **The expiry date is an estimate.** The user must check the date on the pack.
- **Donation points are incomplete.** OpenStreetMap has few places outside the large cities.
- **Reminders can be late on Android,** because the system saves battery.
- **Data stays on one phone.** There is no backup and no sharing with housemates.
- **OpenAI models were not tested.** Gemini, Matilda and DeepSeek were tested.

## Next steps

- Test the final app with more students over several weeks, and measure the food they throw away.
- Update the donation data regularly.
- Add an export, so that users can keep a copy of their data.
