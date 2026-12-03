# Part 2, Intermediate: modules 8 to 10

## Module 8. Roles

A role packages everything needed for one job (tasks, handlers, templates, default values) in a fixed folder layout. The playbook then shrinks to a list of roles, which is the biggest single gain in readability.

```text
roles/nginx/
├── defaults/main.yml     # values users may override
├── handlers/main.yml
├── tasks/main.yml
├── templates/site.conf.j2
└── meta/main.yml
```

```yaml
# roles/nginx/defaults/main.yml
nginx_port: 80
nginx_server_name: "{{ inventory_hostname }}"
```

```yaml
# site.yml
- name: Configure the web servers
  hosts: webservers
  become: true
  roles:
    - role: nginx
      vars:
        nginx_port: 8080
```

Good roles do one thing, prefix every variable with the role name, and put every overridable value in `defaults/main.yml` with a short comment. Split a long `tasks/main.yml` into files (`install.yml`, `configure.yml`) and include them from `main.yml`.

**Exercise.** Turn your module 7 playbook into an `nginx` role, then reuse it with a different port on a second host.

**Readability check.** Can you read `site.yml` alone and understand the whole architecture? Does each role fit in one sentence?

## Module 9. group_vars, host_vars and precedence

Values that depend on the environment belong in files next to the inventory, not inside the playbook or the role.

```text
inventory/
├── hosts.ini
├── group_vars/
│   ├── all.yml
│   └── webservers.yml
└── host_vars/
    └── web-01.yml
```

When the same variable is defined in several places, the most specific place wins. This simplified order, from weakest to strongest, covers most real cases:

| Order | Where the variable is defined |
| --- | --- |
| 1 (weakest) | Role `defaults/main.yml` |
| 2 | Inventory `group_vars/all` |
| 3 | Inventory `group_vars/<group>` |
| 4 | Inventory `host_vars/<host>` |
| 5 | Play `vars:` |
| 6 | Role `vars/main.yml` and task `vars:` |
| 7 (strongest) | Command line `-e` (extra vars) |

To stay sane, define each variable in one place only. Use `defaults` for defaults, `group_vars` and `host_vars` for differences, and avoid `vars/main.yml` in roles, because it is hard to override.

**Exercise.** Define `nginx_port` in `defaults`, override it in `group_vars/webservers.yml`, then override it for one host. Print its value with `debug` each time.

**Readability check.** For any variable, can you answer "where is it set?" in under a minute? Run `ansible-inventory --host web-01` to see the merged result.

## Module 10. Ansible Vault

Vault encrypts secrets (passwords, tokens, keys) so that they can live in the repository. Never commit a plaintext secret, and never print one in a task without `no_log: true`.

```bash
ansible-vault create inventory/group_vars/all/vault.yml
ansible-playbook site.yml --ask-vault-pass
```

A readable convention keeps the encrypted file small and gives each secret a plain name:

```yaml
# group_vars/all/vars.yml        (plain text, reviewable)
db_password: "{{ vault_db_password }}"

# group_vars/all/vault.yml       (encrypted)
vault_db_password: s3cret
```

Reviewers then see which variables exist and where the secret comes from, while the value stays hidden. Add `no_log: true` to any task that handles the secret.

**Exercise.** Create a vault file with one secret, reference it from a plain variable, and use it to set a user's password with the `password_hash` filter.

**Readability check.** Can you list every secret variable without decrypting anything? Does each task that touches a secret use `no_log: true`?
