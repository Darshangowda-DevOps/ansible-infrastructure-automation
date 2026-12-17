nsible Infrastructure Automation

## Project Overview

Automates Ubuntu infrastructure preparation using Ansible.

## Technologies

- AWS EC2
- Ubuntu Linux
- Ansible
- Nginx
- Java OpenJDK 17
- Git
- YAML
- Jinja2

## Features

1. Installs curl, wget, unzip, tree and htop.
2. Installs Nginx.
3. Installs Java.
4. Installs Git.
5. Creates Linux users and groups.
6. Uses Ansible variables.
7. Uses Ansible handlers.
8. Deploys a website using Jinja2.
9. Displays server information on the webpage.
10. Uses tags for individual roles.
11. Executes on two Ubuntu worker nodes.
12. Demonstrates idempotency.

## Roles

- common
- nginx
- java
- git
- users

## Execution

Install Ansible:

    sudo apt install ansible -y

Configure inventory:

    cp inventory/hosts.example inventory/hosts

Test connectivity:

    ansible webserver -m ping

Check syntax:

    ansible-playbook site.yml --syntax-check

Execute:

    ansible-playbook site.yml --private-key=/path/to/key.pem

## Security

Private keys, passwords, tokens and actual inventory files are excluded from this repository.
