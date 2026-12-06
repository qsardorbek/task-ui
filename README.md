# Task UI

The web frontend for [task-api](https://github.com/qsardorbek/task-api), written in Python with [ReactPy](https://reactpy.dev/) and Bootstrap and served by FastAPI.

## Pages

Landing, sign-up, email verification, login, home and the task list. The task list has pagination and a modal for adding tasks.

## Stack

Python · ReactPy · reactpy-router · FastAPI · Bootstrap

## Run

Start the task-api backend first, then:

```bash
pip install -r requirements.txt
uvicorn src.main:app --reload
```

Set the backend URL in `src/config.py`. `t.py` is a helper that fills the API with random tasks for testing.

## Layout

```
src/pages/       Page components
src/components/  Reusable UI components (navbar, inputs, pagination, loaders)
src/service/     API client for Task API
src/static/      Styles
```
