# CI/CD
Links
* [What is CI/CD and GitHub Actions](https://www.youtube.com/watch?v=YLtlz88zrLg)
* [The yml file (starter)](https://dev.to/aixart/simplifying-deployment-using-github-actions-and-ssh-for-quick-and-easy-updates-284j)
* [The here document](https://tldp.org/LDP/abs/html/here-docs.html)
* [Issue fix for GitHub issues](https://github.com/rundeck/rundeck/issues/1655)

Steps
1. Added private key to GitHub secrets
    * Ran into small issue: When copying/pasting the private key, ALWAYS include -----BEGIN OPENSSH PRIVATE KEY----- and -----END OPENSSH PRIVATE KEY-----
    * Needed a public key for the runner user
2. Configure the yml file (.github/workflows/main.yml)
    * An ssh fix with [github actions](https://github.com/rundeck/rundeck/issues/1655)

# fridayoclock.com - godaddy
Links
* [Google Cloud](https://cloud.google.com/)
* [SSH Keygen](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
* [Google Cloud Firewall](https://cloud.google.com/firewall/docs/using-firewalls)
* [godaddy DNS records](https://youtu.be/3bhdjNDrWuU?si=OrCAOQvscquprR2Z)

Steps
1. Create the VM (Google Cloud): Smallest amount of resources and request static public IP.
1. generate ssh key pairs and connect via ssh:
    * ssh-keygen -t ed25519
    * add public key to google cloud vm - (in settings for VM)
    * ssh user@IP - using my private key
2. install what is needed:
    * sudo apt update
    * sudo apt install nodejs npm git
3. create firewall rule in google cloud for port 3000
4. Modified node program slightly (0.0.0.0 instead of 127.0.0.1)
5. Added A record and 2 SRV Records to go daddy

# Course Webpage Topics
1. [Agile: Handoffs](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Agile:-Handoffs)
2. [Hello Express! Day 01.](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Hello-Express!-Day-01.)
3. [Node modules: .js vs. .mjs](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Node-modules:-.js-vs.-.mjs)
4. [Primer: Professional Codes of Ethics for Information Systems](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/%F0%9F%93%84-Primer:-Professional-Codes-of-Ethics-for-Information-Systems)
5. [Node Modules & Exports Cheat sheet](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/%F0%9F%93%A6-Node-Modules-&-Exports-Cheatsheet)
6. [Starter Repo Example](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Starter-Repo-Example) (skimmed)
7. [Connect Node.js to MongoDB Atlas (Without Mongoose)](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/%F0%9F%97%84%EF%B8%8F-Connect-Node.js-to-MongoDB-Atlas-(Without-Mongoose)) (skimmed)
8. [Serving Static dirs in Node Express](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/Serving-Static-dirs--in-Node-Express) (skimmed)
9. [Mongoose Step‑by‑Step Guide](https://github.com/barrycumbie/stunning-octo-fortnight-hello-express/wiki/%F0%9F%A7%AD-Mongoose-Step%E2%80%91by%E2%80%91Step-Guide) (skimmed)

# Other
* [Week 1 Notes](https://drive.google.com/file/d/1vFrBYTkoQalzK4_jrxRDVxzJL_9dn5ER/view?usp=sharing)