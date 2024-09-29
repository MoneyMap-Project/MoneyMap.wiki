## Requirements

1. Users can add their spending activities.
   - Add a description of the activity (e.g., receiving a salary of 10,000 baht, spending 500 baht).
   - At the end of the day, the total remaining balance will be displayed.
   - Users can click to view the spending details of that day.

2. Users can create a savings goal by clicking on "Create Goal" and entering:
   - The amount they want to save (e.g., 1,000 baht).
   - The time they want to save the money (e.g., 1 year).

3. The app will display the following information after setting a goal:
   - The minimum amount to save per day (as "minimum saving").
   - A progress bar based on the goal information.
   - The average saving per day:
     - Shows the average amount saved per day for the goal over time.
     - If the user saves as recommended, the average saving will equal the minimum saving.
     - If the user doesn't save as recommended, the minimum saving will increase to meet the goal within the specified time.

4. Users can view goal details, which will show a graph (similar to a burndown chart) of the money collected for the goal.

5. Users can click a button to navigate to another page where they can:
   - Enter the amount of money they want to save for the day.
   - The app will calculate the total amount needed to save per day to cover all goals, though users can save any amount they prefer.

6. After entering the savings for the day, the app will:
   - Show how much should be saved for each goal and the percentage based on priority.
   - The percentage is based on the amount needed to save and the time remaining, sorted by importance.
   - Allow the user to edit the percentage of savings allocated to each goal.

7. Users can choose whether to add the saved amount to the income and expenses page:
   - If they choose to, the app will record the savings and deduct it from the remaining balance.

8. The app will support multi-currency, allowing users to select which currency they want to save in for each day.
   - This feature will use ExchangeRate-API [2].
