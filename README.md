# Red Devils Newsroom

![Red Devils Newsroom. From the press box to the inbox.](assets/newsroom.svg)

[![Newsroom checks](https://github.com/Cianos88/newsroom-capstone/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/Cianos88/newsroom-capstone/actions/workflows/check.yml)
[Editorial workflow](docs/workflow.rst) · [Python reference](news/services.py) · [Tests](news/tests.py)

I built this around a choice I’d want as a United fan. I might follow a journalist for their tactical analysis without wanting every match report their publication puts out. In this app, the byline decides who gets the email.

| Who | What they can do |
| --- | --- |
| Reader | Follow individual writers or publications and see a personal feed. |
| Journalist | Submit a story independently or write for a publication. |
| Editor | Create a publication, add writers and approve or return a story. |

When a writer edits a published piece, it comes off the public feed until an editor approves it again. The tests cover that handover, who receives each email and what happens if the approval log goes down.

## Run locally

Clone the project first, then choose Docker or a Python environment.

```bash
git clone https://github.com/Cianos88/newsroom-capstone.git
cd newsroom-capstone
```

### Docker

With Docker running, build the image and start the local demo.

```bash
docker build -t newsroom .
docker run -d --name newsroom -p 127.0.0.1:8000:8000 newsroom
docker logs -f newsroom
```

The container creates the SQLite tables on startup. Once Django is listening, press Ctrl+C to leave the logs. On a fresh container, load the optional sample stories once.

```bash
docker exec newsroom python manage.py loaddata demo_content
```

Open [the newsroom](http://127.0.0.1:8000/). Use `docker stop newsroom` and `docker start newsroom` to keep the demo data. Removing the container deletes its database. Run the tests separately with `docker run --rm newsroom python manage.py test`.

### Python virtual environment

Use Python 3.12. These commands are for macOS or Linux.

Create and activate a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the project dependencies and create the local database.

```bash
python -m pip install -r requirements.txt
python manage.py migrate
```

To populate the homepage with optional sample content, load the demo fixture once
after migrating and before adding your own accounts or content.

```bash
python manage.py loaddata demo_content
```

The fixture adds a publication, journalist and editor accounts, two approved
sample articles, and a published newsletter. The names and articles are examples for the demo.
Use a fresh database because the fixture uses fixed record IDs. The sample accounts
have unusable passwords, so create your own accounts to try the role-based flows.

Start the development server. The three newsroom roles are available directly on the site.

```bash
python manage.py runserver
```

## Try the editorial workflow

Open [the newsroom](http://127.0.0.1:8000/). Select **Join** and choose a role. A Django administrator account is optional.

1. Register a **Journalist**, then sign out.
2. Register an **Editor** and choose **Publications → Create publication**. Enter the publication name and description, tick the journalist and save. The editor becomes a member automatically.
3. Sign back in as the journalist. Under **My newsroom → Submit a story**, select the publication and send the story for review.
4. A **Reader** can follow that publication under **My sources**. As the editor, open **Review queue** to approve the article. It now appears on the publication page.

Editor registration is open in the local demo. Set `EDITOR_SIGNUP_CODE` in the environment to require an invitation. With `DJANGO_DEBUG=false`, editor registration always requires a configured code. Before hosting publicly, set a private `DJANGO_SECRET_KEY`, disable debug and restrict allowed hosts. None of the sign-up choices grants Django administrator access.

For a stable signing key, run `python -c "import secrets; print(secrets.token_urlsafe(50))"` and set the result as `DJANGO_SECRET_KEY` in your shell. For Docker, pass `-e DJANGO_SECRET_KEY` before the image name. Without it, sessions expire when Django restarts. Keep keys, tokens and SMTP credentials out of Git. The development server is for local use.

The development email backend prints messages in the terminal. To send live email, obtain credentials from your email provider, select Django's SMTP backend and set the SMTP environment variables before starting Django.

```bash
export EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
export EMAIL_HOST=smtp.example.com
export EMAIL_PORT=587
export EMAIL_HOST_USER=your-mailbox@example.com
export EMAIL_HOST_PASSWORD='your-smtp-password'
export EMAIL_USE_TLS=true
export DEFAULT_FROM_EMAIL=newsroom@example.com
```

## Run the tests

The tests use a separate database. They cover permissions, article reviews, subscriptions, email recipients, newsletters and API responses. The HTTP call for approval logging is mocked in the unit tests.

```bash
python manage.py test
```

## API

The API requires token authentication, except for the token-issuing endpoint. Obtain a token at `POST /api/token/` with a username and password, then include it with subsequent requests as `Authorization: Token <token>`.

| Route | Use |
| --- | --- |
| `GET /api/articles/` | List approved articles |
| `GET /api/articles/<id>/` | Retrieve an article visible to the account |
| `POST /api/articles/` | Submit an article as a journalist |
| `PUT`, `PATCH`, `DELETE /api/articles/<id>/` | Manage an article where role and ownership allow |
| `GET /api/articles/subscribed/` | List a reader's followed-source articles |
| `GET`, `PUT /api/subscriptions/` | View or replace a reader's followed publications and journalists |
| `POST /api/articles/<id>/approve/` | Approve a submission as an editor |
| `GET /api/publishers/` | List publications and their newsroom members |
| `GET /api/newsletters/` | List published newsletters |
| `POST /api/newsletters/` | Create an issue as a journalist or editor |
| `GET`, `PUT`, `PATCH`, `DELETE /api/newsletters/<id>/` | Read or manage an issue according to role and ownership |
| `POST /api/newsletters/<id>/publish/` | Publish an issue and email followers |
| `GET /api/approved/` | Check approval records as an editor |
| `POST /api/approved/` | Record an editor's article approval |
| `GET /api/me/` | View the authenticated account's safe profile fields |

Approval sends an email to subscribers of the article's source and posts an authenticated request to this application's approval-log endpoint. The workflow uses the local database and the configured email backend.

## MariaDB

The default configuration uses SQLite. On macOS, install and start MariaDB, then create the database and application user.

```bash
brew install mariadb
brew services start mariadb
mariadb
```

At the MariaDB prompt, run the following SQL, choosing a password for the local database user.

```sql
CREATE DATABASE red_devils_newsroom CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'newsroom_user'@'127.0.0.1' IDENTIFIED BY 'your-local-database-password';
GRANT ALL PRIVILEGES ON red_devils_newsroom.* TO 'newsroom_user'@'127.0.0.1';
GRANT ALL PRIVILEGES ON test_red_devils_newsroom.* TO 'newsroom_user'@'127.0.0.1';
EXIT;
```

Set the connection variables before running migrations.

```bash
export DB_ENGINE=mariadb
export DB_NAME=red_devils_newsroom
export DB_USER=newsroom_user
export DB_PASSWORD='your-local-database-password'
export DB_HOST=127.0.0.1
export DB_PORT=3306
python manage.py migrate
```

For a fresh MariaDB demo, run `python manage.py loaddata demo_content` after migrating. Migrations create the tables. They do not copy existing SQLite records.

Stop the local service when it is not needed with `brew services stop mariadb`.

`PyMySQL` provides the MySQL-compatible driver used by Django. The `.venv`, local database, and secrets are excluded from the project files.

## Documentation

Open [the guide](docs/index.rst) here or open `docs/_build/html/index.html` in a browser after cloning. The HTML includes a searchable reference built from the Python docstrings.

To rebuild it, activate the Python environment above and run these commands from the project root with Make installed.

```bash
python -m pip install -r requirements-docs.txt
make -C docs clean
make -C docs html SPHINXOPTS="-W"
```
