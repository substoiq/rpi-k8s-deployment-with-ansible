[English](README.md) | **Nederlands**

# Kubernetes op Raspberry Pi 4 met kubeadm en Ansible

Ansible-playbooks die een aantal Raspberry Pi 4-boards (4–8 GB RAM, opstartend vanaf een USB-SSD) omzetten in een bare-metal Kubernetes-cluster, in **één run zonder tussenkomst**, inclusief de herstarts:

- **kubeadm**-cluster met één control-plane-node en een willekeurig aantal worker-nodes
- **CRI-O** als container-runtime
- **Canal** (Calico + Flannel) als netwerkplugin (CNI)
- **MetalLB** (L2-modus), zodat `LoadBalancer`-services een IP-adres uit je lokale netwerk krijgen
- **Longhorn** gedistribueerde block storage op de SSD's van de nodes

Doel-OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. Bookworm (Debian 12) werkt ook nog.

## Versies

Alle versies staan vast in [`group_vars/all.yml`](group_vars/all.yml), zodat elke installatie hetzelfde resultaat geeft.

| Onderdeel | Versie | Bron |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.36 | pkgs.k8s.io |
| CRI-O | v1.36 (moet gelijk zijn aan Kubernetes) | download.opensuse.org `isv:cri-o` |
| Canal (Calico) | v3.32.4 | github.com/projectcalico/calico |
| MetalLB | v0.16.2 | github.com/metallb/metallb |
| Longhorn + longhornctl | v1.12.2 | github.com/longhorn/longhorn |

## Architectuur

```
   Je computer (Ansible) ──SSH──┐
                                │
                Thuisnetwerk (voorbeeld 192.168.100.0/24)
  ──────────┬────────────────┬────────────────┬────────────────┬──────────
            │                │                │                │
   ┌────────┴──────┐ ┌───────┴───────┐ ┌──────┴────────┐ ┌─────┴─────────┐
   │ k8s-ctl       │ │ k8s-node-01   │ │ k8s-node-02   │ │ k8s-node-03   │
   │ control plane │ │ worker        │ │ worker        │ │ worker        │
   │ + workloads   │ │               │ │               │ │               │
   │ USB SSD       │ │ USB SSD       │ │ USB SSD       │ │ USB SSD       │
   └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘

   Podnetwerk (Canal): 10.244.0.0/16 (intern)
   MetalLB-pool:       metallb_ip_range, bijv. 192.168.100.200-250 (bereikbaar vanuit je netwerk)
   Longhorn:           gerepliceerde volumes op de SSD's van alle nodes
```

De control-plane-taint wordt verwijderd, zodat de control-plane-node ook workloads draait.

## Hardware

Per node:

| Onderdeel | Opmerking |
|---|---|
| Raspberry Pi 4 Model B, 4 GB of 8 GB | 8 GB aanbevolen voor de control plane |
| SSD (SATA of NVMe) | 120 GB of meer; bevat het OS en de Longhorn-data |
| USB 3 naar SATA/NVMe-adapterprint of -behuizing | Kies er een met een UASP-chipset die werkt op de Pi (ASMedia/JMicron zijn gangbare keuzes) |
| Officiële Raspberry Pi 4-voeding (5,1 V, 3 A) | Een SSD vraagt extra stroom; zwakke voedingen geven onderspanning en USB-onderbrekingen |
| Netwerkkabel + switchpoort | Bekabeld netwerk wordt sterk aanbevolen voor een cluster |
| Koeling (koelblok of behuizing met ventilator) | Kubernetes houdt de CPU bezig |

**Aansluitingen:**

1. Sluit de SSD-adapter aan op een van de **blauwe USB 3-poorten** (de zwarte poorten zijn USB 2 en veel trager).
2. Verbind de Pi met een netwerkkabel met je switch/router.
3. Sluit als laatste de voeding aan.

Een SD-kaart is niet nodig: de Pi 4 start op vanaf USB. Start een Pi niet op vanaf de SSD, werk dan eenmalig de bootloader bij met een SD-kaart (Raspberry Pi Imager → *Misc utility images* → *Bootloader* → *USB Boot*).

## Indeling van de repository

