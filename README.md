# FastAPI MVC CRUD Build Solution

## About

This repo contains the solution code for the [Python FastAPI MVC CRUD Build](https://pages.git.generalassemb.ly/modular-curriculum-all-courses/python-fastapi-mvc-crud-build/canvas-landing-pages/fallback.html) Lesson.

## Getting Started

1. Fork and clone this repo.

2. Navigate into the project directory:

```sh
 cd python-fastapi-mvc-crud-build-solution
```

1. Install dependencies (this also creates the virtual environment if it doesn’t exist):

```sh
 pipenv install
```

1. Activate the virtual environment:

```sh
 pipenv shell
```

1. Start the development server:

```sh
 uvicorn main:app --reload
```

> You should now have the app running. Visit [`http://127.0.0.1:8000/docs`](http://127.0.0.1:8000/docs) in your browser to confirm it’s working.

1. Open the project in VS Code:

```sh
 code .
```

# Deployment to Render.com

To deploy this FastAPI application to Render.com, follow these steps:

1. create a `requirements.txt` file to list your dependencies. You can generate this file using pipenv:

   ```sh
   pipenv requirements > requirements.txt
   ```

2. git commit and add this to your repository and push to GitHub.

   ```sh
    git add requirements.txt
    git commit -m "Add requirements.txt for Render deployment"
    git push origin main
    ```

### SETUP DATABASE ON NEON POSTGRES

1. Create a new account on Neon Postgres if you don't have one. <https://neon.com/> and create a new database.

- create a new project, wait for it to finish provisioning
- once it finishes, click the connect button and copy the connection string for later use.

### SETUP RENDER.COM WEB SERVICE

1. Create a new account on [Render.com](https://render.com/) if you don't have one.
2. Click on the "New" button and select "Web Service".
3. Connect your GitHub account and select the repository containing your FastAPI application.
4. In the "Environment" section, choose "Python 3".
5. In the "Build Command" field, enter:

    ```sh
    pip install -r requirements.txt && python3 seed.py
    ```

6. In the "Start Command" field, enter:

    ```sh
    uvicorn app.main:app --host 0.0.0.0 --port $PORT
    ```

7. In the "Environment Variables" section, add a new variable:

   - Key: `DATABASE_URL`
   - Value: Your Neon Postgres connection string (replace `username`, `password`, `host`, `port`, and `database` with your actual database credentials).
   - Key: `JWT_SECRET`
    - Value: A secure random string for JWT secret.

8. Click "Create Web Service" to deploy your application.
