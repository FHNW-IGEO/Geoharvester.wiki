# AWS EC2

## From scratch
A rough howto that decribes the necessary steps to set up an EC2 instance and deploy Geoharvester to it. For connecting to a running instance (e.g. to update the code, see below)

### Get an instance up and running:
Requirements: Access to the AWS console, IAM Account . This needs to be provisioned by Swisstopo.

#### Configuration:
- After login search for EC2 in the AWS Console.
- Choose "start instance" 
- Assign Servername, choose Linux based OS (either AWS Linux or Ubuntu)
- Pick free tier machine
- Pick your SSH key pair from the list (this is the same key that you should have locally on your PC, assigned by Swisstopo).
- Security group as is for now (can edit later)
- Up the memory to 16 GB (default is 8GB, but not sufficient for our app)
- Anything else, leave as default.
- Start the instance and wait a moment until it is flagged as "running".

#### Further changes:
Set these security rules in the settings of your instance. Add more SSH IPs if your coworkers need access as well. Allow all IPs is discouraged for security concerns. Port 3000 is not really required, 8000 is needed for the backend.






### Connect to instance via SSH
- From a terminal: `~ ssh -i "swisstopo_key" ubuntu@ec2-<ip with "-" instead ".">.eu-central-1.compute.amazonaws.com`
- Swisstopo key is the one you created on your machine and have send to Swisstopo (private key, not .pub)
- If you connect from a folder diffrent from where the key is located, add the correct path.

### Setup instance
Instance is like a fresh ubuntu machine, so all required dependencies need to be installed.

#### Git:
- Generate ssh key on the instance then add it to your Github account
- See e.g. https://jdblischak.github.io/2014-09-18-chicago/novice/git/05-sshkeys.html
- Clone the repo to the instance.

#### Node:
- Add node, npm and nvm
- See e.g. https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04
- From frontend folder run `npm run build` to build the frontend as static files.

#### Docker:
- See e.g. https://docs.docker.com/engine/install/ubuntu/ for installation
- If you get a permission denied error when trying to start docker, follow this guide: https://www.digitalocean.com/community/questions/how-to-fix-docker-got-permission-denied-while-trying-to-connect-to-the-docker-daemon-socket  
- Exit the connection and reconnect to apply changes
- Start docker as described in readme to get the backend up and running

#### Nginx:
- Install with `sudo apt install nginx`
- Add (new) config to `/etc/nginx/sites-enabled/` on instance
- Adjust the server name, it should be the public IP you get from AWS console
- Restart nxing to apply changes: `sudo service nginx restart`

#### Frontend:
We are not running the frontend as process (like you do during development) but instead serve static files with NGINX. Unfortunately we cannot use the build folder (see above) directly but have to copy the files to another location. **For frontend (code) updates** make sure to build the files and copy them to this new location, otherwise your update will not be reflected on the server.
- Create a new folder on the instance: `mkdir /var/www/html/react/`
- Copy files: `sudo cp -r /home/ubuntu/Geoharvester/client/build/* /var/www/html/react/`
- Set permissions: `chown -R www-data:www-data /var/www/html/react`