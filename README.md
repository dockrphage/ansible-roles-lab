Nanoguide #56


Interview Question: How can you leverage roles in Ansible to modularize and share automation tasks across projects?
-- For those of us not patient enough to watch videos and read docs

## Hands-on Lab: Leveraging Ansible Roles for Modular Automation

### Prerequisites
- **Ansible Controller**: Your laptop (Ansible installed)
- **Target VMs**: 
  - Node1: `192.168.56.11`
  - Node2: `192.168.56.12`
- SSH access configured from controller to both VMs

```
# To configure ssh access
ssh-keygen -t ed25519 -C "ansible-controller"  # Generate SSH Keys on your Laptop

ssh-copy-id vagrant@192.168.56.11   # Copy the Keys to the Nodes
ssh-copy-id vagrant@192.168.56.12   # Copy the Keys to the Nodes

# If copy key fails, check if Password Authentication disabled in VMs, enable it

# Loginto and run in both VMs and repeat ssh-copy-id
sudo sed -i 's/PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf  
echo "vagrant:Passwd123" | sudo chpasswd
sudo systemctl restart ssh
```

### Lab Architecture

```
~/ansible-roles-lab/
├── ansible.cfg
├── inventory
├── playbooks/
│   ├── site.yml
│   ├── webservers.yml
│   └── databases.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   ├── database/
│   └── monitoring/
└── group_vars/
    ├── all.yml
    ├── webservers.yml
    └── databases.yml
```

---

## Step 1: Setup Initial Directory Structure

```bash
# Create lab directory
mkdir -p ~/ansible-roles-lab/{playbooks,roles,group_vars}
cd ~/ansible-roles-lab

# Create inventory file
cat > inventory << 'EOF'
[webservers]
192.168.56.11

[databases]
192.168.56.12

[all:vars]
ansible_user=your_ssh_user  # Replace with your actual SSH user
ansible_become=yes
ansible_become_method=sudo
EOF

# Create ansible.cfg
# Replace callback settings with the built‑in default ansible.builtin.default callback 
# which now supports YAML output via result_format=yaml:
cat > ansible.cfg << 'EOF'
[defaults]
inventory = ./inventory
roles_path = ./roles
host_key_checking = False
stdout_callback = default
result_format = yaml
EOF
```

---

## Step 2: Create Your First Role - `common`

This role handles tasks common to all systems.

```bash
# Create role structure
mkdir -p roles/common/{tasks,handlers,templates,files,vars,defaults,meta}

# Main tasks file
cat > roles/common/tasks/main.yml << 'EOF'
---
- name: Update apt cache
  apt:
    update_cache: yes
    cache_valid_time: 3600
  when: ansible_facts['os_family'] == "Debian"

- name: Install common packages
  package:
    name: "{{ common_packages }}"
    state: present

- name: Create common directory structure
  file:
    path: "{{ item }}"
    state: directory
    mode: '0755'
  loop:
    - /opt/scripts
    - /var/log/ansible-managed

- name: Set timezone
  timezone:
    name: "{{ timezone }}"
  notify: restart cron

- name: Create common user
  user:
    name: "{{ common_user }}"
    state: present
    groups: sudo
    shell: /bin/bash
EOF

# Default variables
cat > roles/common/defaults/main.yml << 'EOF'
---
common_packages:
  - curl
  - wget
  - vim
  - htop
  - git
  - tree

timezone: UTC
common_user: deployer
EOF

# Handlers
cat > roles/common/handlers/main.yml << 'EOF'
---
- name: restart cron
  systemd:
    name: cron
    state: restarted
EOF
```

---

## Step 3: Create `webserver` Role

