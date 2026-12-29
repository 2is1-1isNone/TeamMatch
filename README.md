# TeamMatch

A Django web app that helps sports team managers and coaches schedule their season. Teams enter the dates they can play, at home or away, and TeamMatch builds the division schedule from them.

98% vibe coded over 6 weeks with VS Code and Copilot.

## Features

- Teams, grouped into clubs, grouped into associations, each with its own admins
- Team availability calendars
- Automatic division schedules by age group and tier, listing any matchups that could not be scheduled
- Email sign-in

The app still calls itself "TeamSchedule" in places.

## Stack

Python, Django 5.1, PostgreSQL, Bootstrap 5 and JavaScript.

## Run it locally

You need Python 3.10 or higher and PostgreSQL. SQLite will not work, because one of the migrations fails on it.

```bash
git clone https://github.com/2is1-1isNone/TeamMatch.git
cd TeamMatch
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env       # then set SECRET_KEY and the DB_ values
createdb teamschedule
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://localhost:8000>. The Django admin is at `/admin`.

Sending email is optional and uses Gmail: set `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` (an app password) in `.env`.

## Deployment

The repo includes a `render.yaml` for [Render](https://render.com/). See [DEPLOYMENT.md](DEPLOYMENT.md).

## License

[MIT](LICENSE)
