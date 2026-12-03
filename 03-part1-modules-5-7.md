# Part 1, Beginner: modules 5 to 7

## Module 5. Variables and facts

Variables remove repeated values and let the same playbook serve different hosts. Facts are variables that Ansible gathers about each target (OS, IP addresses, memory) at the start of a play.

```yaml
- name: Configure the web server
  hosts: webservers
  become: true
  vars:
    nginx_port: 8080
    nginx_server_name: "{{ inventory_hostname }}.lab.test"

  tasks:
    - name: Show the target operating system
      ansible.builtin.debug:
        msg: "{{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"
```

Two rules keep variables readable. Name them by what they hold, with a prefix for the thing they configure (`nginx_port`). And when a value starts a line, quote the whole expression, because YAML would otherwise read `{{` as the start of a mapping.

**Exercise.** Print `ansible_facts` for one host with `ansible web-01 -m ansible.builtin.setup`. Pick three facts and use them in a `debug` task.

**Readability check.** Can you tell from its name which role or service a variable belongs to?

## Module 6. Conditionals and loops

`when` runs a task only if a condition is true, and `loop` repeats a task for each item of a list. Both read naturally when the condition and the list are named.

```yaml
- name: Install the base packages
  ansible.builtin.apt:
    name: "{{ item }}"
    state: present
  loop:
    - curl
    - git
    - htop

- name: Install the firewall on Ubuntu only
  ansible.builtin.apt:
    name: ufw
    state: present
  when: ansible_facts['distribution'] == "Ubuntu"
```

Many modules accept a list directly, which is shorter and faster than a loop. The first task above is better written as one call:

```yaml
- name: Install the base packages
  ansible.builtin.apt:
    name:
      - curl
      - git
      - htop
    state: present
```

**Exercise.** Create three users from a list of dictionaries (`name`, `shell`), then add a task that runs only on hosts with more than 2 GB of memory.

**Readability check.** Is each `when` short enough to read in one glance? If not, move it into a named variable. Did you avoid a loop where the module takes a list?

## Module 7. Templates and handlers

A template is a configuration file with Jinja2 placeholders. A handler is a task that runs only when another task reports a change, and only once at the end of the play, which makes it ideal for restarts.

```jinja
# templates/site.conf.j2
server {
    listen {{ nginx_port }};
    server_name {{ nginx_server_name }};
    root /var/www/html;
}
```

```yaml
  tasks:
    - name: Deploy the site configuration
      ansible.builtin.template:
        src: site.conf.j2
        dest: /etc/nginx/conf.d/site.conf
        mode: "0644"
      notify: Reload nginx

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

Keep logic out of templates: compute values in variables, and let the template only insert them.

**Exercise.** Deploy the template above, change `nginx_port`, and run the playbook again. Confirm that nginx reloads only when the file changed.

**Readability check.** Does every `notify` match a handler name exactly? Is each template free of complex conditions?
