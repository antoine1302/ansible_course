# Readability cheat sheet and resources

Keep this table next to your editor: on the left what to avoid, on the right what to write instead.

| Avoid | Write instead |
| --- | --- |
| `- apt: name=nginx state=present` | One argument per line, with a task `name:` |
| `apt:`, `copy:` (short names) | `ansible.builtin.apt:`, `ansible.builtin.copy:` |
| `shell: systemctl restart nginx` | `ansible.builtin.service` with `state: restarted`, or a handler |
| `command:` with no condition | `creates`, `removes` or `changed_when` |
| `mode: 0644` | `mode: "0644"` (quoted string) |
| `yes` / `no` | `true` / `false` |
| `ignore_errors: true` | `failed_when` with an explicit condition |
| Variable `port` | Variable `nginx_port` |
| A 300-line playbook | Roles, imported from a short `site.yml` |
| Values hard-coded in tasks | `defaults` plus `group_vars` / `host_vars` |
| Plaintext password | Vault, plus `no_log: true` |
| Many tags on every task | One tag per role, or none |
| A comment saying what a task does | A clear task name, and comments only for the why |

**Commands worth knowing by heart**

- `ansible-inventory --graph` shows the group tree, and `--host <name>` the merged variables of one host.
- `ansible-playbook site.yml --check --diff` previews changes.
- `ansible-playbook site.yml --list-tasks` lists what would run.
- `ansible-doc <module>` prints a module's documentation offline.
- `ansible-config dump --only-changed` shows which settings you changed.

**Resources**

- [Ansible documentation](https://docs.ansible.com/), the reference for every module and setting
- [ansible-lint](https://ansible.readthedocs.io/projects/lint/), the rules and profiles
- [Molecule](https://ansible.readthedocs.io/projects/molecule/), role testing
- [Ansible Galaxy](https://galaxy.ansible.com/), roles and collections