```
.
├── site.yml                          Hoofd-playbook: de hele installatie
├── poweroff.yml                      Alle nodes uitzetten (workers eerst)
├── ansible.cfg                       Ansible-instellingen (bewust geen standaard-inventory)
├── requirements.yml                  Benodigde Ansible-collections
├── inventory/
│   └── example.yml                   Voorbeeld-inventory: kopiëren en invullen
├── group_vars/
│   └── all.yml                       Gedeelde standaardwaarden: versies, podnetwerk, paden
├── handlers/
│   └── main.yml                      Handler "Reboot node"
├── tasks/                            Bouwstenen die site.yml importeert
│   ├── check-settings.yml            Stopt meteen als de inventory niet compleet is
│   ├── update-hosts-file.yml         Zet alle nodes in /etc/hosts (uit de inventory)
│   ├── update-os.yml                 OS-upgrade, pakketten voor Longhorn, LED/alias-extra's
│   ├── enable-cgroup-memory.yml      Memory-cgroup in /boot/firmware/cmdline.txt
│   ├── disable-swap.yml              Zet swap blijvend uit (rpi-swap / dphys-swapfile)
│   ├── enable-kernel-modules.yml     overlay, br_netfilter en sysctl-instellingen
│   ├── install-kubeadm-tools.yml     kubeadm, kubelet, kubectl
│   ├── install-cri-crio.yml          CRI-O container-runtime
│   ├── verify-node.yml               Na de herstart: swap uit, memory-cgroup, CRI-O
│   ├── init-control-plane.yml        kubeadm init + kubectl-toegang voor de admin-gebruiker
│   ├── install-canal-cni.yml         Canal CNI
│   ├── create-join-command.yml       Join-commando voor de workers (alleen in het geheugen)
│   ├── join-worker-node.yml          Voegt een worker toe aan het cluster
│   ├── wait-for-nodes.yml            Wacht tot alle nodes Ready zijn
│   ├── install-metallb-loadbalancer.yml
│   └── install-longhorn-storage.yml  Preflight-check (longhornctl) + Longhorn
├── templates/
│   └── metallb-config.yaml.j2        MetalLB-adrespool (gevuld vanuit de inventory)
└── files/
    ├── bash_aliases                  Shell-aliassen voor de admin-gebruiker
    └── longhorn-ui-svc.yaml          LoadBalancer-service voor de Longhorn-UI
```

## Wat er in één run gebeurt

`site.yml` heeft vijf plays:

1. **Controle** (alle nodes): inventory compleet, hostnaam gelijk aan de inventory, 64-bit Raspberry Pi OS.
2. **Voorbereiden** (alle nodes): `/etc/hosts`, OS-upgrade, memory-cgroup, swap uit, kernelmodules, kubeadm-tools, CRI-O. Daarna een **herstart**, maar alleen als een wijziging dat nodig heeft, en een controle of de node klaar is.
3. **Cluster aanmaken** (control plane): `kubeadm init`, kubectl-toegang, Canal, join-commando.
4. **Joinen** (workers): `kubeadm join`.
5. **Add-ons** (control plane): wachten op alle nodes, MetalLB, Longhorn. Aan het einde wordt het adres van de Longhorn-UI getoond.

Het playbook wacht op onderdelen met `kubectl wait` / `rollout status` in plaats van vaste pauzes. Opnieuw draaien kan veilig: stappen die al gedaan zijn, worden overgeslagen.

## Stap 1 – SSD's voorbereiden

Voor elke node:

1. Sluit de SSD aan op je computer en open **Raspberry Pi Imager**.
2. Kies *Raspberry Pi 4* → *Raspberry Pi OS (other)* → **Raspberry Pi OS Lite (64-bit)**, en de SSD als opslag.
3. Stel in de OS-aanpassingen in:
   - een unieke **hostnaam**: precies de naam die je in de inventory gebruikt (bijvoorbeeld `k8s-ctl`, `k8s-node-01`, ...)
   - een gebruikersnaam en wachtwoord: **dezelfde gebruiker op elke node**
   - **SSH** met je publieke sleutel
4. Schrijf de image weg, zet de SSD aan de Pi en start op.
5. Geef elke node een **vast IP-adres**, het liefst met een DHCP-reservering in je router.

Controleer vanaf je computer dat je zonder wachtwoord kunt inloggen: `ssh <gebruiker>@<ip-adres>`.

## Stap 2 – Ansible installeren op je computer

```bash
# macOS (Homebrew) – of: pipx install --include-deps ansible
brew install ansible
ansible-galaxy collection install -r requirements.yml
```

## Stap 3 – Je inventory invullen

```bash
cp inventory/example.yml inventory/<cluster>.yml      # bijvoorbeeld inventory/red.yml
```

Alles in `inventory/` behalve `example.yml` wordt door git genegeerd. Je gebruikersnaam, hostnamen en IP-adressen blijven dus op je eigen computer.

**Verplicht:**

