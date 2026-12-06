This project created to demonstrate automated service deployment using GitHub actions on. It is using IaC stack of Ansible + Terraform to provision and configure infrastructure on Google Cloud to deploy the docker container with Node.js application
Tools and languages used:
```
- GitHub Actions
- YAML
- JavaScript with Node.js
- Ansible
- Terraform
- Docker
```

Repository also heavily using GitHub Secrets and variables to store sensitive information for CD pipelines:
```
ARTIFACT_ENCRYPTION_KEY - AES-256 Encryption key required for encryption Terraform state file artifact
---
DOCKERHUB_TOKEN - private token from Docker Hub 
DOCKERHUB_USERNAME - username of the Docker Hub profile 
---
GCP_PROJECT_NAME - name of the Google Cloud project 
GCP_PROJECT_REGION - region of Google Cloud compute instances
GCP_PROJECT_ZONE - zone of Google Cloud compute instances
GCP_SERVICE_ACCOUNT_CONTENTS - Base64 encoded JSON file contents
GCP_SSH_PRIVATE_KEY - SSH private key related to public keys added into Compute instances
GCP_USERNAME - username of Google Cloud account
---
NODEJS_SECRET - secret password for Node.js web-server base auth
NODEJS_SECRET_MESSAGE - message to show after succesful authentication
NODEJS_SECRET_USER - secret username for Node.js server base auth
NODEJS_SERVER_PORT - port for Node.js web-server
```

Project have 4 workflows with their own purpose of infrastructure management:
1. `Provision infrastructure on GCP using Terraform` - will accept file with providers `terraform/config.tf` and resources definition `terraform/main.tf`. Require `GCP_SERVICE_ACCOUNT_CONTENTS` variable. After workflow completion, will return encrypted Terraform state file;
2. `Destroy infrastructure on GCP using Terraform` -  this workflow expects Terraform state file to work. If state file is present, then workflow will try to automatically destroy any infrastructure provisioned. Will return an error, if any additional changes is not present in the state file;
3. `Set up GCP instances using Ansible with dynamic inventory` - configures provisioned compute instances. This workflow updates system, install short list of necessary packages for system administration, configure `UFW` firewall with SSH and install `Node.js` app;
4. `Update Node.js Docker image` - CI pipeline that will build an `Docker` image on `Node.js` application and upload it to the `Docker Hub` registry.

TODO:
- ~Make names (docker, node, nginx) more conventional~
- ~Repository should have automatic CI-pipeline, which will rebuild containers for node.js API and NGINX server, when their configuration changes (filters)~
- ~Make workflows more visible by separating steps to different jobs~
- ~Implement inputs to workflows~
- ~Test other triggers~
- ~Create one CI pipeline (or separate) for Ansible and Terraform~
- ~Terraform provisioning should somehow tag created VM instances, for future usage by Ansible~
- ~GHA runners with Ansible need to be authenticated against GCP~
- ~VM configuration controlled by Ansible will not have control machine, every change will be done by GHA runners~
