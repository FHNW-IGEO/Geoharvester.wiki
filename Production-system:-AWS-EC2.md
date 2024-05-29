# AWS EC2
The production system runs on an AWS EC2 instance using Ubuntu. The first part of this guide describes how to set up this instance from scratch. The second part how to deploy updates.


## A. Set up instance from scratch
A rough howto that describes the necessary steps to set up an EC2 instance and deploy Geoharvester to it. For connecting to a running instance (e.g. to update the code, see below)

### 1. Get an instance up and running
Requirements: Access to the AWS console, IAM Account . This needs to be provisioned by Swisstopo.

#### Configuration
- After login search for EC2 in the AWS Console.
- Choose "start instance" 
- Assign servername, choose Linux based OS (either AWS Linux or Ubuntu)
- Pick free tier machine
- Pick your SSH key pair from the list (this is the same key that you should have locally on your PC, assigned by Swisstopo).
- Security group as is for now (can edit later)
- Up the memory to 16 GB (default is 8GB, but not sufficient for our app)
- Anything else, leave as default.
- Start the instance and wait a moment until it is flagged as "running".

#### Security rules
Set these security rules in the settings of your instance. Add more SSH IPs if your coworkers need access as well. Allow all IPs is discouraged for security concerns. Port 3000 is not really required, 8000 is needed for the backend.

