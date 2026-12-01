# Task Manager: starter code

The class project for the Full-Stack unit: a React + Vite client and a Django REST API with PostgreSQL. It starts as two separate halves. During the unit you connect them with Docker Compose and Nginx, then add login and tasks across the whole stack.

```
client/    React + Vite (react-router, react-bootstrap, axios)
db/        the PostgreSQL Dockerfile
server/    Django: task_api (settings), user_app (sign up / log in), task_app (tasks)
docker-compose.yml   runs db + server together, the same setup as the Back-End unit
```

## Run the back end

The same Docker Compose setup you used for the Pokedex in the Back-End unit:

```bash
docker compose up -d --build
docker compose exec backend python manage.py makemigrations
docker compose exec backend python manage.py migrate
```

Open http://localhost:8000/api/v1/test/ and you should see `{"connected": true}`.

| Command | What it does |
|---|---|
| `docker compose ps` | both services and their status (`db` should say **healthy**) |
| `docker compose logs -f backend` | Django's output, including your `print()`s; Ctrl+C stops following |
| `docker compose exec backend bash` | a shell inside the Django container |
| `docker compose down` | stop and remove the containers (the `task_data` volume keeps your data) |

"Port is already allocated"? Another project is still using 5433 or 8000: run `docker compose down` in that project first.

## Run the front end

```bash
cd client
npm install
npm run dev
```

Open the Local URL it prints. The front end does not call the back end yet: logging in and the task list are fake, and a refresh forgets everything. Connecting them is the job of this unit.
