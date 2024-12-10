## Domain class diagram

![image](https://github.com/user-attachments/assets/02cf4eec-73c2-4628-b074-871ef8e26018)
This diagram represents the domain diagram for managing **Goals**, **Income/Expenses**, and **Tags** in a system using the Django framework. It also includes user authentication from Django's built-in `AUTH_USER_MODEL`.

---

## Entities and Their Relationships

### 1. **User (`AUTH_USER_MODEL`)**
   - This is the default user model from Django (`django.contrib.auth.User`).
   - **Attributes:**
     - Managed internally by Django, e.g., `username`, `password`, `email`.
   - **Relationships:**
     - A user **has** multiple `Goal` records (0 or more).
     - A user **has** multiple `IncomeExpense` records (0 or more).
     - A user **has** multiple `Tag` records (0 or more).

---

### 2. **Goal**
   - Represents a financial goal for a user.
   - **Attributes:**
     - `goal_id`: Primary Key (PK) for uniquely identifying a goal.
     - `user_id`: Foreign Key (FK) referencing the `AUTH_USER_MODEL` to associate the goal with a user.
   - **Relationships:**
     - A goal can be **associated with** multiple `IncomeExpense` records (0 or more).
     - Each `IncomeExpense` can also reference multiple `Goal` records (Many-to-Many relationship).

---

### 3. **IncomeExpense**
   - Tracks individual income or expense entries.
   - **Attributes:**
     - `IncomeExpense_id`: Primary Key (PK) for uniquely identifying an entry.
     - `user_id`: Foreign Key (FK) referencing the `AUTH_USER_MODEL` to associate the record with a user.
     - `tags`: Many-to-Many relationship with `Tag` for categorizing entries.
     - `goal`: Many-to-Many relationship with `Goal` to link the income/expense to a financial goal.
   - **Relationships:**
     - Each `IncomeExpense` can **use** multiple `Tags` (0 or more).
     - Each `IncomeExpense` can be **associated with** multiple `Goal` records (0 or more).

---

### 4. **Tag**
   - Represents a category or label for income/expense entries.
   - **Attributes:**
     - `name`: Name of the tag (e.g., "Groceries", "Salary").
     - `user_id`: Foreign Key (FK) referencing the `AUTH_USER_MODEL` to associate tags with a user.
   - **Relationships:**
     - Each `Tag` can be **used by** multiple `IncomeExpense` records (0 or more).

---

## Relationships Summary
- **User and Goal**: One-to-Many (A user can have multiple goals).
- **User and IncomeExpense**: One-to-Many (A user can have multiple income/expense entries).
- **User and Tag**: One-to-Many (A user can have multiple tags).
- **Goal and IncomeExpense**: Many-to-Many (A goal can be linked to multiple income/expenses and vice versa).
- **IncomeExpense and Tag**: Many-to-Many (An income/expense can have multiple tags and vice versa).

---

## Cardinality
- **1**: Represents a single instance.
- **0..***: Represents zero or more instances.
- **M2M (Many-to-Many)**: Represents a bidirectional relationship where multiple entities can reference each other.

---

This diagram is a representation of how users can manage goals, income/expense entries, and categorize them using tags, all while maintaining strong relationships between entities for efficient data management.

