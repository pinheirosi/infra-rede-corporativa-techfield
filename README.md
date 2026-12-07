# 🏢 Infraestrutura Corporativa — Projeto Rede TechField

Implantação, documentação e monitoramento de uma rede corporativa completa em rack físico de 44U, integrando roteamento avançado, segmentação por VLANs, virtualização de servidores, controle de domínio e portal web interativo.

🌐 **Acesse a o site que esta rodando dentro dessa infraestrutura local** https://techfield.pages.dev/ [techfield.pages.dev](https://pages.dev)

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
