**English** | [Nederlands](README.nl.md)

# Kubernetes on Raspberry Pi 4 with kubeadm and Ansible

Ansible roles and playbooks that turn a set of Raspberry Pi 4 boards (4–8 GB RAM, booting from a USB SSD) into a bare-metal Kubernetes cluster, in **one unattended run**, reboots included:

- **kubeadm** cluster with one control-plane node and any number of worker nodes
- **CRI-O** as container runtime
- **Canal** (Calico + Flannel) as network plugin (CNI)
- **MetalLB** (L2 mode), so `LoadBalancer` services get an IP address from your local network
- **Longhorn** distributed block storage on the SSDs of the nodes

Two separate playbooks maintain a running cluster, one node at a time:

- `update.yml`: OS updates (drain, upgrade, reboot, uncordon)
- `upgrade-kubernetes.yml`: upgrade Kubernetes and CRI-O with `kubeadm upgrade`

Optional, also separate: `argocd.yml` installs **Argo CD** (GitOps) on a running cluster (step 8). `cluster-ca.yml` and `sealed-secrets-key.yml` prepare the keys that must never be in Git (steps 9 and 10).

Target OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. The control-plane node must run Trixie; worker nodes can still run Bookworm (Debian 12).

## Versions

All versions are pinned in the role defaults, so every install gives the same result. You can override them in your inventory.

| Component | Version | Variable (file) |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.37 | `k8s_version` (`roles/k8s/defaults/main.yml`) |
| CRI-O (same minor version as Kubernetes) | v1.37 | `k8s_crio_version` (`roles/k8s/defaults/main.yml`) |
| Canal (from the Calico release) | v3.32.4 | `canal_version` (`roles/canal/defaults/main.yml`) |
| MetalLB | v0.16.2 | `metallb_version` (`roles/metallb/defaults/main.yml`) |
| Longhorn + longhornctl | v1.12.2 | `longhorn_version` (`roles/longhorn/defaults/main.yml`) |
| Argo CD (`argocd.yml` only) | v3.6.4 | `argocd_version` (`roles/argocd/defaults/main.yml`) |
| Ansible collections | community.general 14.x, ansible.posix 2.x, kubernetes.core 6.x, community.crypto 3.x | `requirements.yml` |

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
├── upgrade-kubernetes.yml    Upgrade Kubernetes and CRI-O with kubeadm, one node at a time
├── poweroff.yml              Power off all nodes (workers first)
├── argocd.yml                Install Argo CD on a running cluster (optional, step 8)
├── cluster-ca.yml            Root CA for cert-manager (optional, step 9)
├── sealed-secrets-key.yml    Key for Sealed Secrets, one per cluster (optional, step 10)
├── ansible.cfg               Ansible settings (no default inventory, on purpose)
├── requirements.yml          Required Ansible collections (pinned)
├── LICENSE                   MIT license
├── inventory/
│   └── example.yml           Example inventory: copy it and fill it in
└── roles/
    ├── k8s/                  Shared defaults (versions, admin user, paths) and checks
    │   ├── defaults/main.yml
    │   └── tasks/            check.yml (inventory checks), wait_for_nodes.yml,
    │                         drain_node, uncordon_node, wait_node_ready (shared steps)
    ├── node/                 Prepare a node
    │   ├── defaults/main.yml extras switches, package repositories
    │   ├── handlers/main.yml "Reboot node"
    │   ├── files/bash_aliases
    │   └── tasks/            hosts_file, os, extras, cgroup_memory, swap, kernel_modules,
    │                         repositories, kubeadm_tools, crio, verify,
    │                         rolling_update (for update.yml)
    ├── control_plane/        kubeadm init, kubectl access for the admin user
    ├── canal/                Canal CNI
    ├── worker/               Join the workers (token only when needed)
    ├── metallb/              MetalLB + address pool (templates/metallb-config.yaml.j2)
    ├── longhorn/             longhornctl preflight check + Longhorn + UI service
    ├── argocd/               Argo CD + web UI service on a fixed address, with tests
    ├── cluster_ca/           Root CA on your computer + secret for cert-manager
    ├── sealed_secrets/       Sealed Secrets key on your computer + secret for the controller
    └── k8s_upgrade/          kubeadm upgrade (for upgrade-kubernetes.yml)
