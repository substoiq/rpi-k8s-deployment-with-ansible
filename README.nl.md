[English](README.md) | **Nederlands**

# Kubernetes op Raspberry Pi 4 met kubeadm en Ansible

Ansible-rollen en -playbooks die een aantal Raspberry Pi 4-boards (4–8 GB RAM, opstartend vanaf een USB-SSD) omzetten in een bare-metal Kubernetes-cluster, in **één run zonder tussenkomst**, inclusief de herstarts:

- **kubeadm**-cluster met één control-plane-node en een willekeurig aantal worker-nodes
- **CRI-O** als container-runtime
- **Canal** (Calico + Flannel) als netwerkplugin (CNI)
- **MetalLB** (L2-modus), zodat `LoadBalancer`-services een IP-adres uit je lokale netwerk krijgen
- **Longhorn** gedistribueerde block storage op de SSD's van de nodes

Twee aparte playbooks onderhouden een draaiend cluster, één node tegelijk:

- `update.yml`: OS-updates (drainen, upgraden, herstarten, uncordonen)
- `upgrade-kubernetes.yml`: Kubernetes en CRI-O upgraden met `kubeadm upgrade`

Optioneel, ook apart: `argocd.yml` installeert **Argo CD** (GitOps) op een draaiend cluster (stap 8). `cluster-ca.yml` en `sealed-secrets-key.yml` zetten de sleutels klaar die nooit in Git mogen staan (stap 9 en 10).

Doel-OS: **Raspberry Pi OS Lite (64-bit), Debian 13 "Trixie"**. De control-plane-node moet Trixie draaien; worker-nodes mogen nog Bookworm (Debian 12) draaien.

## Versies

Alle versies staan vast in de defaults van de rollen, zodat elke installatie hetzelfde resultaat geeft. Je kunt ze overschrijven in je inventory.

| Onderdeel | Versie | Variabele (bestand) |
|---|---|---|
| Kubernetes (kubeadm, kubelet, kubectl) | v1.37 | `k8s_version` (`roles/k8s/defaults/main.yml`) |
| CRI-O (zelfde minor-versie als Kubernetes) | v1.37 | `k8s_crio_version` (`roles/k8s/defaults/main.yml`) |
| Canal (uit de Calico-release) | v3.32.4 | `canal_version` (`roles/canal/defaults/main.yml`) |
| MetalLB | v0.16.2 | `metallb_version` (`roles/metallb/defaults/main.yml`) |
| Longhorn + longhornctl | v1.12.2 | `longhorn_version` (`roles/longhorn/defaults/main.yml`) |
| Argo CD (alleen `argocd.yml`) | v3.6.4 | `argocd_version` (`roles/argocd/defaults/main.yml`) |
| Ansible-collections | community.general 14.x, ansible.posix 2.x, kubernetes.core 6.x, community.crypto 3.x | `requirements.yml` |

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
├── upgrade-kubernetes.yml    Kubernetes en CRI-O upgraden met kubeadm, één node tegelijk
├── poweroff.yml              Alle nodes uitzetten (workers eerst)
├── argocd.yml                Argo CD installeren op een draaiend cluster (optioneel, stap 8)
├── cluster-ca.yml            Root-CA voor cert-manager (optioneel, stap 9)
├── sealed-secrets-key.yml    Sleutel voor Sealed Secrets, één per cluster (optioneel, stap 10)
├── ansible.cfg               Ansible-instellingen (bewust geen standaard-inventory)
├── requirements.yml          Benodigde Ansible-collections (vaste versies)
├── LICENSE                   MIT-licentie
├── inventory/
│   └── example.yml           Voorbeeld-inventory: kopiëren en invullen
└── roles/
    ├── k8s/                  Gedeelde defaults (versies, admin-gebruiker, paden) en controles
    │   ├── defaults/main.yml
    │   └── tasks/            check.yml (controle inventory), wait_for_nodes.yml,
    │                         drain_node, uncordon_node, wait_node_ready (gedeelde stappen)
    ├── node/                 Een node voorbereiden
    │   ├── defaults/main.yml schakelaars voor de extra's, pakketrepositories
    │   ├── handlers/main.yml "Reboot node"
    │   ├── files/bash_aliases
    │   └── tasks/            hosts_file, os, extras, cgroup_memory, swap, kernel_modules,
    │                         repositories, kubeadm_tools, crio, verify,
    │                         rolling_update (voor update.yml)
    ├── control_plane/        kubeadm init, kubectl-toegang voor de admin-gebruiker
    ├── canal/                Canal CNI
    ├── worker/               Workers joinen (token alleen als het nodig is)
    ├── metallb/              MetalLB + adrespool (templates/metallb-config.yaml.j2)
    ├── longhorn/             Preflight-check met longhornctl + Longhorn + UI-service
    ├── argocd/               Argo CD + service voor de webinterface op een vast adres, met tests
    ├── cluster_ca/           Root-CA op je computer + secret voor cert-manager
    ├── sealed_secrets/       Sleutel voor Sealed Secrets op je computer + secret voor de controller
    └── k8s_upgrade/          kubeadm upgrade (voor upgrade-kubernetes.yml)
