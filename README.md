# Study Task Tracker API

A simple REST API built with Flask and SQLite to manage study tasks.

## Features
- Add, view, complete and delete tasks
- Input validation with proper error responses
- SQLite database

## Tech Stack
Python, Flask, SQLite

## How to Run
```
pip install flask
python app.py
```
The server runs at http://127.0.0.1:5000

## Endpoints
| Method | URL | What it does |
|--------|-----|--------------|
| GET | /tasks | List all tasks |
| POST | /tasks | Add a task (JSON: title, subject) |
| PUT | /tasks/<id> | Mark a task as done |
| DELETE | /tasks/<id> | Delete a task |

## Example
POST /tasks
```
{"title": "Revise Java", "subject": "CS"}
```