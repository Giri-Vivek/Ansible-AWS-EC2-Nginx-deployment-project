# Ansible AWS EC2 Nginx Deployment Project

# Objective
To configure Ansible in a cloud environment using AWS EC2 instances and automate the installation of Nginx web server on a remote server.

---

# Cloud Setup
- 2 AWS EC2 Ubuntu instances
  - Controller Node (Ansible installed)
  - Managed Node (Target server)
- SSH key-based authentication configured

---

# Technologies Used
- AWS EC2
- Ubuntu
- Ansible
- SSH
- Nginx
- Linux Shell

------------------------------------------------------------------------------

# Steps Performed

# 1. AWS EC2 Setup
- Created 2 Ubuntu EC2 instances
- Configured security group to allow SSH (port 22) and HTTP (port 80)

# 2. Ansible Installation
- Installed Ansible on controller node

# 3. SSH Configuration
- Configured key-based authentication between controller and managed node

# 4. Inventory Setup
- Created inventory file with remote EC2 IP address

# 5. Playbook Execution
- Created Ansible playbook to install and start Nginx

---
    .yml file