![AWS_Security](https://user-images.githubusercontent.com/36440175/227956190-487f4aa3-3d0d-447b-bf5a-7b7a2dbea5ee.png)

#### Optional: Add your co-workers:
- Follow this guide: https://repost.aws/knowledge-center/new-user-accounts-linux-instance
- To get their public key (if it is in AWS already): Use AWS CLI and "describe key pairs" outlined here: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/describe-keys.html#retrieving-the-public-key
- Ask for their public ip (https://ip4.me/) and add it to the security settings (SSH)
- On the instance, copy your .ssh folder to /root: `sudo cp -r .ssh /root/.ssh`
- Add your coworkers public keys into /root/.ssh/authorized_keys
- Create a folder in /var, e.g. `mkdir /var/www` 
- Change ownership so that all users can read & write: `sudo chmod -R 777 /var/www`. Use this folder to clone the repo (/var/www/Geoharvester and /var/www/html/react for the frontend)


#### Optional: Add a swapfile
If you encounter performance issues, a swapfile might help to take load of RAM:
https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

#### Optional: Assign Elastic IP
Note that this will change the IP of your instance (for SSH access)
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-eips-allocating

---

### 2. Connect to instance via SSH
- From a terminal: `~ ssh -i "swisstopo_key" ubuntu@ec2-<ip with "-" instead ".">.eu-central-1.compute.amazonaws.com`
- Swisstopo key is the one you created on your machine and have send to Swisstopo (private key, not .pub)
- If you connect from a folder diffrent from where the key is located, add the correct path.

---

### 3. Set up instance
Instance is like a fresh ubuntu machine, so all required dependencies need to be installed. For single access, you can use your home directory. If coworkers need access to the application, follow the "Add your coworkers" paragraph first (see above). 

#### Git
- Generate ssh key on the instance then add it to your Github account
- See e.g. https://jdblischak.github.io/2014-09-18-chicago/novice/git/05-sshkeys.html
- Clone the repo to the instance.

#### Node
- Add node, npm and nvm
- See e.g. https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04
- From frontend folder run `npm run build` to build the frontend as static files.

#### Docker & Backend
- See e.g. https://docs.docker.com/engine/install/ubuntu/ for installation
- If you get a permission denied error when trying to start docker, follow this [guide](https://www.digitalocean.com/community/questions/how-to-fix-docker-got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket):   
- Exit the connection and reconnect to apply changes
- Start docker as described in the Readme.md file to get the backend up and running
- **IMPORTANT:** As listed in the .gitignore file you need to manually add two files that contain passwords for the database and must not be checked into git. Put both into the server/app/redis folder and make sure that the password matches:
`1) redis.conf file with requirepass= set to a password`
`2) redis.env file with REDIS_HOST_PASSWORD= set to the same password.`

- To add your co-workers: https://www.configserverfirewall.com/ubuntu-linux/add-user-to-docker-group-ubuntu/

#### Nginx
- Install with `sudo apt install nginx`
- Add (new) config to `/etc/nginx/sites-enabled/` on instance
- Make sure that in the file /etc/nginx/nginx.conf there is no conflicting definition (this will give an error when restarting nginx). If there is a http server defined, it should include this line, so that the definition from sites-enabled is loaded `include /etc/nginx/sites-enabled/*;`
- Adjust the server name, it should be the public IP you get from AWS console
- Restart nxing to apply changes: `sudo service nginx restart`
- You can view the logs with `cat /var/log/nginx/error.log`
- default file:

```
        server {
                listen 443 ssl;
                server_name 3.76.227.122;
                root /var/www/html/react;
                index index.html index.htm;
                ssl_certificate     /var/www/geoharvester.ch.crt;
                ssl_certificate_key /var/www/myserver.key;
                ssl_protocols       TLSv1 TLSv1.1 TLSv1.2 TLSv1.3;
                location / {
                        try_files $uri $uri/ /index.html;
                }
                location ^~ /api/ {
                        proxy_pass http://127.0.0.1:8000;
                        proxy_redirect off;
                        proxy_http_version 1.1;
                }
        }
```
- If you don`t have the certificate and key, they need to be generated with Gandi and the help of swisstopo. Make sure they are on the machine in the path specified.

#### Frontend
We are not running the frontend as process (like you do during development) but instead serve static files with NGINX. Unfortunately we cannot use the build folder (see above) directly but have to copy the files to another location. **For frontend (code) updates** make sure to build the files and copy them to this new location, otherwise your update will not be reflected on the server.
- Create a new folder on the instance: `mkdir /var/www/html/react/`
- Copy files: `sudo cp -r /var/www/Geoharvester/client/build/* /var/www/html/react/`
- Set permissions: `chown -R www-data:www-data /var/www/html/react`

#### Curl & Cron
Github actions are used (in the project repository) to run the scraper and create a geoservices.csv file at fixed time intervals. To copy (download) such a file automatically to the server we use a cronjob. 
- Install curl on the system with `sudo apt install curl`and verify with `curl -V`
- Install cron `apt-get install cron`
- Execute `crontab -e` then add this line `0 7 * * 1 curl -o /var/www/Geoharvester/server/app/tmp/geoservices_CH.csv  https://raw.githubusercontent.com/FHNW-IVGI/Geoharvester/main/scraper/data/geoservices_CH.csv` as well as an **empty line** beneath it.
- The cron job will execute at the defined time and download the file.

#### NLP models / spacy
We need the language packs for preprocessing the data. Without this, the csv parsing and ingestion might fail.
- Install pip (`sudo apt install python3-pip`) and python if needed.
- Install dependency `pip install "spacy~=3.3.1`. This should also install `spacy-legacy==3.0.12`, verify with pip freeze.
- Install language packs: `python3 -m spacy download en_core_web_sm && python3 -m spacy download fr_core_news_sm && python3 -m spacy download de_core_news_sm && python3 -m spacy download it_core_news_sm`

---

## B. Update code on an existing instance
Requirements: SSH access to the instance, have your (private) ssh key ready.
For more info see the details above.

### Locations on EC2:
- Frontend folder: **/var/www/html/react**
- Project / Backend folder: **/var/www/Geoharvester**
- Nginx config: **/etc/nginx/sites-enabled/Geoharvester_nginx** (A copy of the conf is found  in the project folder)

### Connect
- From a terminal: `~ ssh -i "swisstopo_key" ubuntu@ec2-<ip with "-" instead ".">.eu-central-1.compute.amazonaws.com` (use your key name instead of "swisstopo_key")

### Add ssh key to your github repo
- Find the ssh key of the EC2 instance in the home directory, .ssh folder (`ls -la`)
- Add it to your github account (See last step here: https://jdblischak.github.io/2014-09-18-chicago/novice/git/05-sshkeys.html - do not create a new key, if there is one already)

### Update code
- Go to project / backend folder: **/var/www/Geoharvester**
- Pull code changes (git pull origin main)
- Backend: Restart docker (`docker compose --env-file ./app/redis/redis.env  up --build` from server folder)
- Frontend: Build & copy frontend (`npm run build` and `sudo cp -r /var/www/Geoharvester/client/build/* /var/www/html/react/`. Do not run the frontend as process (npm start), as static files are served with NGINX.
