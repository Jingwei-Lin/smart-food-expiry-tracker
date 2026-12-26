# Smart Food Expiry Tracker

A mobile app that helps university students waste less food. It scans groceries, reminds the user before food expires, suggests recipes and shows places that accept food donations. It was built for COMP5216 Mobile Computing at the University of Sydney (2026, Semester 2).

These pages are a rewritten summary of our three project reports. The facts were checked against the code in this repository. The submitted files and all documents about study participants are not included.

| Page | What is in it |
| --- | --- |
| [overview.md](overview.md) | The problem, the idea and what is in scope |
| [design.md](design.md) | Structure of the app and the main design choices |
| [progress.md](progress.md) | The three project phases and what changed |
| [results.md](results.md) | User study, tests, limitations and next steps |

The [main README](../README.md) has the setup steps and data formats. The [user guide](../userguide/README.md) shows every screen.

## Facts

| Item | Detail |
| --- | --- |
| Team | 4 people |
| Dates | August to October 2026 |
| Stack | TypeScript, React Native, Expo, Expo Router |
| Outside services | Open Food Facts, OpenStreetMap data, and an AI model chosen by the user |
| Tests | Jest and React Native Testing Library, run by GitHub Actions |

## My contribution

- **First version of the app:** home page, manual entry, item page and expiry display
- **Expiry reminders:** scheduling, rescheduling after a change, and opening the item from a reminder
- **AI recipes, second half:** Gemini and Matilda models, checks on each reply, and saved recipes
- **Accessibility:** labels and roles for screen readers
- **Tests and documents:** screen tests, the user guide and much of the main README
