Project: Terraform + Ansible Todo App Deployment

Flow:

Terraform → AWS EC2 → Ansible → Docker → React + Node.js + PostgreSQL → Nginx

Ansible automates:

Install Git & Docker
Clone GitHub repository
Create Docker network
Start PostgreSQL
Build & start Node.js backend
Build & start React frontend
Configure Nginx
Verify containers

Ports:

80 → Nginx → Public
8081 → React → Internal only
8080 → Node.js → Internal only
5432 → PostgreSQL → Internal only

Deploy command:

ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook \ -i inventory/hosts.ini playbooks/deploy_todolist.yml

Access:
http://EC2_PUBLIC_IP