**English** | [Nederlands](README.nl.md)

# Kubernetes on Raspberry Pi 4 with kubeadm and Ansible

Ansible roles and playbooks that turn a set of Raspberry Pi 4 boards (4–8 GB RAM, booting from a USB SSD) into a bare-metal Kubernetes cluster, in **one unattended run**, reboots included:

- **kubeadm** cluster with one control-plane node and any number of worker nodes
- **CRI-O** as container runtime
- **Canal** (Calico + Flannel) as network plugin (CNI)
- **MetalLB** (L2 mode), so `LoadBalancer` services get an IP address from your local network
- **Longhorn** distributed block storage on the SSDs of the nodes

A second playbook, `update.yml`, keeps the OS of a running cluster up to date, one node at a time.

Target OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. Bookworm (Debian 12) still works.

## Versions

All versions are pinned in the role defaults, so every install gives the same result. You can override them in your inventory.

| Component | Version | Variable (file) |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.36 | `k8s_version` (`roles/k8s/defaults/main.yml`) |
| CRI-O (same minor version as Kubernetes) | v1.36 | `k8s_crio_version` (`roles/k8s/defaults/main.yml`) |
| Canal (from the Calico release) | v3.32.4 | `canal_version` (`roles/canal/defaults/main.yml`) |
| MetalLB | v0.16.2 | `metallb_version` (`roles/metallb/defaults/main.yml`) |
| Longhorn + longhornctl | v1.12.2 | `longhorn_version` (`roles/longhorn/defaults/main.yml`) |
| Ansible collections | community.general 14.x, ansible.posix 2.x | `requirements.yml` |

## Architecture

```
   Your computer (Ansible) ──SSH──┐
                                  │
                Home network (example 192.168.100.0/24)
  ──────────┬────────────────┬────────────────┬────────────────┬──────────
            │                │                │                │
   ┌────────┴──────┐ ┌───────┴───────┐ ┌──────┴────────┐ ┌─────┴─────────┐
   │ k8s-ctl       │ │ k8s-node-01   │ │ k8s-node-02   │ │ k8s-node-03   │
   │ control plane │ │ worker        │ │ worker        │ │ worker        │
   │ + workloads   │ │               │ │               │ │               │
   │ USB SSD       │ │ USB SSD       │ │ USB SSD       │ │ USB SSD       │
   └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘

   Pod network (Canal): 10.244.0.0/16 (internal)
   MetalLB pool:        metallb_ip_range, e.g. 192.168.100.200-250 (reachable from your network)
   Longhorn:            replicated volumes on the SSDs of all nodes
```

The control-plane taint is removed, so the control-plane node also runs workloads (switch this off with `control_plane_schedulable: false`).

## Hardware

Per node:

| Part | Notes |
|---|---|
| Raspberry Pi 4 Model B, 4 GB or 8 GB | 8 GB recommended for the control plane |
| SSD (SATA or NVMe) | 120 GB or more; holds the OS and the Longhorn data |
| USB 3 to SATA/NVMe adapter board or enclosure | Use one with a UASP-capable chipset that works on the Pi (ASMedia/JMicron are common choices) |
| Official Raspberry Pi 4 power supply (5.1 V, 3 A) | An SSD draws extra power; weak supplies cause undervoltage and USB disconnects |
| Ethernet cable + switch port | Wired networking is strongly recommended for a cluster |
| Cooling (heat sink or fan case) | Kubernetes keeps the CPU busy |

**Connections:**

1. Connect the SSD adapter to one of the **blue USB 3 ports** (the black ports are USB 2 and much slower).
2. Connect the Pi to your switch/router with an ethernet cable.
3. Connect the power supply last.

No SD card is needed: the Pi 4 boots from USB. If a Pi does not boot from the SSD, update its bootloader once with an SD card (Raspberry Pi Imager → *Misc utility images* → *Bootloader* → *USB Boot*).

## Repository layout

