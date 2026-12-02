# Integrating third parties: hotel import

A small Django app that pulls city and hotel data from a remote, password-protected CSV feed, stores it in a database and lets you browse the hotels per city.

## What it does

- `python manage.py import_csv` downloads two CSV files (cities and hotels) with HTTP basic auth and adds or updates the records, so running it again doesn't create duplicates.
- Hotels with an unknown city code are skipped.
- `/hotels/` shows a dropdown with all cities and lists the hotels in the city you pick.

## Tech

Python · Django 6 · requests · SQLite · pytest

## Project structure

```
config/                       Django settings and root URLs
hotels/models.py              City and Hotel models
hotels/imports/csv_import.py  Download and import logic
hotels/management/commands/   The import_csv command
hotels/views.py               Hotels-per-city view
tests/                        Model, view and import tests
```

## Run it locally

You need Python 3.12 or newer.

```bash
git clone https://github.com/Sezgin3880/Integrating-third-parties.git
cd Integrating-third-parties
python -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py import_csv   # fetch cities and hotels from the feed
python manage.py runserver
```

Then open http://127.0.0.1:8000/hotels/.

The repo includes a SQLite database with data that was already imported, so the page also works without running the import. The feed URLs are set in `config/settings.py`.

## Tests

```bash
pip install pytest pytest-django
pytest --ds=config.settings
```

The import tests mock the HTTP request, so they run without a network connection.

## License

MIT
