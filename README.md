# Ansible LAMP Stack (Rocky / RHEL)

This repository provisions a basic LAMP stack using Ansible:
- Apache (httpd)
- MariaDB
- PHP (PHP-FPM)
- firewalld

## Supported OS
- Rocky Linux 8 / 9
- RHEL 8 / 9
- AlmaLinux 8 / 9

## Project Structure
```bash
ansible-lamp-stack/
├── inventory/
│ └── hosts
├── playbook.yml
├── roles/
│ ├── apache/
│ │ ├── tasks/main.yml
│ │ └── handlers/main.yml
│ ├── mariadb/
│ │ ├── tasks/main.yml
│ │ └── handlers/main.yml
│ ├── php/
│ │ └── tasks/main.yml
│ └── firewall/
│ └── tasks/main.yml
├── group_vars/
│ └── all.yml
├── .gitattributes
└── README.md
```

Preconditions:
```bash
dnf install -y ansible
```
##STEPS

STEP 1 — Create base project directory
```bash
mkdir -p ansible-lamp-stack
cd ansible-lamp-stack
```

STEP 2 — Create directory structure
```bash
mkdir -p inventory group_vars roles/{apache,mariadb,php,firewall}/{tasks,handlers}
```
STEP 3 — Create files
```bash
touch inventory/hosts
touch group_vars/all.yml
touch playbook.yml
touch README.md
touch .gitattributes
touch roles/apache/tasks/main.yml
touch roles/apache/handlers/main.yml
touch roles/mariadb/tasks/main.yml
touch roles/mariadb/handlers/main.yml
touch roles/php/tasks/main.yml
touch roles/firewall/tasks/main.yml
```
Verify:
```bash
tree
```

STEP 4 — Inventory(inventory/hosts)
```bash
[remote_servers]
192.168.1.240 ansible_user=devopsadmin ansible_become=true

[local_server]
localhost ansible_connection=local ansible_become=true
```

STEP 5 — Variables(group_vars/all.yml)
```bash
# MariaDB
mariadb_root_password: "ChangeThisStrongPassword"

# Apache
apache_packages:
  - httpd
apache_service: httpd

# PHP
php_packages:
  - php
  - php-fpm
  - php-mysqlnd
  - php-cli
  - php-common
php_fpm_service: php-fpm

# Firewall
firewall_services:
  - http
  - https
```

Note: Store secrets in Vault later

STEP 6 — Apache role(roles/apache/tasks/main.yml)
```bash
- name: Install Apache
  yum:
    name: "{{ apache_packages }}"
    state: present

- name: Start and enable Apache
  service:
    name: "{{ apache_service }}"
    state: started
    enabled: true
```
Note: Handlers intentionally empty for now.

STEP 7 — PHP role(roles/php/tasks/main.yml)
```bash
- name: Install PHP packages
  yum:
    name: "{{ php_packages }}"
    state: present

- name: Start and enable PHP-FPM
  service:
    name: "{{ php_fpm_service }}"
    state: started
    enabled: true
```
Note: Apache ↔ PHP socket tuning intentionally excluded for simplicity.

STEP 8 — MariaDB role(roles/mariadb/tasks/main.yml)
```bash
- name: Install MariaDB
  yum:
    name:
      - mariadb-server
      - python3-PyMySQL
    state: present

- name: Start and enable MariaDB
  service:
    name: mariadb
    state: started
    enabled: true

- name: Set MariaDB root password (socket auth)
  mysql_user:
    name: root
    host: localhost
    password: "{{ mariadb_root_password }}"
    login_unix_socket: /var/lib/mysql/mysql.sock
    state: present

- name: Remove anonymous users
  mysql_user:
    name: ''
    host_all: true
    login_user: root
    login_password: "{{ mariadb_root_password }}"
    state: absent

- name: Remove test database
  mysql_db:
    name: test
    login_user: root
    login_password: "{{ mariadb_root_password }}"
    state: absent
```
correctness notes:
python3-PyMySQL required
Uses socket auth first, then password auth
Works on Rocky/RHEL defaults

STEP 9 — Firewall role(roles/firewall/tasks/main.yml)
```bash
- name: Install firewalld
  yum:
    name: firewalld
    state: present

- name: Start and enable firewalld
  service:
    name: firewalld
    state: started
    enabled: true

- name: Allow HTTP/HTTPS
  firewalld:
    service: "{{ item }}"
    state: enabled
    permanent: true
    immediate: true
  loop: "{{ firewall_services }}"
```
STEP 10 — Playbook (playbook.yml)
```bash
- name: Deploy LAMP Stack
  hosts: lamp
  become: true

  roles:
    - apache
    - php
    - mariadb
    - firewall
```

STEP 11 — Run the playbook
```bash
ansible-playbook -i inventory/hosts playbook.yml
```

STEP 14 — Validate manually
```bash
systemctl status httpd
systemctl status php-fpm
systemctl status mariadb
firewall-cmd --list-services
php -v
mysql -u root -p
```