```
.
├── site.yml                  Install the cluster (the whole installation)
├── update.yml                Rolling OS update of a running cluster, one node at a time
├── poweroff.yml              Power off all nodes (workers first)
├── ansible.cfg               Ansible settings (no default inventory, on purpose)
├── requirements.yml          Required Ansible collections (pinned)
├── inventory/
│   └── example.yml           Example inventory: copy it and fill it in
└── roles/
    ├── k8s/                  Shared defaults (versions, admin user, paths) and checks
    │   ├── defaults/main.yml
    │   └── tasks/            check.yml (inventory checks), wait_for_nodes.yml
    ├── node/                 Prepare a node
    │   ├── defaults/main.yml extras switches, package repositories
    │   ├── handlers/main.yml "Reboot node"
    │   ├── files/bash_aliases
    │   └── tasks/            hosts_file, os, extras, cgroup_memory, swap, kernel_modules,
    │                         kubeadm_tools, crio, verify, rolling_update (for update.yml)
    ├── control_plane/        kubeadm init, kubectl access for the admin user
    ├── canal/                Canal CNI
    ├── worker/               Join the workers (token only when needed)
    ├── metallb/              MetalLB + address pool (templates/metallb-config.yaml.j2)
    └── longhorn/             longhornctl preflight check + Longhorn + UI service
```

Every role except `k8s` depends on `k8s` (`meta/main.yml`), so the shared defaults are available everywhere. Variables start with the name of their role, for example `metallb_ip_range` or `node_bash_aliases`.

## What happens in one run of site.yml

1. **Check** (all nodes): inventory complete, Kubernetes and CRI-O versions match, host name matches the inventory, 64-bit Raspberry Pi OS.
2. **Prepare** (all nodes, role `node`): `/etc/hosts`, OS upgrade, memory cgroup, swap off, kernel modules, kubeadm tools, CRI-O. Then a **reboot** when a change needs it, and a check that the node is ready (swap off, memory cgroup, CRI-O running).
3. **Create the cluster** (control plane, roles `control_plane` and `canal`): `kubeadm init`, kubectl access, Canal.
4. **Join** (workers, role `worker`): a join token is created only when a worker still has to join.
5. **Add-ons** (control plane, roles `metallb` and `longhorn`): wait for all nodes, MetalLB, Longhorn. At the end the address of the Longhorn UI is shown.

The playbook waits for components with `kubectl wait` / `rollout status` instead of fixed pauses.

**Running site.yml again is safe.** Steps that are already done are skipped. Nodes that already run in the cluster are **not** upgraded and **not** rebooted: rebooting all nodes at the same time would take the cluster down. Use `update.yml` for that (step 6). A new node that you add to the inventory is installed and joined.

## Step 1 – Prepare the SSDs

For every node:

1. Connect the SSD to your computer and open **Raspberry Pi Imager**.
2. Choose *Raspberry Pi 4* → *Raspberry Pi OS (other)* → **Raspberry Pi OS Lite (64-bit)**, and the SSD as storage.
3. In the OS customisation settings, set:
   - a unique **hostname**: exactly the name you will use in the inventory (for example `k8s-ctl`, `k8s-node-01`, ...)
   - a user name and password: the **same user on every node**
   - **SSH** with your public key
4. Write the image, put the SSD on the Pi and boot it.
5. Give every node a **fixed IP address**, preferably with a DHCP reservation in your router.

Check from your computer that you can log in without a password: `ssh <user>@<ip-address>`.

## Step 2 – Install Ansible on your computer

```bash
# macOS (Homebrew) – or: pipx install --include-deps ansible
brew install ansible
ansible-galaxy collection install -r requirements.yml
```

## Step 3 – Fill in your inventory

```bash
cp inventory/example.yml inventory/<cluster>.yml      # for example inventory/red.yml
```

Everything in `inventory/` except `example.yml` is ignored by git, so your user name, host names and IP addresses stay on your own computer. Use one inventory file per cluster.

**Required:**

| Setting | What to fill in |
|---|---|
| host names under `k8s_control_plane` and `k8s_workers` | The host names you set in Raspberry Pi Imager. Exactly **one** control-plane node. The group names themselves are fixed. |
| `ansible_host` per node | The fixed IP address of the node. |
| `ansible_user` | The user you created in Raspberry Pi Imager. |
| `metallb_ip_range` | Free addresses for LoadBalancer services, for example `192.168.100.200-192.168.100.250`. Same network as the nodes, **outside the DHCP range** of your router, without the router or the nodes. A second cluster on the same network needs a different range. |

**Optional** (with their default):

