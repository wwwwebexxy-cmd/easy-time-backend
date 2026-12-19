# Easy Time Curtains & Blinds Backend

## Render deployment

Install dependencies with `pip install -r requirements.txt`. In the Render web
service settings, use this start command:

```sh
gunicorn myproject.wsgi:application
```

The Django project package is `myproject`. Configure the production variables
in `.env.example` through the Render environment settings before starting the
service.
