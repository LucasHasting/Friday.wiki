## What are we doing...

A step by step of nothing (other than pre-reqs) => Code to GitHub => Website hosted on render.

_User Story: As a web developer, I want a way to host a website, so that I can make a cool website._

_Goal: Setup a development pipeline._

Prerequisites:
1. A Personal Laptop/Computer.
2. A GitHub account [here](https://github.com/signup) with a repo ready to go (a NodeJs app).
3. A Render Account ([here](https://dashboard.render.com/register)).
3. (Optional) A MongoDB Atlas Account ([here](https://www.mongodb.com/lp/cloud/atlas/try4-reg?)).
---

Steps to setup the website:

## 1️⃣ Setup Render

### Select Dashboard.

![1-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-1.png)

### Select New -> Web Service.

![1-2](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-2.png)

### Select your repo, Node as the language, and the branch you want hosted.

![1-3](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-3.png)

### Select the directory of the source, "npm i" as the build command (if you make use of packages), and the start command for your app (example: app.mjs). 

![1-4](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-4.png)

### Select the free instance.

![1-5](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-5.png)

### Include any environment variables.

![1-6](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-6.png)

### Click on the service.

![1-7](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-7.png)

### Click connect, note the Render IP Address Ranges.

![1-8](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/1-8.png)

## 2️⃣ (Optional) Setup MongoDB Atlas

### (Optional steps - If you do not already see Free as an option).

_Create a new project._

![2-0-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-0-1.png)

_Give it a name, click next._

![2-0-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-0-2.png)

_Click Create Project._

![2-0-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-0-3.png)

_Click Clusters (on the right hand side) and create a new cluster._

![2-0-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-0-4.png)

### Select Free.

![2-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-1.png)

### Enter user info and then select Create New Database User.

![2-2](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-2.png)

### Click Choose a connection method.

![2-3](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-3.png)

### Select Drivers.

![2-4](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-4.png)

### Ensure NodeJS is already accepted.

![2-5](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-5.png)

### Now, you have your connection string, keep not of it for your program, select Done.

![2-6](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-6.png)

### Go to Network Access.

![2-7](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-7.png)

### Add Render IP Address Ranges and ensure your current IP Address is included in the list.

![2-8](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/render-guide/2-8.png)

---

Congratulations! You now have a website hosted in Render!