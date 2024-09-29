# Requirements
## Record Income and Expenses
- Users can add their spending activities.
- Add a description of the activity (e.g., receiving a salary of 10,000 baht, spending 500 baht).
- At the end of the day, the total remaining balance will be displayed.
- Users can click to view the spending details of that day.

## Saving Tracking
- Users can click on "Create Goal" to set a savings goal by entering:
  - The amount they want to save. (e.g., 1,000 baht)
  - The time they want to save the money. (e.g., 1 year)
  
### The app will show:
- The minimum amount to save per day (as "minimum saving").
- A progress bar based on the information entered.
- Average saving per day:
  - For "average saving," it shows the average amount saved per day for that goal over time.
  - If the user saves as recommended, the average saving will equal the minimum saving.
  - If the user doesn't save as recommended, the minimum saving will increase to help reach the goal within the specified time.
- Users can click to view the goal details, which will show a graph (similar to a burndown chart) of the money collected.

### On the Goal page:
- There is a button that takes the user to another page, where they can:
  - Enter the amount of money the user wants to save that day.
  - The app will calculate the total amount needed to save per day to cover all goals (but the user can save any amount they want).
  - After entering the savings for the day, the app will:
    - Show how much should be saved for each goal and the percentage.
    - The percentage is based on the amount they need to save and the time remaining, sorted by importance.
  - The user can edit the percentage of savings allocated to each goal.
  - Users can choose whether or not to add the saved amount to the income and expenses page.
  - If they choose to, the app will record the savings and deduct it from the remaining balance.

## Multi-Currency Support
- Users can select which currency they want to save up money in each day.
- This feature will use ExchangeRate-API [2].

