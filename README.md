# Ansible Course: Beginner to Intermediate, Focused on Readability

## About this course

This course takes you from zero to writing maintainable Ansible in 14 modules and one capstone project, about 30 hours in total. Every module is judged by one question: can a colleague read this in six months and understand it without asking you?

**Who it is for.** Beginners who have never run Ansible, and people who use it but whose playbooks have grown messy. Part 1 (modules 1 to 7) is the beginner level, Part 2 (modules 8 to 14) the intermediate level.

**Prerequisites.** Comfortable with a Linux shell and SSH, and able to read YAML. No programming experience is needed.

**Lab setup.** One control node (any Linux machine with ansible-core 2.15 or newer) and two or three Ubuntu 24.04 targets reachable over SSH with key authentication. Your libvirt lab VMs work, or three throwaway containers or VMs. Destroying and recreating the targets must be cheap, because you will do it often.

**How each module is built.** A short concept, a small example you can run, an exercise, and a "readability check": two or three questions to ask of your own code before moving on.

| # | Level | Module | Time | File |
| --- | --- | --- | --- | --- |
| 1 | Beginner | What Ansible is, install, first connection | 1 h | 02-part1-modules-1-4.md |
| 2 | Beginner | Inventory | 1 h | 02-part1-modules-1-4.md |
| 3 | Beginner | Ad-hoc commands and your first playbook | 1.5 h | 02-part1-modules-1-4.md |
| 4 | Beginner | Modules and idempotence | 2 h | 02-part1-modules-1-4.md |
| 5 | Beginner | Variables and facts | 2 h | 03-part1-modules-5-7.md |
| 6 | Beginner | Conditionals and loops | 1.5 h | 03-part1-modules-5-7.md |
| 7 | Beginner | Templates and handlers | 2 h | 03-part1-modules-5-7.md |
| 8 | Intermediate | Roles | 3 h | 04-part2-modules-8-10.md |
| 9 | Intermediate | group_vars, host_vars and precedence | 2 h | 04-part2-modules-8-10.md |
| 10 | Intermediate | Ansible Vault | 1.5 h | 04-part2-modules-8-10.md |
| 11 | Intermediate | Error handling and blocks | 2 h | 05-part2-modules-11-14.md |
| 12 | Intermediate | Collections and Galaxy | 1.5 h | 05-part2-modules-11-14.md |
| 13 | Intermediate | Check mode, linting and testing | 2.5 h | 05-part2-modules-11-14.md |
| 14 | Intermediate | Project structure and performance | 2 h | 05-part2-modules-11-14.md |
| Capstone | Intermediate | Build a small platform end to end | 4 h | 06-capstone.md |

Read the files in order. Start with `01-readability-principles.md`, and keep `07-cheat-sheet.md` open while you work.
