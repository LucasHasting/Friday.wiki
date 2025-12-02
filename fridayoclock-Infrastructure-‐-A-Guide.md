## What are we doing...

A step by step of nothing (other than pre-reqs) => Code to GitHub with CI/CD to Google Cloud server to domain.

_User Story: As a web developer, I want a web server and a CI/CD pipeline, so that I can make a cool website._

_Goal: Setup a production pipeline._

Prerequisites:
1. A Personal Laptop/Computer.
2. Google Cloud Credits (via a professor or your own wallet).
3. A GitHub account ([here](https://github.com/signup)) with a repo ready to go (a NodeJS app).
4. A registered domain name (we recommend [NameCheap](https://www.codecademy.com/search?query=Make%20a%20Website%20with%20NameCheap&fromPrevSearch=2d790d2d-2c26-415f-938e-e87fe041e4ab)).
5. SSH Installed (might be installed by default).

---


Steps to setup the fridayoclock infrastructure:

## 1️⃣ SSH 🔐🔑

### Generate SSH Keypairs on your local machine.

- Head to your local dev box.
- Pull up your terminal.

```bash
ssh-keygen -t ed25519
```

- Save the ssh key in a location you will remember.
- .pub = public key, otherwise it is the private key.

## 2️⃣. Google ☁ VM

- Now head over to Google Cloud.
- Sign in.
- Click the 3 horizontal bars in the upper left corner.

_Give it some resources and request a static public IP, leave default OS._

### Go to Compute Engine -> VM instances.

![2-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/2-1.png)

### Select your resources.

![2-2](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/2-2.png)

_We choose the smallest size, if you will use a database, you will need more memory (g1-small or larger)._

![2-3](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/2-4.png)

![2-4](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/2-3.png)

### Go to Networking (on the left hand side) -> External IPv4 Address -> Ephemeral -> Reserve static external IP address.

![2-5](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/2-5.png)

## 3️⃣. Add SSH Public 🔑

### You will be brought back to the instances. Click on the instance.
![3-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/3-1.png)

### Edit the instance.
![3-2](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/3-2.png)

### Scroll until you find SSH keys, add your keys. Be sure to include your user and the runner user.
![3-3](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/3-3.png)

## 4️⃣. Programs and 📦

### Connect via ssh and update apt package manager.

- Head to your local dev box.
- Pull up your terminal.

```bash
ssh user@<location>
sudo apt update
```

![4](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/4.png)

### Install what is needed.
* Our example project needs: nodejs, npm, git, nginx, pm2.

```
sudo apt install nodejs npm git nginx
sudo npm install pm2 -g
```

## 5️⃣. NGINX

### Start NGINX service, and enable to start on boot.

```bash
sudo systemctl start nginx
sudo systemctl enable nginx
``` 

### Delete and unlink default NGINX config file.

```bash
sudo unlink /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-enabled/default
```

### Add the config file to NGINX.

_Open the following file in a text editor like vim._

```bash
sudo vim /etc/nginx/sites-available/reverse-proxy
```

_Add the following file, modifying anything in <>._

```bash
server {
    listen 443;
    server_name <domain name>;

    location / {
        proxy_pass http://127.0.0.1:<port used>;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

_Add the following symbolic link._
```bash
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/
```

## 6️⃣. Go👨‍👦/Domain Setup

### Go to godaddy (or other service for managing your domain name).
* We recommend NameCheap.

### Add DNS Records.
  * Add 1 A record to point your domain name to the static IP address on the Google Cloud VM.
  * Add 2 SRV records, one for HTTP and one for HTTPS.
  * (Optional) Add 1 SRV record for SSH.

![10-2](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/10-2.png)

![10-1](https://github.com/LucasHasting/Friday/blob/main/docs/wiki/fridayoclock-guide/10-1.png)


## 7️⃣. SSL

### Setup the SSL Certificate.

_Follow the guide [here](https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/)._
* Be sure to follow the instructions for NGINX.

### Connect via SSH.

- Head to your local dev box.
- Pull up your terminal.

```bash
ssh user@<location>
sudo apt update
```

### Restart NGINX.

```bash
sudo systemctl restart nginx
```

### Start your app and have it start when the system boots up.

```bash
pm2 start <app>
pm2 startup
pm2 save
```

## (Optional). Setup MongoDB Locally

_Instructions are [here](https://www.mongodb.com/docs/v7.0/tutorial/install-mongodb-on-ubuntu/)._

## 8️⃣. CI/CD

### Add private key to GitHub secretes.

_Instructions are [here](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)._
* Look at "Creating secrets for a repository".

### Setup CI/CD Pipeline to infrastructure.  

_Setup the file yml file._
* Use the following file for GitHub actions, modifying anything in <>.
* It goes in the .github/workflows/main.yml folder, in the project's repository.

```bash
name:  <Name>
# Trigger this workflow on pushes to the specified branch
on:
  <push|pull_request>:
    branches:
      - <branch>
jobs:
  deploy:
    runs-on: ubuntu-latest # Run this job on the latest Ubuntu version

    steps:
      - name: <Name>
        env:
          PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }} # Reference the private key stored in GitHub Secrets
        run: |
          echo "$PRIVATE_KEY" > private_key.pem # Write the private key to a file
          chmod 600 private_key.pem # Set the appropriate permissions for the key file

          # Establish an SSH connection and execute commands on the remote server
          ssh -o StrictHostKeyChecking=no -i private_key.pem -tt <user>@<Web Server> <<EOF  
            # Here Document, allows for multiple commands while connected to server 
            cd <Repo_DIR> #go to repo  
            npm ci
            pm2 delete <app> #in case the website is currently running
            git pull #update repo
            pm2 start <app> #start the updated app
            exit  
          EOF

          rm -f private_key.pem # Remove the private key file after use for security
```
---

Congratulations! You now have a CI/CD Pipeline to a web server hosted in Google Cloud!