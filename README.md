# agent-vm

Creates Incus VMs in which coding agents (Claude Code, opencode, Codex) can work
without access to your own machine.

Each VM has one user without root rights, SSH access by key, optional rootless
Docker and automatic OS updates.

## Requirements

On the machine with Incus:

- Incus is set up, and your user can create VMs (`incus launch images:debian/13 test --vm`)
- Ansible: `pipx install --include-deps ansible`
  (with only `ansible-core`: `ansible-galaxy collection install -r requirements.yml`)

## Usage

1. Copy the examples. Git ignores the copies, so your VMs stay out of the
   repository:

   ```
   cp inventory.ini.example inventory.ini
   cp host_vars/agent1.yml.example host_vars/agent1.yml
   ```

2. List your VMs in `inventory.ini`.
3. Set the options of each VM in `host_vars/<name>.yml`. All options and their
   defaults are in `group_vars/agent_vms.yml`.
4. Create them:

   ```
   ansible-playbook deploy.yml                 # all VMs
   ansible-playbook deploy.yml --limit agent1  # one VM
   ```

Run it again after changing an option. Turning Docker off or removing an agent
from the list does not uninstall it.

The playbook ends with the commands and links to access the VM. Show them again,
e.g. if the IP address has changed, with `ansible-playbook info.yml`.

| Option | Meaning |
|---|---|
| `vm_name` | Name of the Incus instance and hostname |
| `vm_user` | User the agents run as |
| `vm_user_ssh_keys` | Public keys that may log in as this user |
| `vm_docker_rootless` | Rootless Docker for the user |
| `vm_agents` | List of `claudecode`, `opencode`, `codex` |
| `vm_extra_packages` | Additional packages to install |
| `vm_unattended_upgrades` | Install updates automatically (default: `true`) |
| `vm_upgrade_reboot_time` | When to reboot if an update needs it: a time like `"04:00"`, `instant`, or `false` for never (default) |
| `vm_image`, `vm_cpus`, `vm_memory`, `vm_disk` | Only used when the VM is created |

## Access

| | |
|---|---|
| Root | `incus shell agent1` (there is no SSH login for root) |
| User | `ssh agent@<ip>` |
| Files in a file manager | `sftp://agent@<ip>/home/agent` |
| Files as a directory | `sshfs agent@<ip>: ~/agent1`, unmount with `fusermount3 -u ~/agent1` |

Log in to the agents once in the VM, e.g. by starting `claude`.

The VM is only reachable from the Incus host. From another machine, use the host
as a jump host: `ssh -J <incus host> agent@<ip>`.

## VS Code

VS Code runs on your machine, the files, terminals and Claude Code in the VM.

1. Install the extension *Remote - SSH* (`ms-vscode-remote.remote-ssh`).
2. Add to your `settings.json`, so that Claude Code is installed in every VM:

   ```json
   "remote.SSH.defaultExtensions": ["anthropic.claude-code"]
   ```

3. Open a directory of the VM:
   `code --remote ssh-remote+agent@<ip> /home/agent/project`

## Updates

| | Updated by |
|---|---|
| OS, Docker, Claude Code | unattended-upgrades, daily |
| opencode | you: `opencode upgrade` |
| Codex | you: `codex update` |

With `vm_unattended_upgrades: false`, unattended-upgrades is not installed. Then
update the VM yourself in the root shell: `apt update && apt upgrade`

A reboot ends all running agent sessions. Containers with a restart policy start
again.

## Snapshots

Create a snapshot of a VM, e.g. before a risky change:

```
incus snapshot create agent1 before-change
```

How to list, restore, schedule and delete snapshots is described in the
[Incus documentation](https://linuxcontainers.org/incus/docs/main/howto/instances_backup/#use-snapshots-for-instance-backup).

If Incus reports that the project does not allow snapshots, an Incus admin has to
allow them: `incus project set <project> restricted.snapshots=allow`

## Delete a VM

`incus delete --force agent1` deletes the VM **with all files in it**.

## What the VM does not protect

- An agent can use everything you put into the VM: tokens, SSH keys, repositories.
- The VM has full network access, including the Incus host and your local network.
