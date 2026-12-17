# Automated Web Application Deployment Using Ansible

## Project Overview

This project demonstrates automated deployment of a blogging
website using Ansible, Nginx and Jinja2 templates.

The automation installs and configures Nginx, deploys website
files and validates application availability.

## Author

Shruti Pandey
Senior Software Developer | .NET | Angular | DevOps

## Technologies Used

- Ansible Core 2.20.1
- Ubuntu Linux (WSL)
- Nginx
- YAML
- Jinja2
- HTML5 and CSS3
- Git and GitHub

## Key Features

- Automated Nginx installation
- Inventory-based host configuration
- Dynamic configuration using Jinja2
- Automated website deployment
- Conditional handlers
- Nginx configuration validation
- HTTP health verification
- Idempotent execution

## Project Structure

```text
ansible-nginx-web-deployment/
├── ansible.cfg
├── inventory.ini
├── playbook.yml
├── README.md
├── templates/
│   └── nginx.conf.j2
└── website/
    ├── index.html
    └── styles.css
```

## Deployment Architecture

Ansible Control Node
→ YAML Playbook
→ Nginx Installation
→ Website Deployment
→ Configuration Management
→ Application Health Verification

## Prerequisites

- Ubuntu Linux
- Ansible
- Python 3
- Sudo privileges
- Available port 9090

The current inventory uses a local connection.
The sudo executable path should match the target environment.

## Execution Steps

### Clone the repository

```bash
git clone https://github.com/shrutipandey25/ansible-nginx-web-deployment.git
cd ansible-nginx-web-deployment
```

### Verify inventory

```bash
ansible-inventory --graph
```

### Test connectivity

```bash
ansible all -m ping
```

### Validate playbook syntax

```bash
ansible-playbook playbook.yml --syntax-check
```

### Deploy application

```bash
ansible-playbook playbook.yml -K
```

### Access application

http://localhost:9090

## Testing Results

| Test | Result |
|------|--------|
| Inventory verification | Passed |
| Ansible connectivity | Passed |
| Nginx installation | Passed |
| Website deployment | Passed |
| HTTP health check | Passed |
| Application content verification | Passed |
| Idempotency test | Passed |

## Idempotency Verification

Repeated execution produced the following results:

```text
ok=11
changed=0
unreachable=0
failed=0
```

This confirms that repeated execution maintained the
desired configuration without unnecessary changes.

## Future Enhancements

- Remote server deployment using SSH
- Jenkins CI/CD integration
- Infrastructure provisioning using Terraform
- Azure cloud deployment

## Conclusion

The project demonstrates repeatable application deployment,
configuration management and automated validation using
Ansible.