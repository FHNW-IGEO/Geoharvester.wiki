# AWS EC2

## From scratch
A rough howto that decribes the necessary steps to set up an EC2 instance and deploy Geoharvester to it. For connecting to a running instance (e.g. to update the code, see below)

### Get an instance up and running:
Requirements: Access to the AWS console, IAM Account . This needs to be provisioned by Swisstopo.

Steps:
- After login search for EC2 in the AWS Console.
- Choose "start instance" 
- Assign Servername, choose Linux based OS (either AWS Linux or Ubuntu)
- Pick free tier machine
- Pick your SSH key pair from the list (this is the same key that you should have locally on your PC, assigned by Swisstopo).
- Security group as is for now (can edit later)
- Up the memory to 16 GB (default is 8GB, but not sufficient for our app)
- Anything else, leave as default.
- Start the instance and wait a moment until it is flagged as "running".

### Install AWS cli