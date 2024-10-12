## Functional Requirements
### 1. Income and Expense Recording

1. Users shall be able to add spending activities. <br>
1. Users shall be able to add a description for each activity (e.g., receiving a salary of 10,000 baht, spending 500 baht). <br>
1. The system shall display the total remaining balance at the end of each day. <br>
1. Users shall be able to view the spending details of a specific day.

### 2. Saving Tracking
2.1. Users shall be able to create a savings goal by entering:
  - The target amount to save (e.g., 1,000 baht)
  -The time period for saving (e.g., 1 year)
  
2.2. The system shall display for each goal:
- The minimum amount to save per day (as "minimum saving").
- A progress bar based on the information entered.
- Average saving per day:
  - For "average saving," it shows the average amount saved per day for that goal over time.
  - If the user save as recommended, the average saving will equal the minimum saving.
  - If the user doesn't save as recommended, the minimum saving will increase to help reach the goal within the specified time.

2.3. Users shall be able to (click) to view the goal details, including a graph of money collected over time.

2.4. There is a button that takes the user to another page, where they can:
  - Enter the amount of money the user wants to save a specific (that) day.
  - The app will calculate the total amount needed to save per day to cover all goals (but the user can save any amount they want).
2.5. After entering the savings for the day, the app will:
  - Show how much should be saved for each goal and the percentage.
  - The percentage is based on the amount they need to save and the time remaining, sorted by importance.
  - The user can edit the percentage of savings allocated to each goal.
2.6. Users can choose whether or not to add the saved amount to the income and expenses page.
  - If they choose to, the app will record the savings and deduct it from the remaining balance.

### 3. Multi-Currency Support
3.1. Users can select which currency they want to save up money in each day.
3.2. This feature will use ExchangeRate-API [2].

## Non-Functional Requirements

### Usability
1. **The user interface shall be intuitive and easy to navigate.**
2. **The app shall provide clear visual representations of financial data (e.g., progress bars, graphs).**

### Performance
1. **The app shall calculate and display financial information in real-time.**
2. **Currency conversion operations shall be completed within 10 seconds.**

### Reliability
1. **The app shall accurately track and calculate all financial data.**
2. **The app shall ensure data consistency across all features (income/expense recording, savings tracking).**

### Security
1. **The app shall implement secure authentication mechanisms to protect user accounts.**

### Scalability
1. **The app shall support multiple savings goals per user.**
2. **The app shall handle a growing number of users and increasing amounts of financial data.**

### Maintainability
1. **The app's codebase shall be well-documented for easy maintenance and updates.**