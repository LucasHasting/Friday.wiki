## What are we doing...

A step by step of nothing (other than pre-reqs) => Code to GitHub => Website hosted on render.

_User Story: As a web developer, I want a way to host a website, so that I can make a cool website._

_Goal: Setup a development pipeline._

Prerequisites:
1. A Personal Laptop/Computer.
2. A GitHub account with a repo ready to go (a NodeJs app).
3. A Render Account ([here]())
3. (Optional) A MongoDB Atlas Account ([here]())
---


Steps to setup the website:

## 1️⃣ Setup Render

### Select Dashboard

[1-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-1.png)

### Select New -> Web Service 

### Select your repo

### Select Node as the language, and the branch you want hosted

### Select the directory of the source, "npm i" as the build command (if you make use of packages), and the start command for your app (example: app.mjs) 

### Select the free instance

### Include any environment variables

### Click on the service

### Click connect, note the Render IP Address Ranges

## 2️⃣ (Optional) Setup MongoDB Atlas

### (Optional steps - If you do not already see Free as an option)

_Create a new project_

_Give it a name, click next_

_Click Create Project_

_Click Clusters (on the right hand side) and create a new cluster_

### Select Free

### Enter user info and then select Create New Database User

### Click Choose a connection method

### Select Drivers

### Ensure NodeJS is already accepted

### Now, you have your connection string, keep not of it for your program, select Done

### Go to Network Access

### Add Render IP Address Ranges and ensure your current IP Address is included in the list

---

Congratulations! You now have a website hosted in Render!