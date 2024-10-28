## Installation and configuration

1. Clone the repository
```
git clone https://github.com/MoneyMap-Project/MoneyMap.git
```
2. Change directory to MoneyMap
```
cd MoneyMap
```
3. Create virtual environment
```
python -m venv venv
```
4. Activate virtual environment
    On MacOS or Linux:
    ```
    . venv/bin/activate
    ```
    On Windows:
    ```
    venv\Scripts\activate
    ```
5. Install required packages
```
pip install -r requirements.txt
```
6. Set Up the Secret Key 
 - 6.1 open cmd then type "python"
```
python
```
 - 6.2 copy this line and place it in cmd
```
from django.core.management.utils import get_random_secret_key
```
 - 6.3 After that place this one in cmd
```
print(get_random_secret_key())
```
 - 6.4 Now you will get the secret key, copy it and replace value of "SECRET_KEY" in sample.env
On Linux/MacOS:
- 6.5 create .env file and copy content in sample.env to .env
7. Install Docker in case you don't have it yet.
- 7.1 Run this command in terminal
```
docker-compose up -d
```
8. Run database migration
```
python manage.py migrate
```
9. Load initial data
```
python manage.py loaddata moneymap_demo_data.json
```
10. Run server
```
python manage.py runserver
```
note: if css not show try to use
```
python manage.py runserver --insecure
```