```

Every role except `k8s` depends on `k8s` (`meta/main.yml`), so the shared defaults are available everywhere. Variables start with the name of their role, for example `metallb_ip_range` or `node_bash_aliases`.

**How Ansible talks to the cluster:** Kubernetes resources are managed with the [`kubernetes.core`](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/) collection (`k8s`, `k8s_info`, `k8s_drain`, `k8s_taint`), not with `kubectl` commands. These modules run on the control-plane node, with the Kubernetes Python client (`python3-kubernetes`) that the `control_plane` role installs. That package is new enough on Trixie only, hence the Trixie requirement for the control-plane node. Manifests are applied with server-side apply.

## What happens in one run of site.yml

1. **Check** (all nodes): inventory complete, API name set (new cluster), Kubernetes and CRI-O versions match, an installed Kubernetes has the version of `k8s_version`, host name matches the inventory, 64-bit Raspberry Pi OS (Trixie on the control plane).
2. **Prepare** (all nodes, role `node`): `/etc/hosts`, OS upgrade, memory cgroup, swap off, kernel modules, kubeadm tools, CRI-O. Then a **reboot** when a change needs it, and a check that the node is ready (swap off, memory cgroup, CRI-O running).
3. **Create the cluster** (control plane, roles `control_plane` and `canal`): `kubeadm init`, kubectl access, Canal.
4. **Join** (workers, role `worker`): a join token is created only when a worker still has to join.
5. **Add-ons** (control plane, roles `metallb` and `longhorn`): wait for all nodes, MetalLB, Longhorn. At the end the address of the Longhorn UI is shown.

The playbook waits until components are ready (`k8s_info` with `wait`) instead of using fixed pauses.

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

Check from your computer that you can log in without a password: `ssh <user>@<ip-address>`. Use the same IP address or host name that you will put in `ansible_host` (step 3): SSH then also stores the host key that Ansible needs.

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
| `ansible_host` per node | The fixed IP address of the node, or its host name (see below). |
| `ansible_user` | The user you created in Raspberry Pi Imager. |
| `metallb_ip_range` | Free addresses for LoadBalancer services, for example `192.168.100.200-192.168.100.250`. Same network as the nodes, **outside the DHCP range** of your router, without the router or the nodes. A second cluster on the same network needs a different range. |
| `k8s_control_plane_endpoint` | A DNS name of its own for the Kubernetes API, without a port, for example `k8s-api.home.arpa`. Only for a **new** cluster: kubeadm cannot add it later (see below). |

**Optional** (with their default):

| Setting | Default | Meaning |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | User that gets kubectl access (`~/.kube/config`) |
| `control_plane_ip` | address of the default route | Address the API server listens on |
| `control_plane_schedulable` | `true` | Also run normal workloads on the control-plane node |
| `node_bash_aliases` | `false` | Install `roles/node/files/bash_aliases` for the admin user |
| `node_led_heartbeat_on_login` | `false` | Blink the red power LED while the admin user is logged in; LED off at boot |

Any other value from `roles/*/defaults/main.yml` can be overridden in the inventory as well, for example `k8s_version`. Inventory values always win over role defaults.

### Name of the Kubernetes API

All nodes and kubeconfig files reach the API through `k8s_control_plane_endpoint` instead of the IP address of one node.
Without such a name you can never add a second control-plane node: you would have to reinstall the cluster.

- The nodes find the name in `/etc/hosts` (the playbook adds it), so the cluster does not depend on your DNS.
- Add the name to your DNS as well, with the IP address of the control-plane node, to use kubectl on your own computer.
- A cluster that was created without this name keeps working; `site.yml` only shows a warning when the setting differs.

### IP address or host name in `ansible_host`

`ansible_host` is the address Ansible connects to. Both forms work; choose one and use it consistently:

```yaml
k8s-ctl:
  ansible_host: 192.168.100.10   # IP address
k8s-ctl:
  ansible_host: k8s-ctl          # host name (or k8s-ctl.local)
```

| Form | Points to note |
|---|---|
| IP address | Works without DNS. The IP address must be in `~/.ssh/known_hosts` (see below). |
| Host name | Your computer must resolve the name (DNS, mDNS `.local` or `/etc/hosts`). Handy when you already log in with `ssh <user>@<host name>`: the host key is then already known. |

The roles do not use `ansible_host` as an IP address: they read the IP address of each node from the facts. So you can switch between the two forms at any time.

### SSH host keys

SSH stores the host key of a node per name **exactly as you typed it**: `ssh <user>@k8s-ctl` and `ssh <user>@192.168.100.10` are two different entries in `~/.ssh/known_hosts`. Ansible cannot answer the question *"Are you sure you want to continue connecting?"*, so a node whose `ansible_host` is not known yet fails with `Host key verification failed`. The same happens after you write a new image to a node: it then has a new host key.

Add the host keys once, with the same names or addresses as in `ansible_host`:

```bash
ssh-keygen -R <ansible_host>                         # only after a new image: remove the old key
ssh-keyscan -H <ansible_host> >> ~/.ssh/known_hosts  # add the current key
```

Or log in once with `ssh <user>@<ansible_host>` and answer `yes`.

Optional: accept unknown hosts automatically, but still refuse a **changed** key. Add this line to the `[ssh_connection]` section of `ansible.cfg`:

```ini
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=accept-new
```

Check that Ansible reaches all nodes:

```bash
ansible -i inventory/<cluster>.yml k8s_cluster -m ping
```

## Step 4 – Deploy

```bash
ansible-playbook -i inventory/<cluster>.yml site.yml
```

That is all: the run takes a while (OS upgrade, reboot, image downloads) and needs no input.

### Password for sudo

The playbooks run their tasks with `sudo` (`become: true`). If your user needs a password for `sudo`, the run stops at the first task with `Missing sudo password`. Check it with:

```bash
ssh <user>@<ansible_host> 'sudo -n true && echo "sudo without password: OK"'
```

Choose one of these options:

| Option | How | Points to note |
|---|---|---|
| Ask for the password | `ansible-playbook -i inventory/<cluster>.yml site.yml -K` | `-K` (capital K, `--ask-become-pass`) asks for the sudo password once. The user must have the same password on every node. Note: lowercase `-k` asks for the SSH password, not the sudo password. |
| sudo without a password | On every node, once: see the commands below | No password needed for any later run. Convenient for nodes that you write a new image to often. |
| Encrypted password | Put `ansible_become_password` in a file encrypted with `ansible-vault`, and run with `--ask-vault-pass` | Never put the password as plain text in the inventory. |

sudo without a password, per node:

```bash
echo '<user> ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/010-<user>-nopasswd
sudo chmod 0440 /etc/sudoers.d/010-<user>-nopasswd
sudo visudo -cf /etc/sudoers.d/010-<user>-nopasswd   # check the file: a broken file blocks sudo
```

There is no default inventory on purpose: you always choose the cluster with `-i`, so you cannot install on the production cluster by accident.

## Step 5 – Use the cluster

Log in to the control-plane node as the admin user; kubectl is ready to use:

```bash
kubectl get nodes -o wide
kubectl -n longhorn-system get svc longhorn-loadbalancer   # address of the Longhorn UI
```

To use kubectl on your own computer, copy `~/.kube/config` from the control-plane node to `~/.kube/config` on your computer. Your computer must be able to resolve `k8s_control_plane_endpoint` (step 3).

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

Nodes without updates are skipped. The run stops at the first node that fails, so at most one node is out of service. The Kubernetes and CRI-O packages (kubelet, kubeadm, kubectl, cri-o) are on hold and are not upgraded here: that is step 7.

## Step 7 – Upgrade Kubernetes

Upgrading Kubernetes is a separate playbook; `site.yml` never changes the version of a running cluster (it stops with a message when `k8s_version` differs from the installed version).

1. Check that the add-ons support the new Kubernetes version (Calico, MetalLB, Longhorn compatibility notes). Upgrade an add-on first when needed: change its version (for example `canal_version`) and run `site.yml`, which applies the new manifest. Read the upgrade notes of the add-on before you do.
2. Set `k8s_version` **and** `k8s_crio_version` to the **next** minor version, for example from `v1.36` to `v1.37`, in your inventory or in `roles/k8s/defaults/main.yml`.
3. Run:

   ```bash
   ansible-playbook -i inventory/<cluster>.yml upgrade-kubernetes.yml
   ```

What the playbook does:

| Phase | Node | Steps |
|---|---|---|
| Check | control plane | All nodes `Ready`; the target is the same or the next minor version; no node is more than one minor version behind. Nothing is changed yet. |
| Control plane | control plane | Switch the package repositories to the new version, upgrade kubeadm, `kubeadm upgrade plan`, `kubeadm upgrade apply`. Then drain, upgrade kubelet, kubectl and CRI-O, restart, wait until `Ready`, uncordon. |
| Workers | one at a time | Repositories, kubeadm, `kubeadm upgrade node`, then the same drain → upgrade → restart → `Ready` → uncordon steps. |
| Result | control plane | Shows the version of every node. |

Rules:

- **One minor version per run.** From v1.36 to v1.38 is two runs: first v1.37, then v1.38. This is a rule of Kubernetes itself.
- **Same minor version** (for example `v1.36` while the cluster runs v1.36.2): the newest patch release is installed.
- **Interrupted?** Fix the cause and run the playbook again: nodes that are already upgraded are skipped.
- After the upgrade, also keep the new versions in `roles/k8s/defaults/main.yml` (or your inventory), so `site.yml` installs the same version on new nodes.

Power off the whole cluster:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Step 8 – Argo CD (optional)

`argocd.yml` installs [Argo CD](https://argo-cd.readthedocs.io/) from the official manifest (non-HA). It is not part of `site.yml`: run it yourself on a running cluster.

1. Set `argocd_ip` in your inventory: a free address from `metallb_ip_range`.
2. Run:

   ```bash
   ansible-playbook -i inventory/<cluster>.yml argocd.yml
   ```

The playbook waits until all parts of Argo CD are ready, gives the web UI the fixed address `argocd_ip` (service `argocd-server-lb`), and tests it from your computer: `/healthz` answers and the admin login works.

- **Web UI:** `https://<argocd_ip>`, user `admin`. Argo CD uses its own self-signed certificate for now, so your browser shows a warning.
- **Password:** stored on your computer in `local/argocd-admin-<inventory name>.txt` (ignored by git). Change it after the first login; then delete the secret `argocd-initial-admin-secret` (`kubectl -n argocd delete secret argocd-initial-admin-secret`) and the local file.
- **Certificate:** with an `argocd-server-tls` secret (made by cert-manager via the GitOps repository), Argo CD uses that certificate. `argocd-server` reads it only at start; the playbook adds a Reloader annotation, so Reloader (GitOps repository) restarts it when the certificate is renewed.
- **Update:** change `argocd_version` and run `argocd.yml` again, after reading the [upgrade notes](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/).

### Connect a GitOps repository (optional)

Set `argocd_git_repo_url` (SSH URL) in your inventory and run `argocd.yml` again. The playbook then:

1. creates a read-only **deploy key** on your computer (`local/argocd-deploy-key-<inventory name>`, ignored by git),
2. shows the public key and waits until you add it in GitHub (repository → *Settings → Deploy keys*); only the first time,
3. gives the private key to Argo CD (secret `repo-gitops`),
4. creates the **root Application** (app-of-apps) that follows `clusters/<inventory name>/` in that repository, with automatic sync, prune and self-heal,
5. waits until the root Application and all its apps are *Synced* and *Healthy* (at most `argocd_git_timeout_minutes`, default 20).

The playbook also lets Argo CD wait for **sync waves**: the apps of the next wave are only created when the apps of the
previous wave are Healthy. An app that is not Healthy therefore holds back the later waves; the root Application keeps trying.

From then on you add or change apps with a commit in the GitOps repository. MetalLB and Longhorn stay in `site.yml`.

## Step 9 – Root CA for cert-manager (optional)

cert-manager, its ClusterIssuer and Traefik come from the GitOps repository via Argo CD. Only the **root CA**
stays with Ansible, because its private key must never be in Git. Run this **before** those apps arrive:

```bash
ansible-playbook -i inventory/<cluster>.yml cluster-ca.yml
```

- The first run creates the root CA on your computer in `local/ca/` (ignored by git). Later runs and other
  clusters reuse it. **Back up `local/ca/`**: it holds the private key.
- The CA is stored as secret `homelab-root-ca` in namespace `cert-manager`; the ClusterIssuer `homelab-ca`
  in the GitOps repository refers to it. The playbook tests that the secret matches your local CA.
- Trust the CA once on your Mac, then your browser trusts every cluster:

  ```bash
  sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain local/ca/ca.crt
  ```

## Step 10 – Key for Sealed Secrets (optional)

With [Sealed Secrets](https://github.com/bitnami/sealed-secrets) you store passwords **encrypted** in the GitOps
repository; only the controller in the cluster can decrypt them. The controller comes from the GitOps repository via
Argo CD, its key comes from Ansible. Run this **before** the controller arrives:

```bash
ansible-playbook -i inventory/<cluster>.yml sealed-secrets-key.yml
```

The first run creates two files for **this cluster** on your computer, in `local/sealed-secrets/` (ignored by git):

| File | What | Used to | In Git? |
|---|---|---|---|
| `<cluster>.key` | **Private key, secret** | Decrypt | Never |
| `<cluster>.crt` | Public certificate, not secret | Encrypt only | Yes: copy it to the GitOps repository as `cert-<cluster>.pem` (the playbook shows the command) |

Every cluster has its own pair. It has nothing to do with the root CA of step 9, which is for https.

- The key is stored in the cluster as secret `sealed-secrets-key-ansible` in namespace `sealed-secrets`.
- **Back up the `.key` file right away**, for example as an attachment in KeePassXC. Without it, all sealed secrets in
  Git are unreadable after a reinstall. The playbook never replaces a key: if the cluster has a key and your computer
  does not, it stops.

## Troubleshooting

| Problem | Cause and solution |
|---|---|
| `Host key verification failed` (ping or first task) | The host key of `ansible_host` is not in `~/.ssh/known_hosts`, or the node has a new key after a new image. Often you log in by host name, while the inventory uses the IP address (or the other way round). See *SSH host keys* in step 3. |
| `Missing sudo password` | Your user needs a password for `sudo`. Run with `-K`, or see *Password for sudo* in step 4. |
| `Check that the host name of the node matches the inventory` fails | The inventory name must be the host name of the node. Change the inventory, or the host name of the node. |
| `Check the required inventory settings` fails | `ansible_user` or `metallb_ip_range` is missing in your inventory. |
| `Check the DNS name of the Kubernetes API` fails | New cluster: set `k8s_control_plane_endpoint` in your inventory, a DNS name without a port that is not the name of a node (step 3). |
| `Check that the Kubernetes and CRI-O versions match` fails | Give `k8s_version` and `k8s_crio_version` the same minor version, for example both `v1.36`. |
| `Check that the installed Kubernetes version matches k8s_version` fails | `k8s_version` differs from the version that runs on the node. To change the version of a running cluster, use `upgrade-kubernetes.yml` (step 7). |
| `Check that the control-plane node runs Raspberry Pi OS 13 (Trixie) or newer` fails | The `kubernetes.core` modules need `python3-kubernetes` 24.2 or newer, which Bookworm does not have. Install Trixie on the control-plane node. |
| `Check that the target is the same or the next minor version` fails (upgrade) | Kubernetes can only be upgraded one minor version at a time. Set `k8s_version` and `k8s_crio_version` to the next minor version and run the playbook once per minor version. |
| `Check that swap is off` fails | On Trixie `/etc/rpi/swap.conf.d/90-disable-swap.conf` must exist. Check with `swapon --show` and run the playbook again. |
| `Stop when the cluster does not exist yet` fails | You ran the workers only (`--limit`). Run `site.yml` for the whole cluster first. |
| `Join the cluster` fails, output is censored | The join command contains a secret token and is hidden. Run again with `-e show_secrets=true` to see the error. |
| A service stays `<pending>` for an external IP | MetalLB has no free address: check `metallb_ip_range` and `kubectl -n metallb-system get ipaddresspool`. |
| `Stop when the preflight check found errors` | Read the `error:` lists in the output of the preflight check; usually a package or `iscsid` is missing on a node. Warnings (`warn:`) are shown but do not stop the run. The error `nfs is not loaded` is ignored when `nfs` is built into the kernel of every node (as on Raspberry Pi OS): it then never shows up in `lsmod`, but NFS works. |
| `update.yml` or `upgrade-kubernetes.yml` stops at the drain step | A pod cannot be moved, often because of a PodDisruptionBudget or a Longhorn volume with its last replica on this node. The node stays cordoned: fix the cause and run `update.yml` again, or `kubectl uncordon <node>`. |
| `Check the Argo CD settings` fails | Set `argocd_ip` in your inventory (step 8). |
| `Check that the stored admin password is still valid` fails | You changed the admin password, but the secret with the initial password still exists. Check that you can log in with your own password, delete `argocd-initial-admin-secret` and `local/argocd-admin-<inventory name>.txt` (step 8), and run `argocd.yml` again. |
| `Test: the root Application and all apps are Healthy` fails | The message lists the state of every app: look at the first one that is not Healthy. No apps at all: deploy key not added in GitHub, wrong `argocd_git_repo_url`, or the folder `clusters/<inventory name>/` is missing. |
| You pushed a fix in `clusters/<cluster>/`, but `root` stays on *Syncing* | It still waits for the app that is not Healthy, with the old commit. In the Argo CD web UI: open `root`, click the running sync (*Syncing*) at the top, then *Terminate*; the new commit is then picked up. |
| `Test: the web UI service has address ...` fails | `argocd_ip` is not in `metallb_ip_range`, or already used by another service. |
| `Check that the cluster does not have another key` fails | The key in `local/sealed-secrets/` is missing or differs from the one in the cluster. Restore `<cluster>.key` from your backup (step 10). |
| USB SSD disconnects | Use the official power supply, or an adapter with its own power. |

## Changing versions

Override the versions in your inventory, or change them in the role defaults (see the table at the top). Keep `k8s_version` and `k8s_crio_version` at the same minor version (the playbooks check this) and check the compatibility notes of Calico, MetalLB and Longhorn for the Kubernetes version.

- **New cluster:** `site.yml` installs the versions that are set.
- **Running cluster, Kubernetes and CRI-O:** `upgrade-kubernetes.yml` (step 7).
- **Running cluster, add-ons:** change the add-on version and run `site.yml`, after reading the upgrade notes of that add-on.

## Roadmap

- [x] Replace the `kubectl` commands with the `kubernetes.core` collection (Python Kubernetes client)
- [x] Playbook for upgrading Kubernetes itself (`upgrade-kubernetes.yml`)
- [x] Roles with defaults that can be overridden in the inventory
- [x] Rolling OS updates (`update.yml`)
- [x] Remove unnecessary steps and fixed waiting times
- [x] Skip parts of the installation that have already been done
- [x] Argo CD as a separate playbook (`argocd.yml`)
- [x] Connect Argo CD to a Git repository (GitOps)
- [x] Root CA for cert-manager (`cluster-ca.yml`)
- [x] Key for Sealed Secrets (`sealed-secrets-key.yml`)

## License

[MIT](LICENSE)
