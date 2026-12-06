# Cybersecurity Homelab Dokumentation

> **Grundprinzip der Architektur:** Das gesamte Cybersecurity-Lab (`200–201`) ist über eine isolierte Linux-Bridge (`vmbr1`) vollständig vom Heimnetz (`vmbr0`) und vom Internet getrennt. Der Zugriff erfolgt ausschließlich verschlüsselt über ein dediziertes WireGuard-Gateway (`CT 205`) aus einer Kali-Linux-VM.

---

## 1. Host-System

| Parameter         | Wert                                                                 |
| ----------------- | -------------------------------------------------------------------- |
| **Hardware**      | Mini-PC (AMD Ryzen, 32 GB RAM)                                       |
| **Hypervisor**    | Proxmox VE 9.2                                                       |
| **Kernel-Module** | `wireguard` dauerhaft aktiv via `/etc/modules-load.d/wireguard.conf` |

---

## 2. Netzwerk-Topologie

```mermaid
flowchart TB
    subgraph Laptop["💻 Client"]
        Kali["Kali Linux VM (NAT)\nWireGuard: 10.99.0.2/32"]
    end

    subgraph Proxmox["🖥️ Proxmox Host (pve)"]
        subgraph LAN["vmbr0 – Heimnetz"]
            CT205_0["CT 205: lab-vpn (eth0)\nStatische LAN-IP :51820/UDP"]
        end

        subgraph Gateway["WireGuard & Firewall (CT 205)"]
            WG["wg0 (10.99.0.1/24)\niptables: FORWARD DROP\nnur wg0 ↔ eth1 erlaubt"]
        end

        subgraph Lab["vmbr1 – Isoliertes Lab (10.10.10.0/24 / Kein Internet)"]
            CT205_1["CT 205 (eth1)\nGateway: 10.10.10.1"]
            VM200["VM 200: Wazuh SIEM 4.14\n10.10.10.10 (HTTPS / :1514)"]
            VM201["VM 201: OWASP Juice Shop\n10.10.10.20\nNginx :80 → Docker :3000\n+ Wazuh Agent"]
        end
    end

    Kali == "WireGuard-Tunnel (UDP 51820)" ==> CT205_0
    CT205_0 --- WG --- CT205_1
    CT205_1 <--> VM200
    CT205_1 <--> VM201
    VM201 -- "Nginx & System-Logs (TCP 1514)" --> VM200
```

---

## 3. Lab-Inventar (`200–205` auf `vmbr1`)

| ID | Name | Typ / OS | Ressourcen | IP-Adresse(n) | Wichtige Dienste & Ports |
|---|---|---|---|---|---|
| **205** | `lab-vpn` | LXC (Debian 13) | 1 vCPU, 512 MB, 4 GB | `eth0`: `[LAN-IP]` (statisch)<br>`eth1`: `10.10.10.1/24`<br>`wg0`: `10.99.0.1/24` | WireGuard-Server (`51820/UDP`), `iptables`-Isolation zwischen `vmbr0` und `vmbr1` |
| **200** | `wazuh-siem` | VM (Ubuntu 24.04) | 4 vCPU, 8 GB, 50 GB | `10.10.10.10/24` (GW `.1`) | Wazuh 4.14 All-in-One, Web-UI `https://10.10.10.10`, Agent-Port `1514/TCP` |
| **201** | `juice-shop` | VM (Ubuntu 24.04) | 2 vCPU, 2 GB, 20 GB | `10.10.10.20/24` (GW `.1`) | Docker `bkimminich/juice-shop` (`127.0.0.1:3000`), Nginx Proxy (`:80`), Wazuh-Agent 4.14 |

---

## 4. Sicherheits- & Logging-Konfiguration

