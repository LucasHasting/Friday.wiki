# NGINX
Links
* [reverse proxy config](https://phoenixnap.com/kb/nginx-reverse-proxy)
* [nginx stack overflow](https://stackoverflow.com/questions/17413526/nginx-missing-sites-available-directory)
* [ssl cert](https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/)

Steps
1. install nginx 
2. start nginx service, and enable to start on boot
3. add config file to nginx
    * /etc/nginx/sites-available/reverse-proxy
4. delete default config
5. add SERV records for port 80/443 (HTTP/HTTPS)
6. add SSL cert
    * ran into issue of no encryption: resolved by waiting
7. Change code slightly: 0.0.0.0 -> 127.0.0.1 (connect via reverse proxy)
8. Remove port 3000 rule for google cloud firewall

# PM2
Links
* [pm2 tutorial](https://pm2.keymetrics.io/docs/usage/quick-start/)

Steps
1. npm install pm2 -g
2. change node app.mjs -> pm2 start app.js 
3. change pkill node -> pm2 stop app.js

# Course Webpage Topics
* [MongoDB Atlas Database Structure](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/MongoDB-Atlas-Database-Structure)

# Other
* godaddy - add subdomain (in domain settings)
* [Week 2 notes](https://drive.google.com/file/d/1Ek3mxUvgBaKpkxMoDNnaR4EAOKq1V4tC/view?usp=sharing)