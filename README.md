# Plant Processing Site Recommender (Flask)

Lists the states recorded as processing sites for a chosen plant.

## Features

- Choose a plant and see matching states
- Data stored in the `plant_record` table

## Built with

- Python
- Flask
- MySQL (Flask-MySQLdb)
- Bootstrap
- jQuery

## Getting started

1. Install Python 3.
2. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/code-preacher/Plant_Processing_Flask_Python.git
   cd Plant_Processing_Flask_Python
   pip install -r requirements.txt
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_static_folder.zip`.
4. Create a MySQL database named `plant_processing` and import `sql/plant_processing.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `app.py`.
6. Run it:

   ```bash
   python app.py
   ```
7. Open `http://localhost:5000`.

## Database tables

`plant_record`

## Project structure

| Folder | Contents |
| --- | --- |
| `sql/` | Database file |
| `templates/` | HTML templates |

## Notes

- The page title mentions machine learning, but results come from a database lookup.
- The query in `app.py` is built from user input. Use a parameterised query before putting it online.
