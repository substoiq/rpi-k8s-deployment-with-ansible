[English](README.md) | **Nederlands**

# Kubernetes op Raspberry Pi 4 met kubeadm en Ansible

Ansible-rollen en -playbooks die een aantal Raspberry Pi 4-boards (4–8 GB RAM, opstartend vanaf een USB-SSD) omzetten in een bare-metal Kubernetes-cluster, in **één run zonder tussenkomst**, inclusief de herstarts:

- **kubeadm**-cluster met één control-plane-node en een willekeurig aantal worker-nodes
- **CRI-O** als container-runtime
- **Canal** (Calico + Flannel) als netwerkplugin (CNI)
- **MetalLB** (L2-modus), zodat `LoadBalancer`-services een IP-adres uit je lokale netwerk krijgen
- **Longhorn** gedistribueerde block storage op de SSD's van de nodes

Een tweede playbook, `update.yml`, houdt het OS van een draaiend cluster bij, één node tegelijk.

Doel-OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. Bookworm (Debian 12) werkt ook nog.

## Versies

Alle versies staan vast in de defaults van de rollen, zodat elke installatie hetzelfde resultaat geeft. Je kunt ze overschrijven in je inventory.

| Onderdeel | Versie | Variabele (bestand) |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.36 | `k8s_version` (`roles/k8s/defaults/main.yml`) |
| CRI-O (zelfde minor-versie als Kubernetes) | v1.36 | `k8s_crio_version` (`roles/k8s/defaults/main.yml`) |
| Canal (uit de Calico-release) | v3.32.4 | `canal_version` (`roles/canal/defaults/main.yml`) |
| MetalLB | v0.16.2 | `metallb_version` (`roles/metallb/defaults/main.yml`) |
| Longhorn + longhornctl | v1.12.2 | `longhorn_version` (`roles/longhorn/defaults/main.yml`) |
| Ansible-collections | community.general 14.x, ansible.posix 2.x | `requirements.yml` |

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

De control-plane-taint wordt verwijderd, zodat de control-plane-node ook workloads draait (zet dit uit met `control_plane_schedulable: false`).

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
├── site.yml                  Cluster installeren (de hele installatie)
├── update.yml                OS-update van een draaiend cluster, één node tegelijk
├── poweroff.yml              Alle nodes uitzetten (workers eerst)
├── ansible.cfg               Ansible-instellingen (bewust geen standaard-inventory)
├── requirements.yml          Benodigde Ansible-collections (vaste versies)
├── inventory/
│   └── example.yml           Voorbeeld-inventory: kopiëren en invullen
└── roles/
    ├── k8s/                  Gedeelde defaults (versies, admin-gebruiker, paden) en controles
    │   ├── defaults/main.yml
    │   └── tasks/            check.yml (controle inventory), wait_for_nodes.yml
    ├── node/                 Een node voorbereiden
    │   ├── defaults/main.yml schakelaars voor de extra's, pakketrepositories
    │   ├── handlers/main.yml "Reboot node"
    │   ├── files/bash_aliases
    │   └── tasks/            hosts_file, os, extras, cgroup_memory, swap, kernel_modules,
    │                         kubeadm_tools, crio, verify, rolling_update (voor update.yml)
    ├── control_plane/        kubeadm init, kubectl-toegang voor de admin-gebruiker
    ├── canal/                Canal CNI
    ├── worker/               Workers joinen (token alleen als het nodig is)
    ├── metallb/              MetalLB + adrespool (templates/metallb-config.yaml.j2)
    └── longhorn/             Preflight-check met longhornctl + Longhorn + UI-service
