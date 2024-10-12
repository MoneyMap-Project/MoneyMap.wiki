# Python Project Development Guidelines for MoneyMap

## 1. Environment Setup

Ensure all necessary frameworks, packages, and libraries are installed for the MoneyMap project. You can install all dependencies from the `requirements.txt` file. This project will be developed using Python 3.11.

```bash
pip install -r requirements.txt
```

## 2. Version Control Practices

Before working on a new feature for MoneyMap, create a new branch. This practice facilitates easier review of previous work, bug fixing, and protects the main branch from erroneous code.

- Create a new branch for each feature or bugfix
- Submit a pull request when ready to merge
- Request reviews from other team members before merging

Example workflow:
```bash
git checkout -b feature/saving-goal-creation
# Implement saving goal creation functionality
git push origin feature/saving-goal-creation
# Create pull request on GitHub/GitLab
```

## 3. Naming Conventions

Use clear and descriptive names for functions, attributes, files, and directories related to MoneyMap features. This improves code readability and maintainability.

Examples:
- Functions: `calculate_minimum_saving()`, `update_savings_progress()`
- Variables: `user_goal_amount`, `savings_time_period`
- Classes: `SavingsGoal`, `CurrencyConverter`
- Files: `savings_tracker.py`, `goal_management.py`
- Directories: `savings/`, `currency/`, `tests/`

## 4. Testing

Write unit tests for models, views, and complex logic in the MoneyMap app. This ensures code reliability and makes it easier to refactor in the future.

Example using pytest:
```python
def test_calculate_minimum_saving():
    goal = SavingsGoal(amount=1000, period=365)  # 1000 baht in 1 year
    assert calculate_minimum_saving(goal) == pytest.approx(2.74, 0.01)  # 2.74 baht per day

def test_update_savings_progress():
    goal = SavingsGoal(amount=1000, period=365)
    update_savings_progress(goal, 100)  # Save 100 baht
    assert goal.progress == pytest.approx(0.1, 0.01)  # 10% progress
```

## 5. Error Handling and Logging

Provide developer-friendly error messages while logging detailed information for MoneyMap operations. This aids in debugging and improves the overall developer experience.

Example:
```python
import logging

logging.basicConfig(level=logging.DEBUG, filename='moneymap.log', format='%(asctime)s - %(levelname)s - %(message)s')

def create_savings_goal(amount: float, period: int) -> SavingsGoal:
    try:
        goal = SavingsGoal(amount=amount, period=period)
        goal.save()
        logging.info(f"Created savings goal: {amount} baht over {period} days")
        return goal
    except ValueError as e:
        logging.error(f"Failed to create savings goal: {str(e)}")
        raise ValueError("Invalid savings goal parameters")
```

## 6. Type Hints

Use Python's type hints to improve code readability and catch potential type-related errors early in the MoneyMap project.

Example:
```python
from typing import List, Dict
from decimal import Decimal

def allocate_savings(saved_amount: Decimal, goals: List[SavingsGoal]) -> Dict[SavingsGoal, Decimal]:
    # Allocate saved amount to different goals
    pass

def convert_currency(amount: Decimal, from_currency: str, to_currency: str) -> Decimal:
    # Convert amount between currencies
    pass
```

## 7. Code Style

Follow PEP 8 for Python code style in the MoneyMap project. This ensures consistency across the project and improves readability.

Key points:
- Use 4 spaces for indentation
- Limit lines to 79 characters
- Use snake_case for function and variable names
- Use CamelCase for class names
- Add docstrings to functions, classes, and modules

Example:
```python
class SavingsGoal:
    """Represents a savings goal in the MoneyMap system."""

    def __init__(self, amount: Decimal, period: int, currency: str = "THB"):
        self.amount = amount
        self.period = period
        self.currency = currency
        self.progress = Decimal("0.0")

    def update_progress(self, saved_amount: Decimal) -> None:
        """
        Update the progress of the savings goal.

        Args:
            saved_amount (Decimal): The amount saved towards this goal.

        Returns:
            None
        """
        self.progress += saved_amount / self.amount
        if self.progress > 1:
            self.progress = Decimal("1.0")
```

Remember to use tools like `flake8` or `pylint` to check your code for PEP 8 compliance.

## 8. Multi-Currency Support

When implementing multi-currency support using ExchangeRate-API:

- Create a separate module for currency operations
- Use environment variables to store API keys
- Implement proper error handling for API requests
- Cache exchange rates to reduce API calls

Example:
```python
import os
import requests
from decimal import Decimal
from functools import lru_cache

API_KEY = os.getenv("EXCHANGERATE_API_KEY")
BASE_URL = "https://v6.exchangerate-api.com/v6/{}/latest/THB"

@lru_cache(maxsize=32)
def get_exchange_rates():
    response = requests.get(BASE_URL.format(API_KEY))
    response.raise_for_status()
    return response.json()["conversion_rates"]

def convert_to_thb(amount: Decimal, from_currency: str) -> Decimal:
    rates = get_exchange_rates()
    if from_currency == "THB":
        return amount
    return amount / Decimal(str(rates[from_currency]))
```