```bash
mkdir -p roles/webserver/{tasks,handlers,templates,vars,defaults,meta}

# Main tasks
cat > roles/webserver/tasks/main.yml << 'EOF'
---
- name: Install Nginx
  package:
    name: nginx
    state: present

- name: Create website directory
  file:
    path: /var/www/{{ website_name }}
    state: directory
    owner: www-data
    group: www-data
    mode: '0755'

- name: Copy website template
  template:
    src: index.html.j2
    dest: /var/www/{{ website_name }}/index.html
    owner: www-data
    group: www-data
    mode: '0644'

- name: Configure Nginx site
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/sites-available/{{ website_name }}
  notify: restart nginx

- name: Enable site
  file:
    src: /etc/nginx/sites-available/{{ website_name }}
    dest: /etc/nginx/sites-enabled/{{ website_name }}
    state: link
  notify: restart nginx

- name: Ensure Nginx is running
  service:
    name: nginx
    state: started
    enabled: yes

- name: Configure firewall
  ufw:
    rule: allow
    port: '{{ nginx_port }}'
    proto: tcp
  when: ansible_facts['os_family'] == "Debian"
EOF

# Templates
cat > roles/webserver/templates/index.html.j2 << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <title>{{ website_name }}</title>
</head>
<body>
    <h1>Welcome to {{ website_name }}</h1>
    <p>Managed by Ansible Role</p>
    <p>Server: {{ ansible_hostname }}</p>
    <p>Deployed: {{ ansible_date_time.iso8601 }}</p>
</body>
</html>
EOF

cat > roles/webserver/templates/nginx.conf.j2 << 'EOF'
server {
    listen {{ nginx_port }};
    server_name {{ ansible_default_ipv4.address }};
    
    root /var/www/{{ website_name }};
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

# Defaults
cat > roles/webserver/defaults/main.yml << 'EOF'
---
nginx_port: 8080
website_name: mywebsite
EOF

# Handlers
cat > roles/webserver/handlers/main.yml << 'EOF'
---
- name: restart nginx
  systemd:
    name: nginx
    state: restarted
EOF
```

---

## Step 4: Create `database` Role

```bash
mkdir -p roles/database/{tasks,templates,vars,defaults}

cat > roles/database/tasks/main.yml << 'EOF'
---
- name: Install PostgreSQL
  package:
    name:
      - postgresql
      - postgresql-contrib
      - python3-psycopg2
    state: present

- name: Ensure PostgreSQL is running
  service:
    name: postgresql
    state: started
    enabled: yes

- name: Create application database
  postgresql_db:
    name: "{{ db_name }}"
    state: present
  become_user: postgres

- name: Create database user
  postgresql_user:
    name: "{{ db_user }}"
    password: "{{ db_password }}"
    db: "{{ db_name }}"
    priv: ALL
    state: present
  become_user: postgres

- name: Configure PostgreSQL to listen on all interfaces
  lineinfile:
    path: /etc/postgresql/*/main/postgresql.conf
    regexp: "^listen_addresses"
    line: "listen_addresses = '*'"
  notify: restart postgresql

- name: Configure client authentication
  copy:
    dest: /etc/postgresql/*/main/pg_hba.conf
    content: |
      local   all             all                                     peer
      host    all             all             127.0.0.1/32            md5
      host    {{ db_name }}   {{ db_user }}    0.0.0.0/0               md5
    owner: postgres
    group: postgres
    mode: '0640'
  notify: restart postgresql
EOF

cat > roles/database/defaults/main.yml << 'EOF'
---
db_name: myapp_db
db_user: myapp_user
db_password: SecurePass123
EOF

cat > roles/database/handlers/main.yml << 'EOF'
---
- name: restart postgresql
  systemd:
    name: postgresql
    state: restarted
EOF
```

---

## Step 5: Create Playbooks That Use Roles

### Simple Playbook Using Single Role

```bash
cat > playbooks/webservers.yml << 'EOF'
---
- name: Configure Web Servers
  hosts: webservers
  roles:
    - common
    - webserver
  vars:
    website_name: "ansible-demo-site"
    nginx_port: 8080
EOF
```

### Complex Playbook with Role Dependencies

```bash
cat > playbooks/site.yml << 'EOF'
---
- name: Full Infrastructure Setup
  hosts: all
  roles:
    - common
  vars:
    timezone: America/New_York
    common_user: ansible-admin

- name: Web Server Configuration
  hosts: webservers
  roles:
    - webserver
  vars:
    website_name: "production-site"
    nginx_port: 80

- name: Database Server Configuration
  hosts: databases
  roles:
    - database
  vars:
    db_name: "production_db"
    db_user: "prod_user"
    db_password: "{{ vault_db_password }}"  # Can use Ansible Vault
EOF
```