```

Elke rol behalve `k8s` hangt af van `k8s` (`meta/main.yml`), zodat de gedeelde defaults overal beschikbaar zijn. Variabelen beginnen met de naam van hun rol, bijvoorbeeld `metallb_ip_range` of `node_bash_aliases`.

## Wat er in één run van site.yml gebeurt

1. **Controle** (alle nodes): inventory compleet, versies van Kubernetes en CRI-O passen bij elkaar, hostnaam gelijk aan de inventory, 64-bit Raspberry Pi OS.
2. **Voorbereiden** (alle nodes, rol `node`): `/etc/hosts`, OS-upgrade, memory-cgroup, swap uit, kernelmodules, kubeadm-tools, CRI-O. Daarna een **herstart** als een wijziging dat nodig heeft, en een controle of de node klaar is (swap uit, memory-cgroup, CRI-O draait).
3. **Cluster aanmaken** (control plane, rollen `control_plane` en `canal`): `kubeadm init`, kubectl-toegang, Canal.
4. **Joinen** (workers, rol `worker`): er wordt alleen een join-token aangemaakt als er nog een worker moet joinen.
5. **Add-ons** (control plane, rollen `metallb` en `longhorn`): wachten op alle nodes, MetalLB, Longhorn. Aan het einde wordt het adres van de Longhorn-UI getoond.

Het playbook wacht op onderdelen met `kubectl wait` / `rollout status` in plaats van vaste pauzes.

**site.yml opnieuw draaien kan veilig.** Stappen die al gedaan zijn, worden overgeslagen. Nodes die al in het cluster draaien, worden **niet** geüpgraded en **niet** herstart: alle nodes tegelijk herstarten zou het cluster platleggen. Gebruik daarvoor `update.yml` (stap 6). Een nieuwe node die je aan de inventory toevoegt, wordt geïnstalleerd en gejoind.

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

Alles in `inventory/` behalve `example.yml` wordt door git genegeerd. Je gebruikersnaam, hostnamen en IP-adressen blijven dus op je eigen computer. Gebruik één inventory-bestand per cluster.

**Verplicht:**

| Instelling | Wat vul je in |
|---|---|
| hostnamen onder `k8s_control_plane` en `k8s_workers` | De hostnamen die je in Raspberry Pi Imager hebt ingesteld. Precies **één** control-plane-node. De groepsnamen zelf liggen vast. |
| `ansible_host` per node | Het vaste IP-adres van de node. |
| `ansible_user` | De gebruiker die je in Raspberry Pi Imager hebt aangemaakt. |
| `metallb_ip_range` | Vrije adressen voor LoadBalancer-services, bijvoorbeeld `192.168.100.200-192.168.100.250`. Zelfde netwerk als de nodes, **buiten de DHCP-range** van je router, zonder de router of de nodes. Een tweede cluster in hetzelfde netwerk heeft een andere range nodig. |

**Optioneel** (met hun standaardwaarde):

| Instelling | Standaard | Betekenis |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | Gebruiker die kubectl-toegang krijgt (`~/.kube/config`) |
| `control_plane_ip` | adres van de default route | Adres waarop de API-server luistert |
| `control_plane_schedulable` | `true` | Ook normale workloads op de control-plane-node draaien |
| `node_bash_aliases` | `false` | `roles/node/files/bash_aliases` installeren voor de admin-gebruiker |
| `node_led_heartbeat_on_login` | `false` | De rode power-LED laten knipperen zolang de admin-gebruiker is ingelogd; LED uit bij het opstarten |

Elke andere waarde uit `roles/*/defaults/main.yml` kun je ook in de inventory overschrijven, bijvoorbeeld `k8s_version`. Waarden uit de inventory winnen altijd van de defaults van de rollen.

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

## Stap 6 – Het OS bijwerken

```bash
ansible-playbook -i inventory/<cluster>.yml update.yml
```

`update.yml` werkt **één node tegelijk**, eerst de workers en als laatste de control plane. Voor elke node met updates:

1. de node wordt gedraind (de pods verhuizen naar de andere nodes),
2. alle pakketten worden geüpgraded,
3. de node herstart,
4. er wordt gewacht tot de node `Ready` is,
5. de node wordt ge-uncordond (er mogen weer pods op).

Nodes zonder updates worden overgeslagen. De run stopt bij de eerste node die misgaat, dus er is hoogstens één node buiten dienst. De Kubernetes-pakketten (kubelet, kubeadm, kubectl) staan op hold en worden niet geüpgraded: Kubernetes zelf upgraden is een aparte procedure (`kubeadm upgrade`) en valt hierbuiten.

Het hele cluster uitzetten:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Problemen oplossen

| Probleem | Oorzaak en oplossing |
|---|---|
| `Check that the host name of the node matches the inventory` faalt | De naam in de inventory moet de hostnaam van de node zijn. Pas de inventory aan, of de hostnaam van de node. |
| `Check the required inventory settings` faalt | `ansible_user` of `metallb_ip_range` ontbreekt in je inventory. |
| `Check that the Kubernetes and CRI-O versions match` faalt | Geef `k8s_version` en `k8s_crio_version` dezelfde minor-versie, bijvoorbeeld allebei `v1.36`. |
| `Check that swap is off` faalt | Op Trixie moet `/etc/rpi/swap.conf.d/90-disable-swap.conf` bestaan. Controleer met `swapon --show` en draai het playbook opnieuw. |
| `Stop when the cluster does not exist yet` faalt | Je hebt alleen de workers gedraaid (`--limit`). Draai eerst `site.yml` voor het hele cluster. |
| `Join the cluster` faalt, de uitvoer is verborgen | Het join-commando bevat een geheim token en wordt daarom verborgen. Draai opnieuw met `-e show_secrets=true` om de fout te zien. |
| Een service blijft op `<pending>` voor een extern IP | MetalLB heeft geen vrij adres: controleer `metallb_ip_range` en `kubectl -n metallb-system get ipaddresspool`. |
| `Stop when the preflight check found errors` | Lees de `error:`-lijsten in de uitvoer van de preflight-check; meestal ontbreekt een pakket of `iscsid` op een node. Waarschuwingen (`warn:`) worden getoond, maar stoppen de run niet. |
| `update.yml` stopt bij `Drain the node` | Een pod kan niet verhuizen, vaak door een PodDisruptionBudget of een Longhorn-volume waarvan de laatste replica op deze node staat. De node blijft gecordond: los de oorzaak op en draai `update.yml` opnieuw, of `kubectl uncordon <node>`. |
| USB-SSD valt weg | Gebruik de officiële voeding, of een adapter met eigen voeding. |

## Versies wijzigen

Overschrijf de versies in je inventory, of pas ze aan in de defaults van de rollen (zie de tabel bovenaan). Houd `k8s_version` en `k8s_crio_version` op dezelfde minor-versie (het playbook controleert dit) en controleer de compatibiliteitsinformatie van Calico, MetalLB en Longhorn voor de Kubernetes-versie. `site.yml` installeert een nieuw cluster; Kubernetes upgraden op een bestaand cluster (`kubeadm upgrade`) valt hierbuiten.

## Roadmap

- [ ] De `kubectl`-commando's vervangen door de collection `kubernetes.core` (Python Kubernetes-client)
- [ ] Playbook om Kubernetes zelf te upgraden (`kubeadm upgrade`)
- [x] Rollen met defaults die je in de inventory kunt overschrijven
- [x] OS-updates node voor node (`update.yml`)
- [x] Overbodige stappen en vaste wachttijden verwijderd
- [x] Onderdelen die al gedaan zijn worden overgeslagen

## Licentie

[MIT](LICENSE)
