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
