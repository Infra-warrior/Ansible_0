# Ansible_0 — Automation & Infrastructure-as-Code Lab

A structured collection of Ansible study notes, chapter exercises, Jinja2 templates, and hands-on playbooks built on a multi-node RHEL 9 / Rocky Linux 9 virtualization lab.

---

## Repository Structure

```text
Ansible_0/
├── README.md                          # Project overview and usage guide
├── .gitignore                         # Excludes logs, navigator artifacts, secrets, and local archives
├── ansible.cfg                        # Project-level Ansible configuration (sanitized)
├── ansible-navigator.yml              # Ansible Navigator runtime configuration
├── docs/                              # Core notes and chapter-based study material
│   ├── 00-introduction.md
│   ├── 01-installation.md
│   ├── 02-foundations.md
│   ├── 03-base-components.md
│   ├── 04-use-cases.md
│   └── chapters/
│       ├── 01-what-is-ansible/
│       ├── 02-chapter002/
│       ├── 03-chapter003/
│       ├── 04-chapter004/
│       ├── 05-chapter005/
│       └── 06-chapter006/
├── inventories/                       # Lab host inventories (e.g., hosts.ini)
├── playbooks/                         # Numbered, topic-based Ansible playbooks
├── tasks/                             # Reusable task files for import/include
├── templates/                         # Jinja2 templates (motd.j2, hosts.j2)
├── files/                             # Static configuration and sample files
└── vars/                              # External variable files (pkg_cfg.yml, users_vars.yml)


## Lab Environment & Prerequisites
Control Node: RHEL 9 / Rocky Linux 9 / Ubuntu with ansible-core and ansible-navigator

Managed Nodes: server_a, server_b, server_c (configured via SSH key-based authentication and passwordless or prompted sudo)

Configuration: Update inventories/hosts.ini with your own lab hostnames or IP addresses before running playbooks.

## Quick Start
Validate inventory connectivity:

Bash
ansible all -m ping
Run a syntax check before executing a playbook:

Bash
ansible-playbook --syntax-check playbooks/03-app-configuration.yml
Execute a playbook (with ansible-playbook or ansible-navigator):

Bash
ansible-playbook playbooks/03-app-configuration.yml --ask-become-pass
# or
ansible-navigator run playbooks/03-app-configuration.yml -m stdout
