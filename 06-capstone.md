# Capstone project

Build a small platform on three Ubuntu VMs from an empty folder, using everything above. Plan for about 4 hours.

**The target.** A web server running nginx behind HTTPS with a self-signed certificate, a PostgreSQL database that accepts connections only from the web server, and a monitoring agent (`node_exporter`) on both. One command builds the platform from fresh VMs, and a second run changes nothing.

**Constraints that train readability**

- Three roles (`nginx`, `postgresql`, `node_exporter`), each with `defaults/main.yml` and prefixed variables.
- A `site.yml` shorter than 40 lines that reads like a table of contents.
- Environment values only in `inventory/group_vars` and `host_vars`; the database password in Vault.
- A `requirements.yml`, a `.ansible-lint` file and a `Makefile` with the targets `lint`, `check` and `apply`.
- A `README.md` of at most one page: how to run it, and where each setting lives.

**Self-assessment.** Tick each line only when it is true for your project.

- [ ] `ansible-lint` passes with the `production` profile and no skipped rules
- [ ] Every play and task has a name that describes the resulting state
- [ ] Every module uses its full name (`ansible.builtin.*`)
- [ ] No `shell` task where a module exists, and each `command` declares `changed_when`
- [ ] A second run reports `changed=0`
- [ ] `--check --diff` runs without errors
- [ ] No plaintext secret in the repository, and `no_log: true` on tasks that use one
- [ ] Each variable is defined in exactly one place
- [ ] A colleague can answer "what does this project do?" from `site.yml` alone
