# To-Do List App
#### Video Demo: <PASTE YOUR YOUTUBE URL HERE>

A simple to-do list with a dark purple theme. Tasks are saved to a file (`tasks.json`) on your computer, so they are still there when you close the browser.

<img width="1917" height="1033" alt="screenshot" src="https://github.com/user-attachments/assets/8e26bb82-7056-4042-9d97-6801cbedb8ad" />

## Description


A simple To-Do list app, works offline and is web based. for anyone who wants to organize and track their activities and goals.
## Features

- Add tasks with the **Add** button or the Enter key
- Click a task to check it off, click **×** to delete it
- Double-click a task to edit it (Enter to save, Esc to cancel)
- **Clear completed** removes all checked tasks at once
- Counter showing how many tasks are left
- Empty-state message when there are no tasks
- Data saved to `tasks.json` through a small Node.js server

## Project structure

- `index.html`: the base HTML code, the structure and layout of the visible side of the application. 
- `style.css`: handles the design and the overall appearance of the application.  
- `script.js`: <what it does, and what it sends to the server and when>
- `server.js`: <what routes it has and what each one does>
- `tasks.json`: created automatically on the first save

## Design decisions

- Used Node.js to build the back-end of the application (using JavaScript) and for needing real-time communication.
- The biggest hassle i faced is, how to save the data between session, in other words how to save the tasks if the server goes down.

## How to run

1. Install [Node.js](https://nodejs.org).
2. Open a terminal in the project folder and run:

```bash
node server.js
```

3. Open http://localhost:3000 in your browser.

Do not open `index.html` by double-clicking it. The page needs the server to save and load tasks. Stop the server with `Ctrl + C`.

## How saving works

Every change is sent to the server, which writes the list to `tasks.json` in the project folder:

```json
[{"text": "Task 1", "done": true}, {"text": "Task 2", "done": false}]
```

To start fresh, stop the server and delete `tasks.json`.
