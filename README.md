# syskit 

Personal Ansible repo for cleaning up and standardizing my homelab servers. 

Just a central place to manage packages, users, services, and my telemetry stack (`prometheus`, `loki`, `alloy`) across nodes.

---

## Layout

```text
syskit/
....
├── playbooks/
│   ├── install-package.yml
│   └── test.yml
└── roles/
    ├── package/        # Base OS packages
    ├── repository/     # Apt/yum repo setup
    ├── service/        # Systemd service states
    ├── prometheus/     # Metrics server + systemd unit
    ├── loki/           # Log aggregation
    └── alloy/          # In Progress
```

---

## Commands

```bash
# Quick Command
ansible all -m ping

# Unit Check
ansible-playbook playbooks/install-package.yml -i inventory/config.ini -i inventory/group --start-at-task="prometheus : Render Prometheus service from template"

---

## Todo 
* [ ] Setup secrets injection
* [ ] Setup Alloy and test on Alma servers
* [ ] SSH & firewall hardening role
