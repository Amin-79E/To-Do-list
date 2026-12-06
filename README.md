# To-Do List App
#### Video Demo: <PASTE YOUR YOUTUBE URL HERE>

A simple to-do list with a dark purple theme. Tasks are saved to a file (`tasks.json`) on your computer, so they are still there when you close the browser.

<img width="1917" height="1033" alt="screenshot" src="https://github.com/user-attachments/assets/8e26bb82-7056-4042-9d97-6801cbedb8ad" />

## Description

A simple web-based to-do list that runs locally and needs no internet connection. It is for anyone who wants to organize and track their activities and goals.

## Features

- Add tasks with the **Add** button or the Enter key
- Click a task to check it off, click **×** to delete it
- Double-click a task to edit it (Enter to save, Esc to cancel)
- **Clear completed** removes all checked tasks at once
- Counter showing how many tasks are left
- Empty-state message when there are no tasks
- Data saved to `tasks.json` through a small Node.js server

## Built with

- HTML, CSS, JavaScript
- Node.js (built-in modules only, no extra packages)

## Project structure

- `index.html`: the base HTML, defining the structure and layout of the visible part of the application.
- `style.css`: handles the design and overall appearance of the application.
- `script.js`: the browser side. It draws the list, handles adding, checking, editing, deleting and clearing tasks, and updates the counter and empty-state message. On page load it requests the saved tasks from the server. After every change it sends the whole task list to the server. The list on the page is the source of truth: before each save, the tasks are read back from the page.
- `server.js`: a small web server using only Node's built-in modules. It serves the three front-end files, and provides one API route, `/api/tasks`. A GET request returns the contents of `tasks.json` (or `null` on the first run, when the file doesn't exist yet). A POST request checks that the body is valid JSON and then overwrites `tasks.json` with it. Other methods are rejected, and only the front-end files are served. The server listens on `127.0.0.1`, so only the local computer can reach it.
- `tasks.json`: created automatically on the first save.

## Design decisions

- **Node.js back end:** I built the back end in Node.js so the whole project uses JavaScript. It needs no extra packages: nothing to install, just run `node server.js`.
- **Biggest challenge:** keeping tasks saved between sessions, even after the server stops. Every change is written to `tasks.json`, and the page loads its tasks from that file on startup. I used a JSON file written by a Node server instead of the browser's `localStorage` because the data then lives in a plain file in the project folder, not inside the browser. It survives clearing browser data, and it can be inspected, backed up or edited by hand.
- **Limitations:** every save replaces the whole file, so with the app open in two tabs, the last save wins and can erase the other tab's changes. If a save fails (for example, the server stopped), the page only logs an error in the browser console and does not warn the user.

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

## Possible additions:

1. A choice to add time for each task.
2. A counter that can be activated to know how much time did a task take you to finish.
3. Pop up notifications about tasks and information related to them.
4. A desk top version(polished).
