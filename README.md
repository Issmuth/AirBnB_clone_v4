# AirBnB clone v4

The last stage of the AirBnB clone project from the ALX Software Engineering programme. It adds a dynamic front end with jQuery on top of the earlier parts: the console, the MySQL storage, the REST API and the Flask pages.

Built on the project's shared base code. My work is credited in `AUTHORS`.

## What's inside

| Path | What it holds |
| --- | --- |
| `console.py` | Command interpreter to create, show, update and delete objects |
| `models/` | The data models, stored in a JSON file or in MySQL through SQLAlchemy |
| `api/v1/` | REST API in Flask for states, cities, places, amenities, users and reviews |
| `web_flask/` | Server-rendered pages in Flask |
| `web_dynamic/` | Pages that load and filter places from the API with jQuery |
| `web_static/` | The static HTML and CSS |
| `*-deploy_web_static.py` | Fabric scripts to deploy the static site |

## Run the API

```bash
cat setup_mysql_dev.sql | mysql -uroot -p
HBNB_MYSQL_USER=hbnb_dev HBNB_MYSQL_PWD=hbnb_dev_pwd HBNB_MYSQL_HOST=localhost \
HBNB_MYSQL_DB=hbnb_dev_db HBNB_TYPE_STORAGE=db HBNB_API_HOST=0.0.0.0 HBNB_API_PORT=5000 \
python3 -m api.v1.app
```

Then start a dynamic page in another terminal, for example `python3 -m web_dynamic.4-hbnb`.
