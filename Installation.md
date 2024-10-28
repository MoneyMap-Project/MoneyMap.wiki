# MoneyMap Installation Guide

## Prerequisites
- Git
- Python 3.8 or higher
- Node.js and npm
- PostgreSQL
- pip (Python package manager)
- Virtual environment tool (virtualenv or venv)

## Clone the Repository
```bash
# Clone the MoneyMap repository
git clone https://github.com/MoneyMap-Project/MoneyMap.git

# Navigate to project directory
cd MoneyMap
```

## Backend Setup

### Create and Activate Virtual Environment
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# For Windows
venv\Scripts\activate
# For Unix or MacOS
source venv/bin/activate
```

### Install Python Dependencies
```bash
# Install requirements
pip install -r requirements.txt
```

### Database Setup
```bash
# Create PostgreSQL database
createdb moneymap

# Copy example environment file
cp .env.example .env

# Update .env file with your database credentials
# Edit the following variables in .env:
# DATABASE_URL=postgresql://username:password@localhost:5432/moneymap
```

### Apply Migrations
```bash
# Make migrations
python manage.py makemigrations

# Apply migrations
python manage.py migrate
```

### Dump Database Migrations
```bash
# Dump all data
python manage.py dumpdata --indent 2 > dumps/all_data.json

# Dump specific apps (examples)
python manage.py dumpdata users --indent 2 > dumps/users_data.json
python manage.py dumpdata banking --indent 2 > dumps/banking_data.json
python manage.py dumpdata investments --indent 2 > dumps/investments_data.json

# Dump with exclusions
python manage.py dumpdata --exclude auth --exclude admin --exclude contenttypes --indent 2 > dumps/filtered_data.json
```

### Load Dumped Data
```bash
# Load the dumped data
python manage.py loaddata dumps/all_data.json
```

## Frontend Setup
```bash
# Navigate to frontend directory
cd frontend

# Install npm dependencies
npm install

# Start frontend development server
npm start
```

## Running the Application

### Start Backend Server
```bash
# From the root directory with virtual environment activated
python manage.py runserver
```

### Start Frontend Development Server
```bash
# In a new terminal, from the frontend directory
cd frontend
npm start
```

## Common Issues and Solutions

### Migration Issues
If you encounter migration issues:
```bash
# Reset migrations for a specific app
python manage.py migrate --fake app_name zero
python manage.py makemigrations app_name
python manage.py migrate app_name --fake-initial

# For complete reset
python manage.py reset_db
python manage.py makemigrations
python manage.py migrate
```

### Database Reset
```bash
# Drop and recreate database
dropdb moneymap
createdb moneymap

# Remove migration files (except __init__.py)
find . -path "*/migrations/*.py" -not -name "__init__.py" -delete

# Recreate migrations
python manage.py makemigrations
python manage.py migrate
```

## Development Tips
- Always keep your virtual environment activated while working on the backend
- Use `npm run build` for production frontend builds
- Check `.env.example` for required environment variables
- Use `python manage.py createsuperuser` to create an admin account
- Keep database dumps in the `dumps/` directory
- Run tests using `python manage.py test`

## Important Notes
- Backup your data before performing migration operations
- Never commit sensitive information in `.env` files
- Keep your `requirements.txt` updated when adding new packages
- Follow the project's coding standards and documentation practices
- Create branches for new features and bug fixes

## Troubleshooting
If you encounter any issues:
1. Check the logs in `django.log`
2. Ensure PostgreSQL service is running
3. Verify all environment variables are set correctly
4. Check both frontend and backend console outputs for errors