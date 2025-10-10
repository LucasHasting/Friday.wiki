## What are we doing...

a step by step of nothing (other than prereqs) => code to gh with ci/cd to g/cloud server to domain 

Prerequisites:
1. A Personal Laptop/Computer.
2. Google Cloud Credits (via a professor or your own wallet).
3. A GitHub account with a repo ready to go (a js app).
4. A registered domain name (we recommend [NameCheap](https://www.codecademy.com/search?query=Make%20a%20Website%20with%20NameCheap&fromPrevSearch=2d790d2d-2c26-415f-938e-e87fe041e4ab)).
5. SSH Installed (might be installed by default)

---


Steps to setup the fridayoclock infrastructure:

## 1️⃣ SSH 🔐🔑

_Generate SSH Keypairs on your local machine for your local machine and Google Cloud VM._

- head to your local dev box
- pull up your terminal 

```bash
ssh-keygen -t ed25519
```

- save the ssh key in a location you will remember
- .pub = public key, otherwise it is the private key

## 2. Google ☁ VM

- now head over to g/cloud
- sign in 
- click the 3 horizontal bars in the upper left corner

_give it some resources and request a static public IP, leave default OS._

### Go to Compute Engine -> VM instances

![2-1](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/2-1.png)

### Select your resources

![2-2](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/2-3.png)

_ We choose the smallest size, if you will use a database, you will need more memory _

![2-3](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/2-2.png)

![2-4](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/2-4.png)

### Go to Networking (on the left hand side) -> External IPv4 Address -> Ephemeral -> Reserve static external IP address

![2-5](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/2-5.png)

## 3. Add SSH Public 🔑

### You will be brought back to the instances. Click on the instance
![3-1](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/3-1.png)

### Edit the instance
![3-2](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/3-2.png)

### Scroll until you find SSH keys, add your keys. Be sure to include your user and the runner user
![3-3](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/3-3.png)

## 4. Programs and 📦

### Connect via ssh and update apt package manager

- head to your local dev box
- pull up your terminal 

```
ssh user@<location>
sudo apt update
```

![4](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/4.png)

### Install what is needed
_ our example project needs: nodejs, npm, git, nginx, pm2 _

```
sudo apt install nodejs npm git nginx
sudo npm install pm2 -g
```

## 5. NGINX

### Start NGINX service, and enable to start on boot 

```
sudo systemctl start nginx
sudo systemctl enable nginx
``` 

### Delete and unlink default NGINX config file 

```
sudo unlink /etc/nginx/sites-enabled/default
sudo rm /etc/nginx/sites-enabled/default
```

### Add the config file to NGINX 

_ Open the following file in a text editor like vim _

```
sudo vim /etc/nginx/sites-available/reverse-proxy
```

_ Add the following file, modifying anything in <> _

```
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

## 6. Go👨‍👦/Domain Setup

### Go to godaddy (or other service for managing your domain name)
* We recommend NameCheap

### Add DNS Records 
  * Add 1 A record to point your domain name to the static IP address on the Google Cloud VM.
  * Add 2 SRV records, one for HTTP and one for HTTPS
  * (optional) Add 1 SRV record for SSH

![10-2](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/10-2.png)

![10-1](https://github.com/LucasHasting/Friday/blob/main/Docs/Wiki%20Images/fridayoclock-guide/10-1.png)


## 7. SSL

### Setup the SSL Certificate ### 

_ follow the guide [here](https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/). _
* Be sure to follow the instructions for NGINX.

### Connect via ssh 

- head to your local dev box
- pull up your terminal 

```
ssh user@<location>
sudo apt update
```

### Restart nginx

```
sudo systemctl restart nginx
```

### Start your app and have it start when the system boots up

```
pm2 start <app>
pm2 startup
pm2 save
```

## (Optional). Setup MongoDB Locally

_ Instructions are [here]() _

## 8. CI/CD

### Add private key to GitHub secretes 

_ Instructions are [here](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets). _
* Look at "Creating secrets for a repository"

### Setup CI/CD Pipeline to infrastructure.  

_ Setup the file yml file _
* Use the following file for GitHub actions, modifying anything in <>.
* It goes in the .github/workflows/main.yml folder, in the project's repository.

```
name:  <Name>
# Trigger this workflow on pushes to the specified branch
on:
  push:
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
            # Here Document, allows for multiple commands while connectd to server 
            cd <Repo_DIR> #go to repo  
            pm2 stop <app> #in case the website is currently running
            git pull #update repo
            pm2 start <app> #start the updated app
            exit  
          EOF

          rm -f private_key.pem # Remove the private key file after use for security
```

Congratulations! You now have a CI/CD Pipeline to a web server hosted in Google Cloud!