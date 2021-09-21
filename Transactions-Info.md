Transactions are basically "records" of a challenge submit/hint purchase etc. They are used to calculate the scores of users and edits to them modify the scoreboard

## Transactions Management
- You can edit/delete/create transactions in the `Transactions` page.
- Transactions can be any hint/submission etc.
- **Creating** & **Editing** of transactions will trigger a scoreboard update that updates the score of the user automatically
- **Deleting** transactions will **not** update the scoreboard automatically due to limitations in the cache
  - In such a situation, you would have to request users to manually refresh the page to obtain a new cache