to run vscode
sagar@DESKTOP-FP5CAME:/mnt/c/Users/Sagar/Desktop/anible and terraform$

once you destroy the terrafrom everthing will go but when u will apply again everthing will come back.
put tht ip in hosts.ini file and run the ansible.

ANSIBLE_CONFIG=./ansible.cfg ansible-playbook -i inventory/hosts.ini playbooks/site.yml
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook -i inventory/hosts.ini playbooks/deploy.yml
ANSIBLE_CONFIG=./ansible.cfg ansible-playbook -i inventory/hosts.ini playbooks/hardening.yml

visit the new ip.