| Instelling | Wat vul je in |
|---|---|
| hostnamen onder `k8s_control_plane` en `k8s_workers` | De hostnamen die je in Raspberry Pi Imager hebt ingesteld. Precies **één** control-plane-node. |
| `ansible_host` per node | Het vaste IP-adres van de node. |
| `ansible_user` | De gebruiker die je in Raspberry Pi Imager hebt aangemaakt. |
| `metallb_ip_range` | Vrije adressen voor LoadBalancer-services, bijvoorbeeld `192.168.100.200-192.168.100.250`. Zelfde netwerk als de nodes, **buiten de DHCP-range** van je router, zonder de router of de nodes. Gebruik voor een tweede cluster in hetzelfde netwerk een andere range. |

**Optioneel** (met hun standaardwaarde):

| Instelling | Standaard | Betekenis |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | Gebruiker die kubectl-toegang krijgt (`~/.kube/config`) |
| `control_plane_ip` | adres van de default route | Adres waarop de API-server luistert |
| `control_plane_schedulable` | `true` | Ook normale workloads op de control-plane-node draaien |
| `node_bash_aliases` | `true` | `files/bash_aliases` installeren voor de admin-gebruiker |
| `node_led_heartbeat_on_login` | `true` | De rode power-LED laten knipperen zolang de admin-gebruiker is ingelogd; LED uit bij het opstarten |

Controleer of Ansible alle nodes bereikt:

```bash
ansible -i inventory/<cluster>.yml k8s_cluster -m ping
```

## Stap 4 – Uitrollen

```bash
ansible-playbook -i inventory/<cluster>.yml site.yml
```

Dat is alles: de run duurt even (OS-upgrade, herstart, images downloaden) en vraagt geen invoer. Heeft je gebruiker een wachtwoord nodig voor `sudo`, voeg dan `-K` toe.

Er is bewust geen standaard-inventory: je kiest het cluster altijd met `-i`, zodat je nooit per ongeluk op het productiecluster installeert.

## Stap 5 – Het cluster gebruiken

Log in op de control-plane-node als de admin-gebruiker; kubectl werkt meteen:

```bash
kubectl get nodes -o wide
kubectl -n longhorn-system get svc longhorn-loadbalancer   # adres van de Longhorn-UI
```

Wil je kubectl op je eigen computer gebruiken, kopieer dan `~/.kube/config` van de control-plane-node naar `~/.kube/config` op je computer.

Het hele cluster uitzetten:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Problemen oplossen

| Probleem | Oorzaak en oplossing |
|---|---|
| `Check that the host name of the node matches the inventory` faalt | De naam in de inventory moet de hostnaam van de node zijn. Pas de inventory aan, of de hostnaam van de node. |
| `Check the required inventory settings` faalt | `ansible_user` of `metallb_ip_range` ontbreekt in je inventory. |
| `Check that swap is off` faalt | Op Trixie moet `/etc/rpi/swap.conf.d/90-disable-swap.conf` bestaan. Controleer met `swapon --show` en draai het playbook opnieuw. |
| `Join the cluster` faalt, de uitvoer is verborgen | Het join-commando bevat een geheim token en wordt daarom verborgen. Draai opnieuw met `-e show_secrets=true` om de fout te zien. |
| Een service blijft op `<pending>` voor een extern IP | MetalLB heeft geen vrij adres: controleer `metallb_ip_range` en `kubectl -n metallb-system get ipaddresspool`. |
| Longhorn-preflight meldt fouten | Lees de uitvoer van de taak; meestal ontbreekt `open-iscsi` / `iscsid` op een node. Waarschuwingen worden getoond, maar stoppen de run niet. |
| USB-SSD valt weg | Gebruik de officiële voeding, of een adapter met eigen voeding. |

## Versies wijzigen

Pas de versies aan in `group_vars/all.yml`. Houd `k8s_version` en `crio_version` op dezelfde minor-versie en controleer de compatibiliteitsinformatie van Calico, MetalLB en Longhorn voor de Kubernetes-versie. Het playbook installeert een nieuw cluster; een bestaand cluster upgraden is een aparte procedure (`kubeadm upgrade`) en valt hierbuiten.

## Roadmap

- [ ] De `kubectl`-commando's vervangen door de collection `kubernetes.core` (Python Kubernetes-client)
- [ ] De taakbestanden omzetten naar rollen
- [x] Overbodige stappen en vaste wachttijden verwijderen
- [x] Controleren of onderdelen van de installatie al gedaan zijn (een tweede run slaat ze over)
