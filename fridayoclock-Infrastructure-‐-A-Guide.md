Pre-requisites:
1. A Personal Laptop/Computer.
2. Google Cloud Credits (via a professor or your own wallet).
3. A GitHub account with a repo ready to go.
4. A domain name (we recommend [NameCheap](https://www.codecademy.com/search?query=Make%20a%20Website%20with%20NameCheap&fromPrevSearch=2d790d2d-2c26-415f-938e-e87fe041e4ab)).

Steps to setup the fridayoclock infrastructure:
1. Generate SSH Keypairs on your local machine for your local machine and Google Cloud VM.
2. Create the VM (Google Cloud) - give it the smallest amount of resources and request a static public IP.
3. Edit the instance and put your public key on the Google Cloud VM twice, then save.
  * Your local username.
  * The runner username for GitHub actions.
4. Connect via ssh and update apt package manager
5. Install programs
  * nodejs, npm, git, nginx, pm2
6. Atart nginx service, and enable to start on boot
7. Delete default nginx config file
8. Add the config file from _ to nginx
9. Add SSL cert
10. Go to godaddy (or other service for managing your domain name)
* We recommend NameCheap
11. Add an A record to point your domain name to the static IP address on the Google Cloud VM.
12. Add 2 SRV records, one for HTTP and one for HTTPS
13. (optional) Add 1 SRV record for SSH
14. Connect via SSH
15. Setup the SSL Certificate
16. Setup CI/CD Pipeline to infrastructure. 