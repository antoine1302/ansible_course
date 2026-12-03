# Part 2, Intermediate: modules 11 to 14

## Module 11. Error handling and blocks

By default a failed task stops the play for that host. A `block` groups tasks so you can attach shared settings (`when`, `become`, `tags`) once, and handle failure with `rescue` and `always`.

```yaml
- name: Upgrade the application with a rollback
  block:
    - name: Deploy the new release
      ansible.builtin.unarchive:
        src: app-2.0.3.tar.gz
        dest: /opt/app

    - name: Check that the application answers
      ansible.builtin.uri:
        url: http://localhost:8080/health
        status_code: 200
  rescue:
    - name: Restore the previous release
      ansible.builtin.command: /opt/app/bin/rollback
  always:
    - name: Record the deployment attempt
      ansible.builtin.lineinfile:
        path: /var/log/deploy.log
        line: "{{ ansible_date_time.iso8601 }} deploy attempted"
        create: true
```

For commands, say explicitly what counts as a change or a failure, instead of using `ignore_errors`:

```yaml
- name: Check whether the database is initialized
  ansible.builtin.command: /opt/app/bin/db-status
  register: db_status
  changed_when: false
  failed_when: db_status.rc not in [0, 3]
```

**Exercise.** Write a block that deploys a file, checks it, and restores a backup when the check fails. Break the check on purpose to see `rescue` run.

**Readability check.** Is `ignore_errors: true` absent, or justified by a comment? Does every `command` task declare `changed_when`?

## Module 12. Collections and Galaxy

Since Ansible 2.10, most modules live in collections, which are versioned bundles of modules, roles and plugins. Core modules ship in `ansible.builtin`; the rest are installed from Galaxy, and the full name always starts with the collection (`community.general.ufw`, `kubernetes.core.helm`).

Pin what the project needs in one file, so that the project installs the same versions everywhere:

```yaml
# requirements.yml
collections:
  - name: community.general
    version: ">=9.0.0,<10.0.0"
  - name: kubernetes.core
    version: ">=5.0.0"
```

```bash
ansible-galaxy collection install -r requirements.yml
ansible-doc community.general.ufw     # documentation from the terminal
```

**Exercise.** Install a collection, find a module in it with `ansible-doc -l | grep ufw`, and use that module to open port 80.

**Readability check.** Does `requirements.yml` list every non-builtin collection the project uses?

## Module 13. Check mode, linting and testing

Three safety nets keep a growing codebase readable and safe to change:

1. **Check mode and diff.** `ansible-playbook site.yml --check --diff` shows what would change without changing it.
2. **Linting.** `yamllint` checks YAML style; `ansible-lint` checks Ansible practices (missing names, `shell` instead of a module, short module names, unquoted modes).
3. **Role tests.** Molecule creates a throwaway container or VM, applies the role, runs it a second time to verify idempotence, and runs your assertions.

```bash
yamllint .
ansible-lint
ansible-playbook site.yml --check --diff
```

Put the lint commands in your `Makefile` or CI pipeline so that style is enforced automatically, not by remembering it. A minimal `.ansible-lint` file at the project root can set the profile (start with `production`).

**Exercise.** Run `ansible-lint` on your project and fix every finding. Then run the playbook twice and check that the second run reports `changed=0`.

**Readability check.** Does the lint pass with no skipped rules, or is each skip explained in a comment?

## Module 14. Project structure and performance

A layout that every colleague can predict is worth more than a clever one:

```text
lab/
├── ansible.cfg
├── requirements.yml
├── site.yml                  # entry point: imports the playbooks below
├── playbooks/
│   ├── webservers.yml
│   └── databases.yml
├── inventory/
│   ├── hosts.ini
│   ├── group_vars/
│   └── host_vars/
└── roles/
```

Use `import_playbook` in `site.yml` to compose playbooks, and **tags sparingly** (one tag per role is usually enough). Prefer `import_tasks` and `import_role` (static, resolved at parse time) over `include_*` (dynamic) unless you need a loop or a runtime condition.

For speed, the useful settings are few: `forks` (parallel hosts), SSH pipelining, and fact caching or `gather_facts: false` on plays that do not use facts.

```ini
[defaults]
forks = 10
gathering = smart

[ssh_connection]
pipelining = true
```

**Exercise.** Restructure your project into the layout above, run `ansible-playbook site.yml --list-tasks`, and measure a full run with `time`.

**Readability check.** Can someone find where a given setting lives within one minute, by following the folder names alone?
