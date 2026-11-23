**English** | [Nederlands](README.nl.md)

# Kubernetes on Raspberry Pi 4 with kubeadm and Ansible

Ansible playbooks that turn a set of Raspberry Pi 4 boards (4–8 GB RAM, booting from a USB SSD) into a bare-metal Kubernetes cluster, in **one unattended run**, reboots included:

- **kubeadm** cluster with one control-plane node and any number of worker nodes
- **CRI-O** as container runtime
- **Canal** (Calico + Flannel) as network plugin (CNI)
- **MetalLB** (L2 mode), so `LoadBalancer` services get an IP address from your local network
- **Longhorn** distributed block storage on the SSDs of the nodes

Target OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. Bookworm (Debian 12) still works.

## Versions

All versions are pinned in [`group_vars/all.yml`](group_vars/all.yml), so every install gives the same result.

| Component | Version | Source |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.36 | pkgs.k8s.io |
| CRI-O | v1.36 (must match Kubernetes) | download.opensuse.org `isv:cri-o` |
| Canal (Calico) | v3.32.4 | github.com/projectcalico/calico |
| MetalLB | v0.16.2 | github.com/metallb/metallb |
| Longhorn + longhornctl | v1.12.2 | github.com/longhorn/longhorn |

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

The control-plane taint is removed, so the control-plane node also runs workloads.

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
├── site.yml                          Main playbook: the whole installation
├── poweroff.yml                      Power off all nodes (workers first)
├── ansible.cfg                       Ansible settings (no default inventory, on purpose)
├── requirements.yml                  Required Ansible collections
├── inventory/
│   └── example.yml                   Example inventory: copy it and fill it in
├── group_vars/
│   └── all.yml                       Shared defaults: versions, pod network, paths
├── handlers/
│   └── main.yml                      "Reboot node" handler
├── tasks/                            Building blocks imported by site.yml
│   ├── check-settings.yml            Stops early when the inventory is incomplete
│   ├── update-hosts-file.yml         Adds all nodes to /etc/hosts (from the inventory)
│   ├── update-os.yml                 OS upgrade, packages for Longhorn, LED/alias extras
│   ├── enable-cgroup-memory.yml      Memory cgroup in /boot/firmware/cmdline.txt
│   ├── disable-swap.yml              Disables swap for good (rpi-swap / dphys-swapfile)
│   ├── enable-kernel-modules.yml     overlay, br_netfilter and sysctl settings
│   ├── install-kubeadm-tools.yml     kubeadm, kubelet, kubectl
│   ├── install-cri-crio.yml          CRI-O container runtime
│   ├── verify-node.yml               After the reboot: swap off, memory cgroup, CRI-O
│   ├── init-control-plane.yml        kubeadm init + kubectl access for the admin user
│   ├── install-canal-cni.yml         Canal CNI
│   ├── create-join-command.yml       Join command for the workers (kept in memory only)
│   ├── join-worker-node.yml          Joins a worker to the cluster
│   ├── wait-for-nodes.yml            Waits until all nodes are Ready
│   ├── install-metallb-loadbalancer.yml
│   └── install-longhorn-storage.yml  Preflight check (longhornctl) + Longhorn
├── templates/
│   └── metallb-config.yaml.j2        MetalLB address pool (filled from the inventory)
└── files/
    ├── bash_aliases                  Shell aliases for the admin user
    └── longhorn-ui-svc.yaml          LoadBalancer service for the Longhorn UI
```

## What happens in one run

`site.yml` has five plays:

1. **Check** (all nodes): inventory complete, host name matches the inventory, 64-bit Raspberry Pi OS.
2. **Prepare** (all nodes): `/etc/hosts`, OS upgrade, memory cgroup, swap off, kernel modules, kubeadm tools, CRI-O. Then **reboot**, but only when a change needs it, and a check that the node is ready.
3. **Create the cluster** (control plane): `kubeadm init`, kubectl access, Canal, join command.
4. **Join** (workers): `kubeadm join`.
5. **Add-ons** (control plane): wait for all nodes, MetalLB, Longhorn. At the end the address of the Longhorn UI is shown.

The playbook waits for components with `kubectl wait` / `rollout status` instead of fixed pauses. Running it again is safe: steps that are already done are skipped.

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

Everything in `inventory/` except `example.yml` is ignored by git, so your user name, host names and IP addresses stay on your own computer.

**Required:**

| Setting | What to fill in |
|---|---|
| host names under `k8s_control_plane` and `k8s_workers` | The host names you set in Raspberry Pi Imager. Exactly **one** control-plane node. |
| `ansible_host` per node | The fixed IP address of the node. |
| `ansible_user` | The user you created in Raspberry Pi Imager. |
| `metallb_ip_range` | Free addresses for LoadBalancer services, for example `192.168.100.200-192.168.100.250`. Same network as the nodes, **outside the DHCP range** of your router, without the router or the nodes. For a second cluster on the same network, use a different range. |

**Optional** (with their default):

| Setting | Default | Meaning |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | User that gets kubectl access (`~/.kube/config`) |
| `control_plane_ip` | address of the default route | Address the API server listens on |
| `control_plane_schedulable` | `true` | Also run normal workloads on the control-plane node |
| `node_bash_aliases` | `true` | Install `files/bash_aliases` for the admin user |
| `node_led_heartbeat_on_login` | `true` | Blink the red power LED while the admin user is logged in; LED off at boot |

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

Power off the whole cluster:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| `Check that the host name of the node matches the inventory` fails | The inventory name must be the host name of the node. Change the inventory, or the host name of the node. |
| `Check the required inventory settings` fails | `ansible_user` or `metallb_ip_range` is missing in your inventory. |
| `Check that swap is off` fails | On Trixie `/etc/rpi/swap.conf.d/90-disable-swap.conf` must exist. Check with `swapon --show` and run the playbook again. |
| `Join the cluster` fails, output is censored | The join command contains a secret token and is hidden. Run again with `-e show_secrets=true` to see the error. |
| A service stays `<pending>` for an external IP | MetalLB has no free address: check `metallb_ip_range` and `kubectl -n metallb-system get ipaddresspool`. |
| Longhorn preflight reports errors | Read the output of the task; usually `open-iscsi` / `iscsid` is missing on a node. Warnings are shown but do not stop the run. |
| USB SSD disconnects | Use the official power supply, or an adapter with its own power. |

## Changing versions

Change the versions in `group_vars/all.yml`. Keep `k8s_version` and `crio_version` at the same minor version and check the compatibility notes of Calico, MetalLB and Longhorn for the Kubernetes version. The playbook installs a new cluster; upgrading an existing cluster is a separate procedure (`kubeadm upgrade`) and is not covered.

## Roadmap

- [ ] Replace the `kubectl` commands with the `kubernetes.core` collection (Python Kubernetes client)
- [ ] Turn the task files into roles
- [x] Remove unnecessary steps and fixed waiting times
- [x] Check whether parts of the installation have already been done (a second run skips them)