| Setting | Default | Meaning |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | User that gets kubectl access (`~/.kube/config`) |
| `control_plane_ip` | address of the default route | Address the API server listens on |
| `control_plane_schedulable` | `true` | Also run normal workloads on the control-plane node |
| `node_bash_aliases` | `false` | Install `roles/node/files/bash_aliases` for the admin user |
| `node_led_heartbeat_on_login` | `false` | Blink the red power LED while the admin user is logged in; LED off at boot |

Any other value from `roles/*/defaults/main.yml` can be overridden in the inventory as well, for example `k8s_version`. Inventory values always win over role defaults.

Check that Ansible reaches all nodes:

```bash
ansible -i inventory/<cluster>.yml k8s_cluster -m ping
```

## Step 4 – Deploy

```bash
ansible-playbook -i inventory/<cluster>.yml site.yml
```

That is all: the run takes a while (OS upgrade, reboot, image downloads) and needs no input. If your user needs a password for `sudo`, add `-K`.

There is no default inventory on purpose: you always choose the cluster with `-i`, so you cannot install on the production cluster by accident.

## Step 5 – Use the cluster

Log in to the control-plane node as the admin user; kubectl is ready to use:

```bash
kubectl get nodes -o wide
kubectl -n longhorn-system get svc longhorn-loadbalancer   # address of the Longhorn UI
```

To use kubectl on your own computer, copy `~/.kube/config` from the control-plane node to `~/.kube/config` on your computer.

## Step 6 – Keep the OS up to date

```bash
ansible-playbook -i inventory/<cluster>.yml update.yml
```

`update.yml` handles **one node at a time**, the workers first and the control plane last. For every node with updates it:

1. drains the node (its pods move to the other nodes),
2. upgrades all packages,
3. reboots,
4. waits until the node is `Ready`,
5. uncordons it (pods are allowed on it again).

Nodes without updates are skipped. The run stops at the first node that fails, so at most one node is out of service. The Kubernetes packages (kubelet, kubeadm, kubectl) are on hold and are not upgraded: upgrading Kubernetes itself is a separate procedure (`kubeadm upgrade`) and is not covered.

Power off the whole cluster:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| `Check that the host name of the node matches the inventory` fails | The inventory name must be the host name of the node. Change the inventory, or the host name of the node. |
| `Check the required inventory settings` fails | `ansible_user` or `metallb_ip_range` is missing in your inventory. |
| `Check that the Kubernetes and CRI-O versions match` fails | Give `k8s_version` and `k8s_crio_version` the same minor version, for example both `v1.36`. |
| `Check that swap is off` fails | On Trixie `/etc/rpi/swap.conf.d/90-disable-swap.conf` must exist. Check with `swapon --show` and run the playbook again. |
| `Stop when the cluster does not exist yet` fails | You ran the workers only (`--limit`). Run `site.yml` for the whole cluster first. |
| `Join the cluster` fails, output is censored | The join command contains a secret token and is hidden. Run again with `-e show_secrets=true` to see the error. |
| A service stays `<pending>` for an external IP | MetalLB has no free address: check `metallb_ip_range` and `kubectl -n metallb-system get ipaddresspool`. |
| `Stop when the preflight check found errors` | Read the `error:` lists in the output of the preflight check; usually a package or `iscsid` is missing on a node. Warnings (`warn:`) are shown but do not stop the run. |
| `update.yml` stops at `Drain the node` | A pod cannot be moved, often because of a PodDisruptionBudget or a Longhorn volume with its last replica on this node. The node stays cordoned: fix the cause and run `update.yml` again, or `kubectl uncordon <node>`. |
| USB SSD disconnects | Use the official power supply, or an adapter with its own power. |

## Changing versions

Override the versions in your inventory, or change them in the role defaults (see the table at the top). Keep `k8s_version` and `k8s_crio_version` at the same minor version (the playbook checks this) and check the compatibility notes of Calico, MetalLB and Longhorn for the Kubernetes version. `site.yml` installs a new cluster; upgrading Kubernetes on an existing cluster (`kubeadm upgrade`) is not covered.

## Roadmap

- [ ] Replace the `kubectl` commands with the `kubernetes.core` collection (Python Kubernetes client)
- [ ] Playbook for upgrading Kubernetes itself (`kubeadm upgrade`)
- [x] Roles with defaults that can be overridden in the inventory
- [x] Rolling OS updates (`update.yml`)
- [x] Remove unnecessary steps and fixed waiting times
- [x] Skip parts of the installation that have already been done

## License

[MIT](LICENSE)