### WireGuard & Netzwerk-Isolation (`CT 205`)
* **Routing:** `net.ipv4.ip_forward = 1` in `/etc/sysctl.d/99-wg.conf`.
* **Firewall (`wg0.conf`):** Standard-Policy `FORWARD DROP`; explizit erlaubt sind ausschließlich Pakete zwischen `wg0` und `eth1`. Direkter Zugriff von `vmbr1` auf den VPN-Container selbst (`INPUT -i eth1`) wird bis auf ICMP blockiert.
* **Client-Config (Kali):** Gespeichert auf Kali unter `/etc/wireguard/lab.conf` (`chmod 600`).
* **Split-Tunnel:** `AllowedIPs = 10.10.10.0/24, 10.99.0.0/24` – nur Lab-Traffic läuft durch den Tunnel.

### Logging-Pipeline (`VM 201` → `VM 200`)
1. Angriffe treffen auf **Nginx (Port 80)** auf `10.10.10.20`.
2. Nginx protokolliert jede HTTP-Anfrage in `/var/log/nginx/access.log` & `error.log` und leitet lokal an **OWASP Juice Shop (`127.0.0.1:3000`)** weiter.
3. Der **Wazuh-Agent 4.14** liest beide Nginx-Logs aus (`/var/ossec/etc/ossec.conf`) und sendet sie an den **Wazuh-Manager (`10.10.10.10`)**.
4. **Wazuh** korreliert Angriffe (z. B. SQLi, XSS, Path Traversal, Scanner) mit dem Regelwerk und **MITRE ATT&CK** im Dashboard.

---

## 5. Betriebs- & Diagnosebefehle (Cheat Sheet)

### Lab-Zugriff & Alert-Tests (Kali-VM)
```bash
# VPN-Tunnel einschalten / ausschalten
sudo wg-quick up lab
sudo wg-quick down lab

# Tunnel-Status & Handshake prüfen
sudo wg show

# Schneller SIEM-Alert-Test (SQLi & Path Traversal)
curl -s "[http://10.10.10.20/rest/products/search?q=1%27%20UNION%20SELECT%201,2,3--](http://10.10.10.20/rest/products/search?q=1%27%20UNION%20SELECT%201,2,3--)" > /dev/null
curl -s "[http://10.10.10.20/?file=../../../../etc/passwd](http://10.10.10.20/?file=../../../../etc/passwd)" > /dev/null
```

### Proxmox-Host (`pve` Shell)
```bash
# Juice Shop auf sauberen Ausgangszustand zurücksetzen
qm rollback 201 clean-install

# Erreichbarkeit der isolierten Lab-VMs über CT 205 prüfen
pct exec 205 -- ping -c 2 10.10.10.10
pct exec 205 -- ping -c 2 10.10.10.20
```

### Wazuh-Diagnose (`VM 200` / `VM 201`)
```bash
# VM 200: Dienststatus & verbundene Agents prüfen
sudo systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard
sudo /var/ossec/bin/agent_control -l

# VM 201: Prüfen, ob Nginx-Logs eingelesen werden
sudo grep -i "nginx" /var/ossec/logs/ossec.log | tail -n 5
```

---

## 6. Pentesting- & SIEM-Übungslog


| Datum      | Ziel / Endpunkt                 | Technik / Payload          | Erfolg? | Wazuh Rule ID & Level | MITRE ATT&CK | Notizen / Erkennungslücken            |
| ---------- | ------------------------------- | -------------------------- | ------- | --------------------- | ------------ | ------------------------------------- |
| 2026-11-23 | `/rest/products/search`         | Test-SQLi (`UNION SELECT`) | Test    | `31103` (Lvl 6)       | `T1190`      | Initialer Funktionstest erfolgreich   |
| 2026-11-23 | `/?file=../../../../etc/passwd` | Path Traversal             | Test    | `31104` (Lvl 6)       | `T1190`      | Im Dashboard mit `10.99.0.2` sichtbar |

---

## 7. Nächste Ausbaustufen (Roadmap)
- [ ] OWASP-Juice-Shop-Scoreboard-Durchlauf starten und eigene Wazuh-Erkennungsregeln (Custom Rules) schreiben
- [ ] Erweiterung des Labs um weitere Zielsysteme (z. B. Active Directory / Windows-Client mit Sysmon)
