# Readability principles

Readable Ansible comes down to ten habits, introduced one by one in the modules and summarized in the cheat sheet. Here is the same task written badly, then well.

```yaml
# Hard to read
- hosts: all
  tasks:
  - apt: name=nginx state=present update_cache=yes
  - shell: systemctl enable nginx && systemctl start nginx
  - copy: src=a.conf dest=/etc/nginx/conf.d/a.conf
```

```yaml
# Easy to read
- name: Install and configure the web server
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Enable and start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy the site configuration
      ansible.builtin.copy:
        src: site.conf
        dest: /etc/nginx/conf.d/site.conf
        mode: "0644"
      notify: Reload nginx
```

**The ten habits**

1. **Name every play and task** with a sentence that says what the system looks like afterwards ("Install nginx"), not how it gets there.
2. **Use the full module name** (`ansible.builtin.apt`, not `apt`). It removes ambiguity and shows where each module comes from.
3. **Write arguments in YAML**, one per line, never the compact `key=value` form.
4. **Prefer a dedicated module to `shell` or `command`.** Modules say what they do and are idempotent; shell lines have to be decoded.
5. **Declare the desired state** (`state: present`, `state: started`) rather than scripting steps.
6. **Quote file modes and ambiguous strings** (`"0644"`, `"yes"`) and use `true` / `false` for booleans.
7. **Name variables for what they hold**, with a role prefix (`nginx_worker_processes`, not `workers`).
8. **Keep plays short**: if a playbook passes about 100 lines, split it into roles or imports.
9. **Comment the why, never the what.** The task name already says what it does.
10. **Let tools enforce the style**: `yamllint` and `ansible-lint` run on every change (module 13).

**Formatting conventions used in this course.** Two-space indentation, list items indented under their key, one blank line between tasks, and lowercase `snake_case` for variables and file names.
