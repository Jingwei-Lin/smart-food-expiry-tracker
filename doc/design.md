# Design

## Structure

```mermaid
flowchart TB
  S[Screens] --> C[Inventory context]
  C --> P[(Phone storage)]
  C --> N[Reminder service]
  S --> U[Logic in utils]
  U --> F[Open Food Facts]
  U --> A[AI model]
  U --> D[Donation data in the app]
```

| Part | Purpose |
| --- | --- |
| `app/src/app` | Screens. Each file is one page |
| `app/src/context` | The food inventory. Screens change food only through this part |
| `app/src/services` | Scheduling of reminders |
| `app/src/utils` | Logic without a user interface, with tests beside it |
| `app/src/data` | Donation points and Australian suburbs |

## Main design choices

| Choice | Reason |
| --- | --- |
| No server and no accounts | The inventory stays private on the phone, and most features work offline |
| Local reminders, not push messages | The phone can schedule them itself, so no server is needed |
| Donation points stored in the app | A live search took 27 to 40 seconds |
| The user brings their own AI key | No key is stored in the code |
| Expiry date is an estimate | Open Food Facts gives the product name. The app estimates the shelf life from the food category, and the user can correct it |

## Keeping data safe

- A change is saved first and shown after that, so the screen never shows data that was not saved.
- Each item is checked when the app starts. One damaged item does not stop the others from loading.
- AI keys are kept in the secure storage of the phone.

## Reminders

- Each item can have two reminders at 9 am: one before the expiry date and one on the day.
- A change to the name, the date or the notice period sets the reminders again.
- When an item is eaten, donated, thrown away or deleted, its reminders are cancelled.

## Recipes

1. The user ticks food. Food that expires soon is already ticked.
2. The app sends the names and the days left to the chosen model.
3. The app checks the reply. A recipe that uses food the user did not tick is removed.
4. The user can save a recipe, or mark its food as eaten.
