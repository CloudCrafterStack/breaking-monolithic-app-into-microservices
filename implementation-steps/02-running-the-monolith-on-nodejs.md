## 02 – Running the Monolith on a Basic Node.js Server

## Goal
Running the original monolithic Node.js application directly on the Cloud9 instance (no containers yet) and test its REST API.

---

## 1. Install Dependencies

```bash
cd ~/environment/1-no-container

npm install koa
npm install koa-router
```

This creates the `node_modules/` folder and installs:

* `koa` – web framework
* `koa-router` – routing middleware

---

## 2. Code Walkthrough

Important files:

* `db.json` – fake in-memory “database” (users, threads, posts).
* `server.js` – defines REST endpoints (e.g. `/api/users`, `/api/posts/in-thread/:id`).
* `index.js` – uses the Node `cluster` module to create one worker per CPU and delegates requests to `server.js`.
* `package.json` – sets the entry point to `index.js` and declares dependencies.

---

## 3. Start the Monolith Server

Cloud9 Terminal:

```bash
cd ~/environment/1-no-container
npm start
```

This runs `index.js`, starts the cluster, and listens on port **3000**.

---

## 4. Test the REST API

In a **second** terminal in Cloud9:

```bash
# Root
curl localhost:3000/

# API root
curl localhost:3000/api

# Users collection
curl localhost:3000/api/users

# Single user
curl localhost:3000/api/users/4

# Threads
curl localhost:3000/api/threads

# Posts in a thread
curl localhost:3000/api/posts/in-thread/1
```

You should see JSON responses obtained from `db.json`.  

Back in the first terminal you’ll see simple log lines showing method, path, and timing.

--- 

## 5. Stop the Server 

In the first terminal:

```text
Ctrl + C
```
At this point: verified that the monolith works correctly.

