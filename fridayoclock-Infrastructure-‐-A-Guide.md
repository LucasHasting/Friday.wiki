Pre-requisites:
1. A Personal Laptop/Computer.
2. Google Cloud Credits (via a professor or your own wallet).
3. A GitHub account with a repo ready to go.
4. A domain name (we recommend [NameCheap](https://www.codecademy.com/search?query=Make%20a%20Website%20with%20NameCheap&fromPrevSearch=2d790d2d-2c26-415f-938e-e87fe041e4ab)).

Steps to setup the fridayoclock infrastructure:
1. Generate SSH Keypairs on your local machine for your local machine and Google Cloud VM.
2. Create the VM (Google Cloud): Smallest amount of resources.
3. Request a static public IP.
4. Put your public key on the Google Cloud VM twice.
  * Your local username.
  * The runner username for GitHub actions.
5.  Connect via ssh and update apt package manager
6. Install programs
  * nodejs, npm, git, nginx, pm2
7. Atart nginx service, and enable to start on boot
8. Delete default nginx config file
9. Add the config file from _ to nginx
10. Add SSL cert
11. Go to godaddy (or other service for managing your domain name)
* We recommend NameCheap
12. Add an A record to point your domain name to the static IP address on the Google Cloud VM.
13. Add 2 SRV records, one for HTTP and one for HTTPS
14. (optional) Add 1 SRV record for SSH
15. Connect via SSH
16. Setup the SSL Certificate
17. Setup CI/CD Pipeline to infrastructure. 