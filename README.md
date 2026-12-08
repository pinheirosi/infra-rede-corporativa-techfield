# 🏢 Infraestrutura Corporativa — Projeto Rede TechField

Implantação, documentação e monitoramento de uma rede corporativa completa em rack físico de 44U, integrando roteamento avançado, segmentação por VLANs, virtualização de servidores, controle de domínio e portal web interativo.

🌐 **Acesse a o site que esta rodando dentro dessa infraestrutura local**  https://techfield.pages.dev/

---

## 🏗️ Visão Geral da Arquitetura

A infraestrutura atende quatro setores corporativos (**Recepção, Administração, RH e TI**), uma rede isolada de **Visitantes** e uma sala de **Servidores (VLAN 60)** protegida por firewall de borda.

* **Roteador Core:** MikroTik RB4011iGS+ (`MK-CORE` - RouterOS 7.20.8)
* **Switches Gerenciáveis:** 2x TP-Link TL-SG3428 (`SW1` e `SW2` - 24 portas Gigabit)
* **Servidor Físico:** Dell PowerEdge R360 (Intel Xeon 6353P, 32 GB RAM, RAID 3,6 TB) com **Proxmox VE 9.2.2**
* **Estações de Trabalho:** 25 computadores ingressados no domínio `techfield.test` (`LAB-REDES-01` a `25`)
* **Cabeamento Estruturado:** Padrão T568A (Cat6) com patch panels de 24 portas e identificação normalizada (`R01-PP01-15-V30`)

---

## 🌐 Segmentação de Rede (VLANs)

| VLAN | Setor / Função | Sub-rede | Gateway | Servidor DHCP |
| :--- | :--- | :--- | :--- | :--- |
| **10** | Recepção | `192.168.10.0/24` | `.1` (MikroTik) | Windows Server (via Relay) |
| **20** | Administração | `192.168.20.0/24` | `.1` (MikroTik) | Windows Server (via Relay) |
| **30** | RH | `192.168.30.0/24` | `.1` (MikroTik) | Windows Server (via Relay) |
| **40** | TI | `192.168.40.0/24` | `.1` (MikroTik) | Windows Server (via Relay) |
| **50** | Visitantes (Wi-Fi) | `192.168.50.0/24` | `.1` (MikroTik) | Windows Server (DNS `8.8.8.8`) |
| **60** | Servidores | `192.168.60.0/27` | `.1` (pfSense) | pfSense (`.10` a `.25` - Bancada) |
| **99** | Gerência | `192.168.99.0/24` | `.1` (MikroTik) | IP Fixo |
| **254** | Trânsito (MK ↔ pfSense) | `192.168.254.0/30` | `.1` / `.2` | IP Fixo |

---

## 🖥️ Servidores Virtualizados (Proxmox VE)

| VM ID | Hostname | Sistema Operacional | IP Fixo | Serviços Principais |
| :--- | :--- | :--- | :--- | :--- |
| **102** | `PFS-LAB` | pfSense 2.9.0 | `192.168.60.1` | Firewall da VLAN 60, regras WAN e controle de acesso |
| **101** | `WS-AD01` | Windows Server 2025 | `192.168.60.2` | Active Directory (`techfield.test`), DNS, DHCP, GPOs e File Server |
| **100** | `UB-ZABBIX` | Ubuntu Server 26.04 | `192.168.60.3` | Zabbix 7.4 + MariaDB + Grafana 13.3 (8 hosts monitorados) |
| **103** | `UB-WEB01` | Ubuntu Server 26.04 | `192.168.60.4` | NGINX, PHP 8.5, MySQL e Portal Web Interno (`web.techfield.test`) |

---

## 📂 Estrutura do Repositório
* **`docs/`**: Documentação técnica operacional, guia de implantação e evidências de testes.
* **`configs/`**: Arquivos de configuração sanitizados do MikroTik e Switches TP-Link.
* **`web-portal/`**: Código-fonte do portal interativo de arquitetura e simulação de pacotes.
---

## 📸 Galeria de Evidências (Implantação Física e Lógica)

### Rack Físico Final (44U)
<img src="docs/evidencias-prints/O%20rack%20como%20est%C3%A1%20hoje-%20roteador%20e%20Wi-Fi%20no%20topo,%20patch%20panels,%20organizadores,%20os%20dois%20switches%20e%20o%20servidor%20Dell.png" alt="Rack Físico Final" width="600">

### Ambiente Virtualizado (Proxmox VE — 4 VMs Ativas)
<img src="docs/evidencias-prints/O%20Proxmox%20com%20as%20quatro%20m%C3%A1quinas%20virtuais%20ligadas-%20Zabbix,%20Windows%20Server,%20pfSense%20e%20o%20servidor%20deste%20site.png" alt="Proxmox VMs" width="600">

### Segmentação de VLANs no MikroTik
<img src="docs/evidencias-prints/O%20MikroTik%20com%20uma%20rede%20(VLAN)%20para%20cada%20setor%20Recep%C3%A7%C3%A3o,%20Administra%C3%A7%C3%A3o,%20RH,%20TI,%20Visitantes,%20Ger%C3%AAncia%20e%20a%20liga%C3%A7%C3%A3o%20com%20o%20pfSense.png" alt="VLANs MikroTik" width="600">

*(Veja todas as 26 evidências e testes completos na pasta [`docs/evidencias-prints/`](docs/evidencias-prints/))*
