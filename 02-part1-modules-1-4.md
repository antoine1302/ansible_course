# Part 1, Beginner: modules 1 to 4

## Module 1. What Ansible is, install, first connection

Ansible is an agentless automation tool: the control node connects to targets over SSH, runs small programs called modules, and removes them afterwards. You describe the state you want in YAML, and Ansible works out what has to change.

```bash
python3 -m pip install --user ansible-core   # or your distribution's package
ansible --version
```

**Exercise.** Create a project folder with an `ansible.cfg` that points at your inventory, then check the connection.

```ini
# ansible.cfg
[defaults]
inventory = inventory.ini
```

**Readability check.** Is there one `ansible.cfg` at the project root, so that anyone can run commands from that folder without extra flags?

## Module 2. Inventory

The inventory lists the machines and groups them by role. Use group names that describe a function (`webservers`, `databases`), not a location or a person.

```ini
[webservers]
web-01 ansible_host=192.168.100.20
web-02 ansible_host=192.168.100.21

[databases]
db-01 ansible_host=192.168.100.30

[all:vars]
ansible_user=ubuntu
```

**Exercise.** Describe your lab in an inventory with two groups. Run `ansible-inventory --graph` and check that the tree matches what you intended.

**Readability check.** Could a new colleague guess a host's job from the group it belongs to?

## Module 3. Ad-hoc commands and your first playbook

An ad-hoc command runs one module once, which is good for quick checks. A playbook is a file that lists plays, and each play maps a group of hosts to a list of tasks.

```bash
ansible all -m ansible.builtin.ping
ansible webservers -m ansible.builtin.command -a "uptime"
```

```yaml
# site.yml
- name: Prepare the web servers
  hosts: webservers
  become: true

  tasks:
    - name: Install the time synchronization service
      ansible.builtin.apt:
        name: chrony
        state: present
        update_cache: true
```

**Exercise.** Run it with `ansible-playbook site.yml`. Read the output: which tasks are `ok`, which `changed`? Run it a second time.

**Readability check.** Reading only the `name:` lines, can you tell what the playbook does?

## Module 4. Modules and idempotence

A module is a unit of work with a clear purpose: `apt`, `copy`, `user`, `service`, `file`, `lineinfile`. A good module is idempotent: running it twice leaves the system as it was after the first run. That is why the second run above reports no changes.

This is why a module beats a shell line. `ansible.builtin.user` checks whether the account exists, while `useradd` simply fails the second time.

```yaml
- name: Create the deploy user
  ansible.builtin.user:
    name: deploy
    shell: /bin/bash
    groups: sudo
    append: true
```

When no module fits, `command` and `shell` are the last resort. Then you must say when the task needs to run:

```yaml
- name: Initialize the database schema
  ansible.builtin.command: /opt/app/bin/init-db
  args:
    creates: /opt/app/.db-initialized
```

**Exercise.** Write tasks to create a user, create a directory, and put a file inside it. Run the playbook twice and confirm that the second run changes nothing.

**Readability check.** Does any task use `shell` where a module exists? Does every `command` have a `creates`, `removes` or `changed_when`?