```

Elke rol behalve `k8s` hangt af van `k8s` (`meta/main.yml`), zodat de gedeelde defaults overal beschikbaar zijn. Variabelen beginnen met de naam van hun rol, bijvoorbeeld `metallb_ip_range` of `node_bash_aliases`.

**Hoe Ansible met het cluster praat:** Kubernetes-resources worden beheerd met de collection [`kubernetes.core`](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/) (`k8s`, `k8s_info`, `k8s_drain`, `k8s_taint`), niet met `kubectl`-commando's. Deze modules draaien op de control-plane-node, met de Kubernetes Python-client (`python3-kubernetes`) die de rol `control_plane` installeert. Dat pakket is alleen op Trixie nieuw genoeg, vandaar de eis van Trixie voor de control-plane-node. Manifests worden toegepast met server-side apply.

## Wat er in één run van site.yml gebeurt

1. **Controle** (alle nodes): inventory compleet, API-naam ingevuld (nieuw cluster), versies van Kubernetes en CRI-O passen bij elkaar, een al geïnstalleerde Kubernetes heeft de versie van `k8s_version`, hostnaam gelijk aan de inventory, 64-bit Raspberry Pi OS (Trixie op de control plane).
2. **Voorbereiden** (alle nodes, rol `node`): `/etc/hosts`, OS-upgrade, memory-cgroup, swap uit, kernelmodules, kubeadm-tools, CRI-O. Daarna een **herstart** als een wijziging dat nodig heeft, en een controle of de node klaar is (swap uit, memory-cgroup, CRI-O draait).
3. **Cluster aanmaken** (control plane, rollen `control_plane` en `canal`): `kubeadm init`, kubectl-toegang, Canal.
4. **Joinen** (workers, rol `worker`): er wordt alleen een join-token aangemaakt als er nog een worker moet joinen.
5. **Add-ons** (control plane, rollen `metallb` en `longhorn`): wachten op alle nodes, MetalLB, Longhorn. Aan het einde wordt het adres van de Longhorn-UI getoond.

Het playbook wacht tot onderdelen klaar zijn (`k8s_info` met `wait`) in plaats van vaste pauzes te gebruiken.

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

Controleer vanaf je computer dat je zonder wachtwoord kunt inloggen: `ssh <gebruiker>@<ip-adres>`. Gebruik hetzelfde IP-adres of dezelfde hostnaam die je in `ansible_host` zet (stap 3): SSH bewaart dan meteen de host key die Ansible nodig heeft.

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
| `ansible_host` per node | Het vaste IP-adres van de node, of de hostnaam (zie hieronder). |
| `ansible_user` | De gebruiker die je in Raspberry Pi Imager hebt aangemaakt. |
| `metallb_ip_range` | Vrije adressen voor LoadBalancer-services, bijvoorbeeld `192.168.100.200-192.168.100.250`. Zelfde netwerk als de nodes, **buiten de DHCP-range** van je router, zonder de router of de nodes. Een tweede cluster in hetzelfde netwerk heeft een andere range nodig. |
| `k8s_control_plane_endpoint` | Een eigen DNS-naam voor de Kubernetes-API, zonder poort, bijvoorbeeld `k8s-api.home.arpa`. Alleen voor een **nieuw** cluster: kubeadm kan hem later niet toevoegen (zie hieronder). |

**Optioneel** (met hun standaardwaarde):

| Instelling | Standaard | Betekenis |
|---|---|---|
| `k8s_admin_user` | `ansible_user` | Gebruiker die kubectl-toegang krijgt (`~/.kube/config`) |
| `control_plane_ip` | adres van de default route | Adres waarop de API-server luistert |
| `control_plane_schedulable` | `true` | Ook normale workloads op de control-plane-node draaien |
| `node_bash_aliases` | `false` | `roles/node/files/bash_aliases` installeren voor de admin-gebruiker |
| `node_led_heartbeat_on_login` | `false` | De rode power-LED laten knipperen zolang de admin-gebruiker is ingelogd; LED uit bij het opstarten |

Elke andere waarde uit `roles/*/defaults/main.yml` kun je ook in de inventory overschrijven, bijvoorbeeld `k8s_version`. Waarden uit de inventory winnen altijd van de defaults van de rollen.

### Naam van de Kubernetes-API

Alle nodes en kubeconfig-bestanden bereiken de API via `k8s_control_plane_endpoint` in plaats van het IP-adres van één node.
Zonder zo'n naam kun je nooit een tweede control-plane-node toevoegen: je zou het cluster opnieuw moeten installeren.

- De nodes vinden de naam in `/etc/hosts` (het playbook zet hem erin), dus het cluster is niet afhankelijk van je DNS.
- Zet de naam ook in je DNS, met het IP-adres van de control-plane-node, om kubectl op je eigen computer te gebruiken.
- Een cluster dat zonder deze naam is gemaakt, blijft werken; `site.yml` toont alleen een waarschuwing als de instelling afwijkt.

### IP-adres of hostnaam in `ansible_host`

`ansible_host` is het adres waarmee Ansible verbinding maakt. Beide vormen werken; kies er één en gebruik die consequent:

```yaml
k8s-ctl:
  ansible_host: 192.168.100.10   # IP-adres
k8s-ctl:
  ansible_host: k8s-ctl          # hostnaam (of k8s-ctl.local)
```

| Vorm | Bijzonderheden |
|---|---|
| IP-adres | Werkt zonder DNS. Het IP-adres moet in `~/.ssh/known_hosts` staan (zie hieronder). |
| Hostnaam | Je computer moet de naam kunnen vinden (DNS, mDNS `.local` of `/etc/hosts`). Handig als je al inlogt met `ssh <gebruiker>@<hostnaam>`: de host key is dan al bekend. |

De rollen gebruiken `ansible_host` niet als IP-adres: ze lezen het IP-adres van elke node uit de facts. Je kunt dus op elk moment van vorm wisselen.

### SSH host keys

SSH bewaart de host key van een node per naam **precies zoals je die intypt**: `ssh <gebruiker>@k8s-ctl` en `ssh <gebruiker>@192.168.100.10` zijn twee verschillende regels in `~/.ssh/known_hosts`. Ansible kan de vraag *"Are you sure you want to continue connecting?"* niet beantwoorden, dus een node waarvan `ansible_host` nog niet bekend is, faalt met `Host key verification failed`. Hetzelfde gebeurt nadat je een nieuwe image op een node zet: die heeft dan een nieuwe host key.

Voeg de host keys eenmalig toe, met dezelfde namen of adressen als in `ansible_host`:

```bash
ssh-keygen -R <ansible_host>                         # alleen na een nieuwe image: oude sleutel verwijderen
ssh-keyscan -H <ansible_host> >> ~/.ssh/known_hosts  # huidige sleutel toevoegen
```

Of log één keer in met `ssh <gebruiker>@<ansible_host>` en antwoord `yes`.

Optioneel: onbekende hosts automatisch accepteren, maar een **gewijzigde** sleutel nog steeds weigeren. Zet deze regel in de sectie `[ssh_connection]` van `ansible.cfg`:

```ini
ssh_args = -o ControlMaster=auto -o ControlPersist=60s -o StrictHostKeyChecking=accept-new
```

Controleer of Ansible alle nodes bereikt:

```bash
ansible -i inventory/<cluster>.yml k8s_cluster -m ping
```

## Stap 4 – Uitrollen

```bash
ansible-playbook -i inventory/<cluster>.yml site.yml
```

Dat is alles: de run duurt even (OS-upgrade, herstart, images downloaden) en vraagt geen invoer.

### Wachtwoord voor sudo

De playbooks voeren hun taken uit met `sudo` (`become: true`). Heeft je gebruiker een wachtwoord nodig voor `sudo`, dan stopt de run bij de eerste taak met `Missing sudo password`. Controleer het met:

```bash
ssh <gebruiker>@<ansible_host> 'sudo -n true && echo "sudo zonder wachtwoord: OK"'
```

Kies een van deze opties:

| Optie | Hoe | Bijzonderheden |
|---|---|---|
| Wachtwoord laten vragen | `ansible-playbook -i inventory/<cluster>.yml site.yml -K` | `-K` (hoofdletter K, `--ask-become-pass`) vraagt het sudo-wachtwoord één keer. De gebruiker moet op elke node hetzelfde wachtwoord hebben. Let op: kleine `-k` vraagt het SSH-wachtwoord, niet het sudo-wachtwoord. |
| sudo zonder wachtwoord | Eenmalig op elke node: zie de commando's hieronder | Bij latere runs is geen wachtwoord meer nodig. Handig voor nodes waar je vaak een nieuwe image op zet. |
| Versleuteld wachtwoord | Zet `ansible_become_password` in een bestand dat met `ansible-vault` is versleuteld, en draai met `--ask-vault-pass` | Zet het wachtwoord nooit als platte tekst in de inventory. |

sudo zonder wachtwoord, per node:

```bash
echo '<gebruiker> ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/010-<gebruiker>-nopasswd
sudo chmod 0440 /etc/sudoers.d/010-<gebruiker>-nopasswd
sudo visudo -cf /etc/sudoers.d/010-<gebruiker>-nopasswd   # controleer het bestand: een kapot bestand blokkeert sudo
```

Er is bewust geen standaard-inventory: je kiest het cluster altijd met `-i`, zodat je nooit per ongeluk op het productiecluster installeert.

## Stap 5 – Het cluster gebruiken

Log in op de control-plane-node als de admin-gebruiker; kubectl werkt meteen:

```bash
kubectl get nodes -o wide
kubectl -n longhorn-system get svc longhorn-loadbalancer   # adres van de Longhorn-UI
```

Wil je kubectl op je eigen computer gebruiken, kopieer dan `~/.kube/config` van de control-plane-node naar `~/.kube/config` op je computer. Je computer moet `k8s_control_plane_endpoint` kunnen vinden (stap 3).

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

Nodes zonder updates worden overgeslagen. De run stopt bij de eerste node die misgaat, dus er is hoogstens één node buiten dienst. De pakketten van Kubernetes en CRI-O (kubelet, kubeadm, kubectl, cri-o) staan op hold en worden hier niet geüpgraded: dat is stap 7.

## Stap 7 – Kubernetes upgraden

Kubernetes upgraden is een apart playbook; `site.yml` verandert nooit de versie van een draaiend cluster (het stopt met een melding als `k8s_version` afwijkt van de geïnstalleerde versie).

1. Controleer of de add-ons de nieuwe Kubernetes-versie ondersteunen (compatibiliteitsinformatie van Calico, MetalLB en Longhorn). Upgrade zo nodig eerst een add-on: pas de versie aan (bijvoorbeeld `canal_version`) en draai `site.yml`, dat het nieuwe manifest toepast. Lees vooraf de upgrade-informatie van die add-on.
2. Zet `k8s_version` **en** `k8s_crio_version` op de **volgende** minor-versie, bijvoorbeeld van `v1.36` naar `v1.37`, in je inventory of in `roles/k8s/defaults/main.yml`.
3. Draai:

   ```bash
   ansible-playbook -i inventory/<cluster>.yml upgrade-kubernetes.yml
   ```

Wat het playbook doet:

| Fase | Node | Stappen |
|---|---|---|
| Controle | control plane | Alle nodes `Ready`; het doel is dezelfde of de volgende minor-versie; geen node loopt meer dan één minor-versie achter. Er wordt nog niets veranderd. |
| Control plane | control plane | Pakketrepositories naar de nieuwe versie, kubeadm upgraden, `kubeadm upgrade plan`, `kubeadm upgrade apply`. Daarna drainen, kubelet, kubectl en CRI-O upgraden, herstarten, wachten tot `Ready`, uncordonen. |
| Workers | één tegelijk | Repositories, kubeadm, `kubeadm upgrade node`, daarna dezelfde stappen drainen → upgraden → herstarten → `Ready` → uncordonen. |
| Resultaat | control plane | Toont de versie van elke node. |

Regels:

- **Eén minor-versie per run.** Van v1.36 naar v1.38 zijn twee runs: eerst v1.37, dan v1.38. Dat is een regel van Kubernetes zelf.
- **Zelfde minor-versie** (bijvoorbeeld `v1.36` terwijl het cluster v1.36.2 draait): de nieuwste patch-release wordt geïnstalleerd.
- **Onderbroken?** Los de oorzaak op en draai het playbook opnieuw: nodes die al geüpgraded zijn, worden overgeslagen.
- Houd na de upgrade de nieuwe versies ook aan in `roles/k8s/defaults/main.yml` (of je inventory), zodat `site.yml` nieuwe nodes met dezelfde versie installeert.

Het hele cluster uitzetten:

```bash
ansible-playbook -i inventory/<cluster>.yml poweroff.yml
```

## Stap 8 – Argo CD (optioneel)

`argocd.yml` installeert [Argo CD](https://argo-cd.readthedocs.io/) vanuit het officiële manifest (non-HA). Het hoort niet bij `site.yml`: je draait het zelf op een draaiend cluster.

1. Zet `argocd_ip` in je inventory: een vrij adres uit `metallb_ip_range`.
2. Draai:

   ```bash
   ansible-playbook -i inventory/<cluster>.yml argocd.yml
   ```

Het playbook wacht tot alle onderdelen van Argo CD klaar zijn, geeft de webinterface het vaste adres `argocd_ip` (service `argocd-server-lb`) en test dat vanaf je computer: `/healthz` antwoordt en inloggen als admin werkt.

- **Webinterface:** `https://<argocd_ip>`, gebruiker `admin`. Argo CD gebruikt voorlopig een eigen self-signed certificaat, dus je browser geeft een waarschuwing.
- **Wachtwoord:** staat op je computer in `local/argocd-admin-<naam inventory>.txt` (genegeerd door git). Wijzig het na de eerste keer inloggen; verwijder daarna de secret `argocd-initial-admin-secret` (`kubectl -n argocd delete secret argocd-initial-admin-secret`) en het lokale bestand.
- **Certificaat:** met een secret `argocd-server-tls` (gemaakt door cert-manager via de GitOps-repository) gebruikt Argo CD dat certificaat. `argocd-server` leest het alleen bij de start; het playbook zet een Reloader-annotatie, zodat Reloader (GitOps-repository) hem herstart als het certificaat vernieuwd wordt.
- **Bijwerken:** pas `argocd_version` aan en draai `argocd.yml` opnieuw, nadat je de [upgrade-informatie](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/) hebt gelezen.

### Een GitOps-repository koppelen (optioneel)

Zet `argocd_git_repo_url` (SSH-URL) in je inventory en draai `argocd.yml` opnieuw. Het playbook:

1. maakt op je computer een **deploy key** met alleen leesrechten (`local/argocd-deploy-key-<naam inventory>`, genegeerd door git),
2. toont de publieke key en wacht tot je die in GitHub toevoegt (repository → *Settings → Deploy keys*); alleen de eerste keer,
3. geeft de private key aan Argo CD (secret `repo-gitops`),
4. maakt de **root-Application** (app-of-apps) die `clusters/<naam inventory>/` in die repository volgt, met automatisch synchroniseren, prune en self-heal,
5. wacht tot de root-Application en al zijn apps *Synced* en *Healthy* zijn (maximaal `argocd_git_timeout_minutes`, standaard 20).

Het playbook laat Argo CD ook wachten op **sync waves**: de apps van de volgende golf worden pas gemaakt als de apps van de
vorige golf Healthy zijn. Een app die niet Healthy is, houdt de latere golven dus tegen; de root-Application blijft het proberen.

Daarna voeg je apps toe of wijzig je ze met een commit in de GitOps-repository. MetalLB en Longhorn blijven in `site.yml`.

## Stap 9 – Root-CA voor cert-manager (optioneel)

cert-manager, de ClusterIssuer en Traefik komen via Argo CD uit de GitOps-repository. Alleen de **root-CA**
blijft bij Ansible, want de private key mag nooit in Git. Draai dit **voordat** die apps aankomen:

```bash
ansible-playbook -i inventory/<cluster>.yml cluster-ca.yml
```

- De eerste run maakt de root-CA op je computer in `local/ca/` (genegeerd door git). Latere runs en andere
  clusters gebruiken dezelfde. **Maak een backup van `local/ca/`**: daar staat de private key.
- De CA komt als secret `homelab-root-ca` in namespace `cert-manager`; de ClusterIssuer `homelab-ca` in de
  GitOps-repository verwijst ernaar. Het playbook test dat de secret gelijk is aan je lokale CA.
- Vertrouw de CA één keer op je Mac, dan vertrouwt je browser elk cluster:

  ```bash
  sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain local/ca/ca.crt
  ```

## Stap 10 – Sleutel voor Sealed Secrets (optioneel)

Met [Sealed Secrets](https://github.com/bitnami/sealed-secrets) bewaar je wachtwoorden **versleuteld** in de
GitOps-repository; alleen de controller in het cluster kan ze ontsleutelen. De controller komt via Argo CD uit de
GitOps-repository, zijn sleutel komt van Ansible. Draai dit **voordat** de controller aankomt:

```bash
ansible-playbook -i inventory/<cluster>.yml sealed-secrets-key.yml
```

De eerste run maakt twee bestanden voor **dit cluster** op je computer, in `local/sealed-secrets/` (genegeerd door git):

| Bestand | Wat | Waarvoor | In Git? |
|---|---|---|---|
| `<cluster>.key` | **Private key, geheim** | Ontsleutelen | Nooit |
| `<cluster>.crt` | Publiek certificaat, niet geheim | Alleen versleutelen | Ja: kopieer het naar de GitOps-repository als `cert-<cluster>.pem` (het playbook toont het commando) |

Elk cluster heeft een eigen paar. Het heeft niets te maken met de root-CA uit stap 9; die is voor https.

- De sleutel komt in het cluster als secret `sealed-secrets-key-ansible` in namespace `sealed-secrets`.
- **Maak meteen een backup van het `.key`-bestand**, bijvoorbeeld als bijlage in KeePassXC. Zonder die sleutel zijn na
  een herinstallatie alle versleutelde secrets in Git onleesbaar. Het playbook vervangt nooit een sleutel: heeft het
  cluster er een en je computer niet, dan stopt het.

## Problemen oplossen

| Probleem | Oorzaak en oplossing |
|---|---|
| `Host key verification failed` (ping of eerste taak) | De host key van `ansible_host` staat niet in `~/.ssh/known_hosts`, of de node heeft na een nieuwe image een nieuwe sleutel. Vaak log je zelf in met de hostnaam, terwijl de inventory het IP-adres gebruikt (of andersom). Zie *SSH host keys* in stap 3. |
| `Missing sudo password` | Je gebruiker heeft een wachtwoord nodig voor `sudo`. Draai met `-K`, of zie *Wachtwoord voor sudo* in stap 4. |
| `Check that the host name of the node matches the inventory` faalt | De naam in de inventory moet de hostnaam van de node zijn. Pas de inventory aan, of de hostnaam van de node. |
| `Check the required inventory settings` faalt | `ansible_user` of `metallb_ip_range` ontbreekt in je inventory. |
| `Check the DNS name of the Kubernetes API` faalt | Nieuw cluster: zet `k8s_control_plane_endpoint` in je inventory, een DNS-naam zonder poort die niet de naam van een node is (stap 3). |
| `Check that the Kubernetes and CRI-O versions match` faalt | Geef `k8s_version` en `k8s_crio_version` dezelfde minor-versie, bijvoorbeeld allebei `v1.36`. |
| `Check that the installed Kubernetes version matches k8s_version` faalt | `k8s_version` wijkt af van de versie die op de node draait. Gebruik voor een draaiend cluster `upgrade-kubernetes.yml` (stap 7). |
| `Check that the control-plane node runs Raspberry Pi OS 13 (Trixie) or newer` faalt | De modules van `kubernetes.core` hebben `python3-kubernetes` 24.2 of nieuwer nodig, en dat heeft Bookworm niet. Installeer Trixie op de control-plane-node. |
| `Check that the target is the same or the next minor version` faalt (upgrade) | Kubernetes kan maar één minor-versie tegelijk omhoog. Zet `k8s_version` en `k8s_crio_version` op de volgende minor-versie en draai het playbook één keer per minor-versie. |
| `Check that swap is off` faalt | Op Trixie moet `/etc/rpi/swap.conf.d/90-disable-swap.conf` bestaan. Controleer met `swapon --show` en draai het playbook opnieuw. |
| `Stop when the cluster does not exist yet` faalt | Je hebt alleen de workers gedraaid (`--limit`). Draai eerst `site.yml` voor het hele cluster. |
| `Join the cluster` faalt, de uitvoer is verborgen | Het join-commando bevat een geheim token en wordt daarom verborgen. Draai opnieuw met `-e show_secrets=true` om de fout te zien. |
| Een service blijft op `<pending>` voor een extern IP | MetalLB heeft geen vrij adres: controleer `metallb_ip_range` en `kubectl -n metallb-system get ipaddresspool`. |
| `Stop when the preflight check found errors` | Lees de `error:`-lijsten in de uitvoer van de preflight-check; meestal ontbreekt een pakket of `iscsid` op een node. Waarschuwingen (`warn:`) worden getoond, maar stoppen de run niet. De fout `nfs is not loaded` wordt genegeerd als `nfs` in de kernel van elke node is ingebouwd (zoals bij Raspberry Pi OS): het staat dan nooit in `lsmod`, maar NFS werkt wel. |
| `update.yml` of `upgrade-kubernetes.yml` stopt bij het drainen | Een pod kan niet verhuizen, vaak door een PodDisruptionBudget of een Longhorn-volume waarvan de laatste replica op deze node staat. De node blijft gecordond: los de oorzaak op en draai `update.yml` opnieuw, of `kubectl uncordon <node>`. |
| `Check the Argo CD settings` faalt | Zet `argocd_ip` in je inventory (stap 8). |
| `Check that the stored admin password is still valid` faalt | Je hebt het admin-wachtwoord gewijzigd, maar de secret met het eerste wachtwoord bestaat nog. Controleer of je met je eigen wachtwoord kunt inloggen, verwijder `argocd-initial-admin-secret` en `local/argocd-admin-<naam inventory>.txt` (stap 8) en draai `argocd.yml` opnieuw. |
| `Test: the root Application and all apps are Healthy` faalt | De melding toont de status van elke app: kijk naar de eerste die niet Healthy is. Helemaal geen apps: deploy key niet toegevoegd in GitHub, verkeerde `argocd_git_repo_url`, of de map `clusters/<naam inventory>/` ontbreekt. |
| Je hebt een oplossing in `clusters/<cluster>/` gepusht, maar `root` blijft op *Syncing* staan | Hij wacht nog op de app die niet Healthy is, met de oude commit. In de webinterface van Argo CD: open `root`, klik bovenaan op de lopende sync (*Syncing*) en dan op *Terminate*; daarna wordt de nieuwe commit opgepakt. |
| `Test: the web UI service has address ...` faalt | `argocd_ip` ligt niet in `metallb_ip_range`, of een andere service gebruikt het al. |
| `Check that the cluster does not have another key` faalt | De sleutel in `local/sealed-secrets/` ontbreekt of is anders dan die in het cluster. Zet `<cluster>.key` terug uit je backup (stap 10). |
| USB-SSD valt weg | Gebruik de officiële voeding, of een adapter met eigen voeding. |

## Versies wijzigen

Overschrijf de versies in je inventory, of pas ze aan in de defaults van de rollen (zie de tabel bovenaan). Houd `k8s_version` en `k8s_crio_version` op dezelfde minor-versie (de playbooks controleren dit) en controleer de compatibiliteitsinformatie van Calico, MetalLB en Longhorn voor de Kubernetes-versie.

- **Nieuw cluster:** `site.yml` installeert de ingestelde versies.
- **Draaiend cluster, Kubernetes en CRI-O:** `upgrade-kubernetes.yml` (stap 7).
- **Draaiend cluster, add-ons:** pas de versie van de add-on aan en draai `site.yml`, nadat je de upgrade-informatie van die add-on hebt gelezen.

## Roadmap

- [x] De `kubectl`-commando's vervangen door de collection `kubernetes.core` (Python Kubernetes-client)
- [x] Playbook om Kubernetes zelf te upgraden (`upgrade-kubernetes.yml`)
- [x] Rollen met defaults die je in de inventory kunt overschrijven
- [x] OS-updates node voor node (`update.yml`)
- [x] Overbodige stappen en vaste wachttijden verwijderd
- [x] Onderdelen die al gedaan zijn worden overgeslagen
- [x] Argo CD als apart playbook (`argocd.yml`)
- [x] Argo CD koppelen aan een Git-repository (GitOps)
- [x] Root-CA voor cert-manager (`cluster-ca.yml`)
- [x] Sleutel voor Sealed Secrets (`sealed-secrets-key.yml`)

## Licentie

[MIT](LICENSE)
