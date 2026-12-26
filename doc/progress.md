# Progress

## Phases

| Phase | Time | Work |
| --- | --- | --- |
| 1. Concept | August 2026 | Problem, study of other solutions, features and user story |
| 2. Prototype | September 2026 | Paper prototype, clickable prototype, Think Aloud study, first features |
| 3. Final app | October 2026 | All features, new user interface, tests, user guide, demo |

The repository has two releases, `v1.0` and `v2.0`.

## What changed from the first plan

| First plan | Final app | Reason |
| --- | --- | --- |
| Push messages from a server | Reminders made on the phone | No server is needed |
| Live search for donation points | Donation data inside the app | The live search was too slow |
| Shelf life from the food database | Estimate from the food category | The database gives the name, but no shelf life we could use |
| Five screens to add food | Two screens | Adding food is the most common action |
| One list of food | Fridge, Freezer and Pantry tabs | It matches how people store food |

## How we worked

- Each feature was built on a branch and reviewed in a pull request.
- Our rule was to run tests, type checks, code style and format checks before each commit. GitHub Actions runs them now. It was added after the project.
- We wrote a short plan for a feature before we wrote the code. AI tools helped with development, and team members reviewed the output.

## What we learned

- **Test ideas on paper first.** The paper prototype showed problems before we wrote code.
- **Measure an outside service early.** The slow donation search changed our design.
- **Check every AI reply.** Models can return the wrong format or use food that the user does not have.
- **Test on real phones.** Reminders behave differently on Android and iOS.