---

## Step 6: Using Roles from Ansible Galaxy

```bash
# Install a community role
ansible-galaxy role install geerlingguy.nodejs

# Create playbook using installed role
cat > playbooks/nodejs_app.yml << 'EOF'
---
- name: Setup Node.js Application
  hosts: webservers
  roles:
    - common
    - geerlingguy.nodejs
    - webserver
  vars:
    nodejs_version: "14.x"
    nodejs_npm_packages:
      - name: pm2
      - name: http-server
EOF
```

---

## Step 7: Share Role via Ansible Galaxy

```bash
# Initialize role for sharing
cd roles
ansible-galaxy role init shared_nginx --init-path .

# Edit metadata
cat > shared_nginx/meta/main.yml << 'EOF'
---
galaxy_info:
  author: your_name
  description: Production-ready Nginx role
  company: Your Company
  license: MIT
  min_ansible_version: 2.9
  platforms:
    - name: Ubuntu
      versions:
        - focal
        - bionic
    - name: Debian
      versions:
        - buster
        - stretch
  galaxy_tags:
    - web
    - nginx
    - reverse_proxy

dependencies: []
EOF

# Package and share
tar -czf shared_nginx.tar.gz shared_nginx/

# Upload to Galaxy (requires galaxy token)
# ansible-galaxy role import --token YOUR_TOKEN your_username shared_nginx
```

---

## Step 8: Testing Your Setup

```bash
# Test connectivity
ansible all -m ping

# Run playbooks
cd ~/ansible-roles-lab

# Dry run first
ansible-playbook playbooks/webservers.yml --check

# Apply configuration
ansible-playbook playbooks/webservers.yml

# Verify deployment
curl http://192.168.56.11:8080
```

---

## Step 9: Role Dependencies Example

```bash
# Create role with dependencies
mkdir -p roles/complete_stack/meta

cat > roles/complete_stack/meta/main.yml << 'EOF'
---
dependencies:
  - role: common
  - role: webserver
  - role: database
    vars:
      db_name: "stack_db"
      db_user: "stack_user"
      db_password: "stack_pass"
EOF

# Use it in a playbook
cat > playbooks/stack.yml << 'EOF'
---
- name: Deploy Complete Stack
  hosts: all
  roles:
    - complete_stack
  vars:
    website_name: "full-stack-app"
    nginx_port: 8080
EOF
```

---

## Step 10: Role Reusability Across Projects

```bash
# Project A
mkdir -p ~/project-a/roles
cd ~/project-a
ln -s ~/ansible-roles-lab/roles/common roles/common
ln -s ~/ansible-roles-lab/roles/webserver roles/webserver

# Project B
mkdir -p ~/project-b/roles
cd ~/project-b
ln -s ~/ansible-roles-lab/roles/common roles/common
ln -s ~/ansible-roles-lab/roles/database roles/database

# Or use requirements file
cat > requirements.yml << 'EOF'
---
- src: file:///home/your_user/ansible-roles-lab/roles/common
  version: master
  name: common

- src: https://github.com/your_company/ansible-webserver-role.git
  version: v1.2.0
  name: webserver
EOF

# Install roles from requirements
ansible-galaxy role install -r requirements.yml -p ./roles
```

---

## Key Takeaways

1. **Modularity**: Each role encapsulates specific functionality (webserver, database, common)
2. **Reusability**: Roles can be symlinked or installed via Galaxy across projects
3. **Shareability**: Package and share via Ansible Galaxy or Git
4. **Dependencies**: Roles can depend on other roles automatically
5. **Parameterization**: Use `defaults/` and `vars/` for flexible configuration
6. **Testing**: Apply to different nodes with different variables

## Clean Up

```bash
# Remove test configurations
ansible webservers -m shell -a "rm -rf /var/www/*"
ansible databases -m shell -a "sudo -u postgres psql -c 'DROP DATABASE myapp_db;'"
```

This lab demonstrates how to build, use, and share Ansible roles effectively across projects, answering the interview question through practical implementation.
