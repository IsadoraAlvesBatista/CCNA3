# CCNA3

Continuação do CCNA2 (SRWE). As bases de configuração são os ficheiros por equipamento de Zagreb, Pula e Split. Este README regista **o que muda no CCNA3** e o **plano de endereçamento completo e atualizado**.

> **Configs finais para colar:** ficheiros `FINAL` de cada pasta (Zagreb, Pula, Split) e `ansible/`. A ordem de configuração e as correções a este README estão em [ORDEM.md](ORDEM.md). Onde o README e os `FINAL` diferirem, valem os `FINAL`.

## Índice

1. [Visão geral](#visão-geral)
2. [VLANs](#vlans)
3. [Parte 1: Clear Configs and Reload the Equipment](#parte-1-clear-configs-and-reload-the-equipment)
4. [Parte 2: Reload Configurations From the Previous Deployment](#parte-2-reload-configurations-from-the-previous-deployment-srwe)
5. [Parte 3: Change Interface Configuration](#parte-3-change-interface-configuration-2-pontos)
    - [Step 1: Subnetting](#step-1-subnetting)
    - [Step 2: Interface addressing](#step-2-interface-addressing)
    - [Step 3: Nova rede de voz (VLAN 40)](#step-3-nova-rede-de-voz-vlan-40-voip)
    - [Comandos](#comandos)
    - [Rotas estáticas ajustadas aos túneis](#rotas-estáticas-ajustadas-aos-túneis)
    - [Notas](#notas)
6. [Parte 4: Configure and Verify IPsec VPN Tunnels](#parte-4-configure-and-verify-ipsec-vpn-tunnels)
7. [Parte 5: Configure Routing](#parte-5-configure-routing)
8. [Parte 6: Configure Static and Dynamic NAT](#parte-6-configure-static-and-dynamic-nat)
9. [Parte 7: Deploy Telephony Services](#parte-7-deploy-telephony-services)
10. [Parte 8: Implement NTP](#parte-8-implement-ntp)
11. [Parte 9: Implement Syslog and SNMP](#parte-9-implement-syslog-and-snmp)
12. [Parte 10: Restrict Accesses](#parte-10-restrict-accesses)
---

## Visão geral

| Localização | Bloco IPv4 | Bloco IPv6 | Equipamentos |
|---|---|---|---|
| Zagreb | 172.20.0.0/21 | 2001:A::/61 | RT1-Zg, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-SRV, WLC1-Zg, AP1-Zg, PCA, PCB |
| Pula | 172.20.8.0/22 | 2001:B::/61 | RT1-Pl, SW1-Pl, AP1-Pl, PCC |
| Split | 172.20.12.0/23 | 2001:C::/61 | RT1-St, SW1-St, AP1-St, PCD |
| Túneis (ex-ligações) | 10.0.0.0/28 (3 x /30) | link-local | RT1-Zg, RT1-Pl, RT1-St |

**O que muda face ao CCNA2**

- A ligação entre localizações deixa de ser feita por subinterfaces VLAN 102/103/203 no SW0. Passa a haver **Internet por DHCP na Gig0/2** de cada router e **túneis** (`Tunnel102`, `Tunnel103`, `Tunnel203`) com os endereços 10.0.0.x.
- Em Pula e Split a rede **Design** passa a ser **VoIP (VLAN 40)**, numa subinterface `Gig0/1.40`. As loopbacks Design desaparecem.
- A rede **Guests-St** passa a **/27** (estava /26 e sobrepunha-se às redes APs e Management).

## VLANs

| VLAN | Nome | Onde existe |
|---|---|---|
| 5 | APs | Todas as localizações |
| 6 | MANAGEMENT | Todas as localizações |
| 7 | NATIVE | Todos os switches (native dos trunks) |
| 10 | SERVERS | Zagreb |
| 20 | ADMINISTRATION | Zagreb |
| 30 | STAFF | Todas as localizações |
| 40 | VOIP | Zagreb e, a partir do CCNA3, Pula e Split |
| 50 | WIRELESS | Todas as localizações |
| 60 | GUESTS | Todas as localizações |
| 99 | BLACKHOLE | Portas não usadas |

---

## Parte 1: Clear Configs and Reload the Equipment

| Tarefa | Comando IOS |
|---|---|
| Apagar a startup-config nos Routers | `erase startup-config` (ou `write erase`) |
| Reiniciar os Routers | `reload` |
| Apagar a startup-config nos Switches | `erase startup-config` |
| Apagar o vlan.dat nos Switches | `delete flash:vlan.dat` |
| Reiniciar os Switches | `reload` |
| Verificar o SDM Template dos Switches | `show sdm prefer` |
| Limpar a config da WLC | `clear config` (confirmar com `y`), depois `reset system` (responder `n` ao guardar) |
| Limpar a config dos APs | `capwap ap erase all`, depois `reload` |

### Routers (RT1-Zg, RT1-Pl, RT1-St)

```
Router# erase startup-config
Router# reload
```

Responde `confirm` ao erase e `no` se perguntar para guardar alterações antes do reload.

### Switches (4x 2960 e 2x multilayer)

```
Switch# erase startup-config
Switch# delete flash:vlan.dat
Switch# reload
Switch# show sdm prefer
```

Confirma o nome do ficheiro com `dir flash:` antes. Se o vlan.dat não existir, dá erro e não há problema.

### WLC (CLI, 2100/2500)

```
(Cisco Controller) > clear config
Are you sure you want to clear the configuration? (y/n) y
(Cisco Controller) > reset system
Would you like to save them now? (y/N) n
```

### APs (1702)

```
AP# capwap ap erase all
AP# reload
```

Alternativa: reset físico, carregando no botão MODE enquanto liga o AP, durante cerca de 20 s.

---

## Parte 2: Reload Configurations From the Previous Deployment (SRWE)

> **Total: 2 pontos**
>
> Esta parte não tem comandos novos. Consiste em carregar as configurações que fizeram no CCNA2 (SRWE) em todos os equipamentos antes de começar as alterações do CCNA3.

### Como proceder

1. Abrir o ficheiro Packet Tracer do CCNA2 finalizado e exportar a configuração de cada equipamento (ou abrir o `.pka` do CCNA3 que já inclui as configs do SRWE carregadas).
2. Verificar que todos os equipamentos têm as suas configurações do CCNA2:

```cisco
show running-config
show ip interface brief
show vlan brief          ! nos switches
```

3. Confirmar a conectividade básica dentro de cada localização antes de avançar para a Parte 3.

> **Nota:** se o enunciado fornecer um ficheiro `.pka` já com as configs do SRWE, basta abri-lo e confirmar que tudo está carregado. Não é preciso copiar manualmente.

---

# Parte 3: Change Interface Configuration (2 pontos)

## Step 1: Subnetting

### Ligações entre localizações (agora túneis)

Os endereços usados nas ligações entre localizações passam a ser usados nos túneis IPsec.

| Túnel | Subnet | Prefixo | Ponta A | Ponta B |
|---|---|---|---|---|
| Zagreb-Pula (Tunnel102) | 10.0.0.0 | /30 | RT1-Zg 10.0.0.1 | RT1-Pl 10.0.0.2 |
| Zagreb-Split (Tunnel103) | 10.0.0.4 | /30 | RT1-Zg 10.0.0.5 | RT1-St 10.0.0.6 |
| Pula-Split (Tunnel203) | 10.0.0.8 | /30 | RT1-Pl 10.0.0.9 | RT1-St 10.0.0.10 |

### Zagreb (172.20.0.0/21 | 2001:A::/61)

| Rede | Hosts | VLAN | IPv4 Subnet | Prefix | IPv6 Subnet |
|---|---|---|---|---|---|
| VoIP | 500 | 40 | 172.20.0.0 | /23 | 2001:A::/64 |
| Wireless-Zg | 500 | 50 | 172.20.2.0 | /23 | 2001:A:0:1::/64 |
| Administration | 250 | 20 | 172.20.4.0 | /24 | 2001:A:0:2::/64 |
| Staff | 250 | 30 | 172.20.5.0 | /24 | 2001:A:0:3::/64 |
| Guests-Zg | 250 | 60 | 172.20.6.0 | /24 | 2001:A:0:4::/64 |
| Management | 30 | 6 | 172.20.7.0 | /27 | 2001:A:0:5::/64 |
| Servers | 30 | 10 | 172.20.7.32 | /27 | 2001:A:0:6::/64 |
| APs | 30 | 5 | 172.20.7.64 | /27 | 2001:A:0:7::/64 |
| To MLS1 | 2 | - | 172.20.7.96 | /30 | link-local |
| To MLS2 | 2 | - | 172.20.7.100 | /30 | link-local |
| Free Space | - | - | 172.20.7.104 (/29), 172.20.7.112 (/28), 172.20.7.128 (/25) | - | - |

### Pula (172.20.8.0/22 | 2001:B::/61)

| Rede | Hosts | VLAN / Interface | IPv4 Subnet | Prefix | IPv6 Subnet |
|---|---|---|---|---|---|
| Engineering | 250 | Lo0 | 172.20.8.0 | /24 | 2001:B::/64 |
| Wireless-Pl | 250 | 50 | 172.20.9.0 | /24 | 2001:B:0:1::/64 |
| Communication | 100 | Lo1 | 172.20.10.0 | /25 | 2001:B:0:2::/64 |
| Staff | 100 | 30 | 172.20.10.128 | /25 | 2001:B:0:3::/64 |
| Guests-Pl | 50 | 60 | 172.20.11.0 | /26 | 2001:B:0:4::/64 |
| **VoIP (ex-Design)** | 25 | **40** | 172.20.11.64 | /27 | 2001:B:0:5::/64 |
| APs | 6 | 5 | 172.20.11.96 | /29 | 2001:B:0:6::/64 |
| Management | 6 | 6 | 172.20.11.104 | /29 | 2001:B:0:7::/64 |
| Free Space | - | - | 172.20.11.112 (/28), 172.20.11.128 (/25) | - | - |

### Split (172.20.12.0/23 | 2001:C::/61)

### Correção ao endereçamento de Split

A rede **Guests-St** estava em `172.20.13.192/26` (.192 a .255), o que se sobrepunha às redes APs e Management. Para 30 hosts, o correto é **/27**.

| Rede | Hosts | VLAN / Interface | IPv4 Subnet | Prefix | IPv6 Subnet |
|---|---|---|---|---|---|
| Staff | 100 | 30 | 172.20.12.0 | /25 | 2001:C::/64 |
| Wireless-St | 100 | 50 | 172.20.12.128 | /25 | 2001:C:0:1::/64 |
| Multimedia | 50 | Lo0 | 172.20.13.0 | /26 | 2001:C:0:2::/64 |
| **VoIP (ex-Design)** | 50 | **40** | 172.20.13.64 | /26 | 2001:C:0:3::/64 |
| Communication | 50 | Lo2 | 172.20.13.128 | /26 | 2001:C:0:4::/64 |
| Guests-St | 30 | 60 | 172.20.13.192 | **/27** | 2001:C:0:5::/64 |
| APs | 6 | 5 | 172.20.13.224 | /29 | 2001:C:0:6::/64 |
| Management | 6 | 6 | 172.20.13.232 | /29 | 2001:C:0:7::/64 |
| Free Space | - | - | 172.20.13.240 | /28 | - |

## Step 2: Interface addressing

As subinterfaces Gig0/2.102, .103 e .203 desaparecem. As Gig0/2 passam a DHCP e os endereços 10.0.0.x passam para as interfaces Tunnel. Os link-locals duplicados foram corrigidos (cada lado de um link tem um valor diferente).

### Zagreb

#### RT1-Zg

| Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|
| Gig0/0 | 172.20.7.97 | /30 | FE80::1:1 (link-local) | To MLS1-Zg | N/A |
| Gig0/1 | 172.20.7.101 | /30 | FE80::1:4 (link-local) | To MLS2-Zg | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | Internet Connection | N/A |
| Tunnel102 | 10.0.0.1 | /30 | FE80::1:2 (link-local) | Tunnel to RT1-Pl | N/A |
| Tunnel103 | 10.0.0.5 | /30 | FE80::1:3 (link-local) | Tunnel to RT1-St | N/A |

#### MLS1-Zg e MLS2-Zg (routed ports)

| Device | Interface | IPv4 | Prefix | IPv6 (link-local) | Description | Gateway |
|---|---|---|---|---|---|---|
| MLS1-Zg | Gig1/0/1 | 172.20.7.98 | /30 | FE80::11 | Connection to RT1-Zg | 172.20.7.97 |
| MLS2-Zg | Fa0/1 (3560) | 172.20.7.102 | /30 | FE80::22 | Connection to RT1-Zg | 172.20.7.101 |

#### MLS1-Zg / MLS2-Zg: SVIs e HSRP

| VLAN | Nome | MLS1 IPv4 | MLS2 IPv4 | vIP HSRP (IPv4) | Máscara | MLS1 IPv6 | MLS2 IPv6 | HSRP ativo |
|---|---|---|---|---|---|---|---|---|
| 5 | APs | 172.20.7.65 | 172.20.7.66 | 172.20.7.67 | /27 | 2001:A:0:7::1/64 | 2001:A:0:7::2/64 | MLS1 |
| 6 | Management | 172.20.7.1 | 172.20.7.2 | 172.20.7.3 | /27 | 2001:A:0:5::1/64 | 2001:A:0:5::2/64 | MLS1 |
| 10 | Servers | 172.20.7.33 | 172.20.7.34 | 172.20.7.35 | /27 | 2001:A:0:6::1/64 | 2001:A:0:6::2/64 | MLS1 |
| 20 | Administration | 172.20.4.1 | 172.20.4.2 | 172.20.4.3 | /24 | 2001:A:0:2::1/64 | 2001:A:0:2::2/64 | MLS1 |
| 30 | Staff | 172.20.5.1 | 172.20.5.2 | 172.20.5.3 | /24 | 2001:A:0:3::1/64 | 2001:A:0:3::2/64 | MLS1 |
| 40 | VoIP | 172.20.0.1 | 172.20.0.2 | 172.20.0.3 | /23 | 2001:A::1/64 | 2001:A::2/64 | MLS2 |
| 50 | Wireless-Zg | 172.20.2.1 | 172.20.2.2 | 172.20.2.3 | /23 | 2001:A:0:1::1/64 | 2001:A:0:1::2/64 | MLS2 |
| 60 | Guests-Zg | 172.20.6.1 | 172.20.6.2 | 172.20.6.3 | /24 | 2001:A:0:4::1/64 | 2001:A:0:4::2/64 | MLS2 |

O HSRP é só IPv4. Link-locals das SVIs: MLS1 `FE80::1:<VLAN>`, MLS2 `FE80::2:<VLAN>`.

#### Restantes equipamentos de Zagreb

| Device | Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|---|
| SW1-Zg | VLAN 6 | 172.20.7.4 | /27 | 2001:A:0:5::4/64 (FE80::4) | Management | 172.20.7.3 |
| SW2-Zg | VLAN 6 | 172.20.7.5 | /27 | 2001:A:0:5::5/64 (FE80::5) | Management | 172.20.7.3 |
| DHCP-SRV | Gig0/0 | 172.20.7.36 | /27 | 2001:A:0:6::5/64 (FE80::36) | Servers VLAN 10 | 172.20.7.35 / 2001:A:0:6::1 |
| WLC1-Zg | Management | 172.20.7.6 | /27 | N/A | Management | 172.20.7.3 |
| WLC1-Zg | wireless-zg (VLAN 50) | 172.20.2.4 | /23 | N/A | Wireless-Zg | 172.20.2.3 |
| WLC1-Zg | guests-zg (VLAN 60) | 172.20.6.4 | /24 | N/A | Guests-Zg | 172.20.6.3 |
| AP1-Zg | Fa1 | 172.20.7.68 | /27 | N/A | APs | 172.20.7.67 |
| PCA / PCB | - | DHCP | - | DHCP / SLAAC | Hosts com fios (VLAN 20/30) | vIP da VLAN |

### Pula

#### RT1-Pl

| Interface | IPv4 | Prefix | IPv6 | Link-local | Description | Gateway |
|---|---|---|---|---|---|---|
| Gig0/1.5 | 172.20.11.97 | /29 | 2001:B:0:6::1/64 | FE80::5 | APs VLAN 5 | N/A |
| Gig0/1.6 | 172.20.11.105 | /29 | 2001:B:0:7::1/64 | FE80::6 | Management VLAN 6 | N/A |
| Gig0/1.30 | 172.20.10.129 | /25 | 2001:B:0:3::1/64 | FE80::30 | Staff VLAN 30 | N/A |
| **Gig0/1.40** | **172.20.11.65** | **/27** | **2001:B:0:5::1/64** | FE80::40 | **VoIP VLAN 40** | N/A |
| Gig0/1.50 | 172.20.9.1 | /24 | 2001:B:0:1::1/64 | FE80::50 | Wireless-Pl VLAN 50 | N/A |
| Gig0/1.60 | 172.20.11.1 | /26 | 2001:B:0:4::1/64 | FE80::60 | Guests-Pl VLAN 60 | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | - | Internet Connection | N/A |
| Tunnel102 | 10.0.0.2 | /30 | - | FE80::2:1 | Tunnel to RT1-Zg | N/A |
| Tunnel203 | 10.0.0.9 | /30 | - | FE80::2:3 | Tunnel to RT1-St | N/A |
| Lo0 | 172.20.8.1 | /24 | 2001:B::1/64 | FE80::10 | Engineering | N/A |
| Lo1 | 172.20.10.1 | /25 | 2001:B:0:2::1/64 | FE80::11 | Communication | N/A |

Lo2 (Design) é removida.

#### Restantes equipamentos de Pula

| Device | Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|---|
| SW1-Pl | VLAN 6 | 172.20.11.106 | /29 | 2001:B:0:7::2/64 (FE80::2) | Management | 172.20.11.105 |
| AP1-Pl | Fa1 | 172.20.11.98 | /29 | N/A | APs | 172.20.11.97 |
| PCC | - | DHCP | - | DHCP / SLAAC | Host com fios (VLAN 30) | 172.20.10.129 |

### Split

#### RT1-St

| Interface | IPv4 | Prefix | IPv6 | Link-local | Description | Gateway |
|---|---|---|---|---|---|---|
| Gig0/1.5 | 172.20.13.225 | /29 | 2001:C:0:6::1/64 | FE80::5 | APs VLAN 5 | N/A |
| Gig0/1.6 | 172.20.13.233 | /29 | 2001:C:0:7::1/64 | FE80::6 | Management VLAN 6 | N/A |
| Gig0/1.30 | 172.20.12.1 | /25 | 2001:C::1/64 | FE80::30 | Staff VLAN 30 | N/A |
| **Gig0/1.40** | **172.20.13.65** | **/26** | **2001:C:0:3::1/64** | FE80::40 | **VoIP VLAN 40** | N/A |
| Gig0/1.50 | 172.20.12.129 | /25 | 2001:C:0:1::1/64 | FE80::50 | Wireless-St VLAN 50 | N/A |
| Gig0/1.60 | 172.20.13.193 | **/27** | 2001:C:0:5::1/64 | FE80::60 | Guests-St VLAN 60 | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | - | Internet Connection | N/A |
| Tunnel103 | 10.0.0.6 | /30 | - | FE80::3:1 | Tunnel to RT1-Zg | N/A |
| Tunnel203 | 10.0.0.10 | /30 | - | FE80::3:2 | Tunnel to RT1-Pl | N/A |
| Lo0 | 172.20.13.1 | /26 | 2001:C:0:2::1/64 | FE80::10 | Multimedia | N/A |
| Lo2 | 172.20.13.129 | /26 | 2001:C:0:4::1/64 | FE80::12 | Communication | N/A |

Lo1 (Design) é removida.

#### Restantes equipamentos de Split

| Device | Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|---|
| SW1-St | VLAN 6 | 172.20.13.234 | /29 | 2001:C:0:7::2/64 (FE80::2) | Management | 172.20.13.233 |
| AP1-St | Fa1 | 172.20.13.226 | /29 | N/A | APs | 172.20.13.225 |
| PCD | - | DHCP | - | DHCP / SLAAC | Host com fios (VLAN 30) | 172.20.12.1 |

### Resumo dos link-locals dos routers (sem duplicados)

| Router | Interface | Link-local |
|---|---|---|
| RT1-Zg | Gig0/0 | FE80::1:1 |
| RT1-Zg | Tunnel102 | FE80::1:2 |
| RT1-Zg | Tunnel103 | FE80::1:3 |
| RT1-Zg | Gig0/1 | FE80::1:4 |
| RT1-Pl | Tunnel102 | FE80::2:1 |
| RT1-Pl | Tunnel203 | FE80::2:3 |
| RT1-St | Tunnel103 | FE80::3:1 |
| RT1-St | Tunnel203 | FE80::3:2 |

## Step 3: Nova rede de voz (VLAN 40 VoIP)

O endereço da rede Design (simulada por loopback) passa para a VLAN 40, em Pula e Split. Primeiro remove-se a loopback, depois cria-se a subinterface, para não haver sobreposição de endereços.

## Comandos

### RT1-Zg

```
interface GigabitEthernet0/2
 ip address dhcp
 no shutdown
!
no interface GigabitEthernet0/2.102
no interface GigabitEthernet0/2.103
!
interface GigabitEthernet0/0
 ipv6 address FE80::1:1 link-local
!
interface GigabitEthernet0/1
 ipv6 address FE80::1:4 link-local
!
interface Tunnel102
 description Tunnel to RT1-Pl
 ip address 10.0.0.1 255.255.255.252
 ipv6 address FE80::1:2 link-local
!
interface Tunnel103
 description Tunnel to RT1-St
 ip address 10.0.0.5 255.255.255.252
 ipv6 address FE80::1:3 link-local
```

### RT1-Pl

```
interface GigabitEthernet0/2
 ip address dhcp
 no shutdown
!
no interface GigabitEthernet0/2.102
no interface GigabitEthernet0/2.203
!
interface Tunnel102
 description Tunnel to RT1-Zg
 ip address 10.0.0.2 255.255.255.252
 ipv6 address FE80::2:1 link-local
!
interface Tunnel203
 description Tunnel to RT1-St
 ip address 10.0.0.9 255.255.255.252
 ipv6 address FE80::2:3 link-local
!
interface Loopback0
 ipv6 address 2001:B::1/64
!
no interface Loopback2
!
interface GigabitEthernet0/1.40
 description VoIP VLAN 40
 encapsulation dot1Q 40
 ip address 172.20.11.65 255.255.255.224
 ipv6 address 2001:B:0:5::1/64
 ipv6 address FE80::40 link-local
```

### RT1-St

```
interface GigabitEthernet0/2
 ip address dhcp
 no shutdown
!
no interface GigabitEthernet0/2.103
no interface GigabitEthernet0/2.203
!
interface Tunnel103
 description Tunnel to RT1-Zg
 ip address 10.0.0.6 255.255.255.252
 ipv6 address FE80::3:1 link-local
!
interface Tunnel203
 description Tunnel to RT1-Pl
 ip address 10.0.0.10 255.255.255.252
 ipv6 address FE80::3:2 link-local
!
interface GigabitEthernet0/1.60
 ip address 172.20.13.193 255.255.255.224
!
no interface Loopback1
!
interface GigabitEthernet0/1.40
 description VoIP VLAN 40
 encapsulation dot1Q 40
 ip address 172.20.13.65 255.255.255.192
 ipv6 address 2001:C:0:3::1/64
 ipv6 address FE80::40 link-local
```

### SW1-Pl e SW1-St

```
vlan 40
 name VoIP
!
interface FastEthernet0/1
 switchport trunk allowed vlan add 40
!
interface FastEthernet0/X
 description IP Phone
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
```

Nos SW1-Pl e SW1-St o trunk para o router é a `Fa0/1` (como no CCNA2). Troca `Fa0/X` pela porta onde está ligado o IP phone. A VLAN 30 (Staff) é a VLAN de dados do PC ligado atrás do phone.

## Rotas estáticas ajustadas aos túneis

As rotas IPv4 mantêm-se (os next-hops 10.0.0.x são os mesmos, agora nos túneis). As rotas IPv6 deixam de poder usar as subinterfaces e os link-locals antigos: passam a sair pelos `Tunnel` e a apontar para os link-locals novos.

| Router | Destino | Primária | Backup (AD 200) |
|---|---|---|---|
| RT1-Zg | 2001:B::/61 (Pula) | Tunnel102 FE80::2:1 | Tunnel103 FE80::3:1 |
| RT1-Zg | 2001:C::/61 (Split) | Tunnel103 FE80::3:1 | Tunnel102 FE80::2:1 |
| RT1-Pl | 2001:A::/61 (Zagreb) | Tunnel102 FE80::1:2 | Tunnel203 FE80::3:2 |
| RT1-Pl | 2001:C::/61 (Split) | Tunnel203 FE80::3:2 | Tunnel102 FE80::1:2 |
| RT1-St | 2001:A::/61 (Zagreb) | Tunnel103 FE80::1:3 | Tunnel203 FE80::2:3 |
| RT1-St | 2001:B::/61 (Pula) | Tunnel203 FE80::2:3 | Tunnel103 FE80::1:3 |

Exemplo (RT1-Zg):

```
ipv6 route 2001:B::/61 Tunnel102 FE80::2:1
ipv6 route 2001:B::/61 Tunnel103 FE80::3:1 200
ipv6 route 2001:C::/61 Tunnel103 FE80::3:1
ipv6 route 2001:C::/61 Tunnel102 FE80::2:1 200
```

Como o RT1-Zg passou a ter `FE80::1:1` e `FE80::1:4` nas portas para os MLS, as rotas por defeito IPv6 dos MLS têm de apontar para esses valores (nos ficheiros do CCNA2 estavam `FE80::1` e `FE80::2`):

```
! MLS1-Zg
no ipv6 route ::/0 GigabitEthernet1/0/1 FE80::1
ipv6 route ::/0 GigabitEthernet1/0/1 FE80::1:1

! MLS2-Zg
no ipv6 route ::/0 FastEthernet0/1 FE80::2
ipv6 route ::/0 FastEthernet0/1 FE80::1:4
```

E, no RT1-Zg, as rotas IPv6 para os MLS (`FE80::11` e `FE80::22`) não mudam.

## Notas

- As interfaces Tunnel só ficam `up/up` depois de configurares `tunnel source` e `tunnel destination` na Parte 4.
- Como o endereço da Gig0/2 vem por DHCP, o `tunnel source` e o `crypto map` devem usar a interface `GigabitEthernet0/2`, e o ACL do crypto usa `permit gre host <ip local> host <ip remoto>` com os IPs que o DHCP atribuir.
- **Pendente por causa da VLAN 40 em Pula e Split:**
    - criar pools DHCPv4 e DHCPv6 de VoIP em RT1-Pl (172.20.11.64/27, gw 172.20.11.65) e RT1-St (172.20.13.64/26, gw 172.20.13.65), com `ipv6 dhcp server` e as flags `nd` na `Gig0/1.40`;
    - acrescentar `40` ao `ip dhcp snooping vlan` dos SW1-Pl e SW1-St;
    - atualizar os pools que apontavam para a rede Design, se existirem.
- No RT1-Pl e RT1-St os nomes `Gig0/1` (LAN) e `Gig0/2` (Internet) seguem este documento. Nos ficheiros do CCNA2 para o 4221 a LAN era `Gi0/0/1`: usa o mesmo nome que tens fisicamente.


---

# Parte 4: Configure and Verify IPsec VPN Tunnels

Esta secção configura os três túneis GRE protegidos por IPsec entre Zagreb, Pula e Split. Os endereços `10.0.0.x` são os endereços internos das interfaces Tunnel; os endereços públicos usados como peers são atribuídos por DHCP na `GigabitEthernet0/2`.

## Antes de configurar

Em cada router, executar:

```cisco
show ip interface brief
```

Anotar o endereço IPv4 de `GigabitEthernet0/2`:

| Placeholder | Router | Utilização |
|---|---|---|
| `<IP_PUBLICO_ZAGREB>` | RT1-Zg | Peer público de Zagreb |
| `<IP_PUBLICO_PULA>` | RT1-Pl | Peer público de Pula |
| `<IP_PUBLICO_SPLIT>` | RT1-St | Peer público de Split |

Substituir todos os placeholders pelos endereços realmente atribuídos por DHCP. Não usar os endereços `10.0.0.x` nesta substituição.

## RT1-Zg — Zagreb

```cisco
enable
configure terminal

crypto isakmp policy 100
 encr aes 128
 hash sha
 authentication pre-share
 group 5
exit

crypto isakmp key z4gr3bPvl4 address <IP_PUBLICO_PULA>
crypto isakmp key z4gr3b$pl1t address <IP_PUBLICO_SPLIT>

crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac

crypto map CROATIA 10 ipsec-isakmp
 set peer <IP_PUBLICO_PULA>
 set transform-set TSET
 match address VPN-ZG-PL
exit

crypto map CROATIA 20 ipsec-isakmp
 set peer <IP_PUBLICO_SPLIT>
 set transform-set TSET
 match address VPN-ZG-ST
exit

ip access-list extended VPN-ZG-PL
 permit gre host <IP_PUBLICO_ZAGREB> host <IP_PUBLICO_PULA>
exit

ip access-list extended VPN-ZG-ST
 permit gre host <IP_PUBLICO_ZAGREB> host <IP_PUBLICO_SPLIT>
exit

interface Tunnel102
 description Tunnel to RT1-Pl
 ip address 10.0.0.1 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_PULA>
 no shutdown
exit

interface Tunnel103
 description Tunnel to RT1-St
 ip address 10.0.0.5 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_SPLIT>
 no shutdown
exit

interface GigabitEthernet0/2
 crypto map CROATIA
 no shutdown
exit

end
write memory
```

## RT1-Pl — Pula

```cisco
enable
configure terminal

crypto isakmp policy 100
 encr aes 128
 hash sha
 authentication pre-share
 group 5
exit

crypto isakmp key z4gr3bPvl4 address <IP_PUBLICO_ZAGREB>
crypto isakmp key Pvl4$pl1t address <IP_PUBLICO_SPLIT>

crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac

crypto map CROATIA 10 ipsec-isakmp
 set peer <IP_PUBLICO_ZAGREB>
 set transform-set TSET
 match address VPN-PL-ZG
exit

crypto map CROATIA 20 ipsec-isakmp
 set peer <IP_PUBLICO_SPLIT>
 set transform-set TSET
 match address VPN-PL-ST
exit

ip access-list extended VPN-PL-ZG
 permit gre host <IP_PUBLICO_PULA> host <IP_PUBLICO_ZAGREB>
exit

ip access-list extended VPN-PL-ST
 permit gre host <IP_PUBLICO_PULA> host <IP_PUBLICO_SPLIT>
exit

interface Tunnel102
 description Tunnel to RT1-Zg
 ip address 10.0.0.2 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_ZAGREB>
 no shutdown
exit

interface Tunnel203
 description Tunnel to RT1-St
 ip address 10.0.0.9 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_SPLIT>
 no shutdown
exit

interface GigabitEthernet0/2
 crypto map CROATIA
 no shutdown
exit

end
write memory
```

## RT1-St — Split

```cisco
enable
configure terminal

crypto isakmp policy 100
 encr aes 128
 hash sha
 authentication pre-share
 group 5
exit

crypto isakmp key z4gr3b$pl1t address <IP_PUBLICO_ZAGREB>
crypto isakmp key Pvl4$pl1t address <IP_PUBLICO_PULA>

crypto ipsec transform-set TSET esp-aes 128 esp-sha-hmac

crypto map CROATIA 10 ipsec-isakmp
 set peer <IP_PUBLICO_ZAGREB>
 set transform-set TSET
 match address VPN-ST-ZG
exit

crypto map CROATIA 20 ipsec-isakmp
 set peer <IP_PUBLICO_PULA>
 set transform-set TSET
 match address VPN-ST-PL
exit

ip access-list extended VPN-ST-ZG
 permit gre host <IP_PUBLICO_SPLIT> host <IP_PUBLICO_ZAGREB>
exit

ip access-list extended VPN-ST-PL
 permit gre host <IP_PUBLICO_SPLIT> host <IP_PUBLICO_PULA>
exit

interface Tunnel103
 description Tunnel to RT1-Zg
 ip address 10.0.0.6 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_ZAGREB>
 no shutdown
exit

interface Tunnel203
 description Tunnel to RT1-Pl
 ip address 10.0.0.10 255.255.255.252
 tunnel source GigabitEthernet0/2
 tunnel destination <IP_PUBLICO_PULA>
 no shutdown
exit

interface GigabitEthernet0/2
 crypto map CROATIA
 no shutdown
exit

end
write memory
```

## Verificação

Depois de configurar os três routers, verificar:

```cisco
show crypto isakmp policy
show crypto isakmp sa
show crypto ipsec sa
show interface tunnel 102
show interface tunnel 103
show interface tunnel 203
show ip interface brief
```

Os túneis devem corresponder ao plano de endereçamento da Parte 3:

| Ligação | Router | Interface | IPv4 |
|---|---|---|---|
| Zagreb–Pula | RT1-Zg | Tunnel102 | 10.0.0.1/30 |
| Zagreb–Pula | RT1-Pl | Tunnel102 | 10.0.0.2/30 |
| Zagreb–Split | RT1-Zg | Tunnel103 | 10.0.0.5/30 |
| Zagreb–Split | RT1-St | Tunnel103 | 10.0.0.6/30 |
| Pula–Split | RT1-Pl | Tunnel203 | 10.0.0.9/30 |
| Pula–Split | RT1-St | Tunnel203 | 10.0.0.10/30 |

**Nota:** esta configuração segue os nomes das interfaces Tunnel, os endereços internos e a interface WAN definidos neste README. Confirma no enunciado da Parte 4 os parâmetros criptográficos e as chaves pré-partilhadas antes da configuração final. Os IPs públicos não podem ser preenchidos antecipadamente porque são atribuídos por DHCP.

## Parte 5: Configure Routing

Nesta parte, será configurado o protocolo **OSPF (Open Shortest Path First)** para permitir o encaminhamento dinâmico entre as três localizações: Zagreb, Pula e Split.

Será utilizado o processo OSPF **100**, com todas as redes na **Area 0 (backbone)**.

Os routers RT1-Zg, RT1-Pl e RT1-St estabelecem adjacências OSPF através dos túneis GRE/IPsec configurados na Parte 4.

Em Zagreb, os multilayer switches MLS1-Zg e MLS2-Zg também participam no OSPF, permitindo anunciar as VLANs e as redes internas.

### RT1-Zg — Zagreb

```cisco
enable
configure terminal

ip route 0.0.0.0 0.0.0.0 dhcp

interface range Tunnel102 , Tunnel103
 ip ospf network point-to-point
exit

router ospf 100
 router-id 1.1.1.1
 default-information originate
 passive-interface default
 no passive-interface GigabitEthernet0/0
 no passive-interface GigabitEthernet0/1
 no passive-interface Tunnel102
 no passive-interface Tunnel103
 network 172.20.7.97 0.0.0.0 area 0
 network 172.20.7.101 0.0.0.0 area 0
 network 10.0.0.1 0.0.0.0 area 0
 network 10.0.0.5 0.0.0.0 area 0
exit

end
write memory
```

### MLS1-Zg — Zagreb

```cisco
enable
configure terminal

router ospf 100
 router-id 1.1.1.2
 passive-interface default
 no passive-interface GigabitEthernet1/0/1
 network 172.20.7.98 0.0.0.0 area 0
 network 172.20.7.65 0.0.0.0 area 0
 network 172.20.7.1 0.0.0.0 area 0
 network 172.20.7.33 0.0.0.0 area 0
 network 172.20.4.1 0.0.0.0 area 0
 network 172.20.5.1 0.0.0.0 area 0
 network 172.20.0.1 0.0.0.0 area 0
 network 172.20.2.1 0.0.0.0 area 0
 network 172.20.6.1 0.0.0.0 area 0
exit

end
write memory
```

### MLS2-Zg — Zagreb

```cisco
enable
configure terminal

router ospf 100
 router-id 1.1.1.3
 passive-interface default
 no passive-interface FastEthernet0/1
 network 172.20.7.102 0.0.0.0 area 0
 network 172.20.7.66 0.0.0.0 area 0
 network 172.20.7.2 0.0.0.0 area 0
 network 172.20.7.34 0.0.0.0 area 0
 network 172.20.4.2 0.0.0.0 area 0
 network 172.20.5.2 0.0.0.0 area 0
 network 172.20.0.2 0.0.0.0 area 0
 network 172.20.2.2 0.0.0.0 area 0
 network 172.20.6.2 0.0.0.0 area 0
exit

end
write memory
```

### RT1-Pl — Pula

```cisco
enable
configure terminal

ip route 0.0.0.0 0.0.0.0 dhcp

interface range Tunnel102 , Tunnel203
 ip ospf network point-to-point
exit

router ospf 100
 router-id 2.2.2.1
 default-information originate
 passive-interface default
 no passive-interface Tunnel102
 no passive-interface Tunnel203
 network 10.0.0.2 0.0.0.0 area 0
 network 10.0.0.9 0.0.0.0 area 0
 network 172.20.8.1 0.0.0.0 area 0
 network 172.20.10.1 0.0.0.0 area 0
 network 172.20.11.97 0.0.0.0 area 0
 network 172.20.11.105 0.0.0.0 area 0
 network 172.20.10.129 0.0.0.0 area 0
 network 172.20.11.65 0.0.0.0 area 0
 network 172.20.9.1 0.0.0.0 area 0
 network 172.20.11.1 0.0.0.0 area 0
exit

end
write memory
```

### RT1-St — Split

```cisco
enable
configure terminal

ip route 0.0.0.0 0.0.0.0 dhcp

interface range Tunnel103 , Tunnel203
 ip ospf network point-to-point
exit

router ospf 100
 router-id 3.3.3.1
 default-information originate
 passive-interface default
 no passive-interface Tunnel103
 no passive-interface Tunnel203
 network 10.0.0.6 0.0.0.0 area 0
 network 10.0.0.10 0.0.0.0 area 0
 network 172.20.13.1 0.0.0.0 area 0
 network 172.20.13.129 0.0.0.0 area 0
 network 172.20.13.225 0.0.0.0 area 0
 network 172.20.13.233 0.0.0.0 area 0
 network 172.20.12.1 0.0.0.0 area 0
 network 172.20.13.65 0.0.0.0 area 0
 network 172.20.12.129 0.0.0.0 area 0
 network 172.20.13.193 0.0.0.0 area 0
exit

end
write memory
```

### Verificação

Depois de configurar todos os equipamentos, executar os seguintes comandos para verificar o funcionamento do OSPF e das rotas aprendidas.

#### Nos routers e multilayer switches

```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip route
```

#### Verificar a rota por defeito

```cisco
show ip route 0.0.0.0
```

### Resultados esperados

- Os três routers devem estabelecer adjacências OSPF através dos túneis.
- RT1-Zg deve ter vizinhos OSPF em Tunnel102 e Tunnel103.
- RT1-Pl deve ter vizinhos OSPF em Tunnel102 e Tunnel203.
- RT1-St deve ter vizinhos OSPF em Tunnel103 e Tunnel203.
- MLS1-Zg e MLS2-Zg devem estabelecer adjacência OSPF com RT1-Zg.
- As redes de Zagreb, Pula e Split devem aparecer nas tabelas de routing dos equipamentos através de OSPF.
- A rota por defeito deve ser aprendida através de OSPF nos equipamentos que não têm ligação direta à Internet.

**Nota:** O comando `default-information originate` só anuncia a rota por defeito se esta existir na tabela de routing do router. Confirma que a interface GigabitEthernet0/2 recebeu um endereço DHCP e que a rota por defeito foi instalada corretamente.

---

## Parte 6: Configure Static and Dynamic NAT

> **Total: 10 pontos**
>
> O IP público de cada router é atribuído por DHCP na `GigabitEthernet0/2`. Substituir `<IP_PUBLICO_ZAGREB>` pelo IP real antes de configurar o static NAT.

### a+b) ACL + Dynamic NAT (PAT) — RT1-Zg

```cisco
enable
configure terminal

ip access-list standard NAT-ACL-ZG
 permit 172.20.0.0 0.0.7.255
exit

ip nat inside source list NAT-ACL-ZG interface GigabitEthernet0/2 overload

interface GigabitEthernet0/0
 ip nat inside
exit
interface GigabitEthernet0/1
 ip nat inside
exit
interface Tunnel102
 ip nat inside
exit
interface Tunnel103
 ip nat inside
exit
interface GigabitEthernet0/2
 ip nat outside
exit

end
write memory
```

> **Porquê marcar as Tunnels como `inside`?** O tráfego de Pula e Split que chega a Zagreb pelos túneis e precisa de sair para a Internet é encaminhado pelo RT1-Zg. Sem as Tunnels como `inside`, esse tráfego não é traduzido e fica sem saída.

### a+b) ACL + Dynamic NAT (PAT) — RT1-Pl

```cisco
enable
configure terminal

ip access-list standard NAT-ACL-PL
 permit 172.20.8.0 0.0.3.255
exit

ip nat inside source list NAT-ACL-PL interface GigabitEthernet0/2 overload

interface GigabitEthernet0/1
 ip nat inside
exit
interface GigabitEthernet0/2
 ip nat outside
exit

end
write memory
```

### a+b) ACL + Dynamic NAT (PAT) — RT1-St

```cisco
enable
configure terminal

ip access-list standard NAT-ACL-ST
 permit 172.20.12.0 0.0.1.255
exit

ip nat inside source list NAT-ACL-ST interface GigabitEthernet0/2 overload

interface GigabitEthernet0/1
 ip nat inside
exit
interface GigabitEthernet0/2
 ip nat outside
exit

end
write memory
```

### d) Static NAT (port forwarding) — RT1-Zg → DHCP-SRV (172.20.7.36)

Primeiro, ativar o servidor HTTP/HTTPS no **DHCP-SRV**:

```cisco
enable
configure terminal

ip http server
ip http secure-server
ip http authentication local

end
write memory
```

Depois, no **RT1-Zg** (usar o IP público real da Gig0/2):

```cisco
enable
configure terminal

ip nat inside source static tcp 172.20.7.36 80 interface GigabitEthernet0/2 80
ip nat inside source static tcp 172.20.7.36 443 interface GigabitEthernet0/2 443
ip nat inside source static tcp 172.20.7.36 22 interface GigabitEthernet0/2 22

end
write memory
```

### c+e) Verificação

```cisco
show ip nat translations
show ip nat statistics
```

| Teste | De | Para | Resultado esperado |
|---|---|---|---|
| c | PCA (Zagreb) | `ping 8.8.8.8` | ✅ |
| c | PCC (Pula) | `ping 8.8.8.8` | ✅ |
| c | PCD (Split) | `ping 8.8.8.8` | ✅ |
| e | PC na rede ISEP ACADEMY | browser `http://<IP_PUBLICO_ZAGREB>` | ✅ página do DHCP-SRV |
| e | PC na rede ISEP ACADEMY | `ssh cisco@<IP_PUBLICO_ZAGREB>` | ✅ entra no DHCP-SRV |

> **Nota:** o static NAT com `interface` usa sempre o endereço dinâmico atual da Gig0/2. Se o DHCP renovar o IP, o forwarding mantém-se automaticamente.

---

## Parte 7: Deploy Telephony Services

> **Total: 10 pontos**
>
> Os Call Managers são:
> - **DHCP-SRV** → Zagreb (VoIP `172.20.0.0/23`, gateway HSRP `172.20.0.3`)
> - **RT1-Pl** → Pula (VoIP `172.20.11.64/27`, gateway `172.20.11.65`)
> - **RT1-St** → Split (VoIP `172.20.13.64/26`, gateway `172.20.13.65`)
>
> **Pré-requisito:** descarregar o ficheiro `CP7912080004SCCP080108A.sbin` de `http://172.16.208.100/Materiais/Files/CCNA4` (rede ISEP ACADEMY) e fazer upload para a flash de cada router/DHCP-SRV antes de configurar o telephony-service.

### Upload do ficheiro para a flash

Em cada Call Manager, via TFTP ou browser integrado do IOS:

```cisco
copy tftp flash
! Address or name of remote host: 172.16.208.100
! Source filename: Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin
! Destination filename: CP7912080004SCCP080108A.sbin
```

Verificar:

```cisco
dir flash: | include sbin
```

---

### DHCP-SRV — Zagreb (Call Manager Zagreb)

> Substituir `MMMM.MMMM.MMMM` pelo MAC real do IP Phone (ver no Packet Tracer: clique no phone → Config → MAC Address). Extensões Zagreb: **1XXX**.

```cisco
enable
configure terminal

clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00

! Pool DHCP para a VLAN 40 (VoIP Zagreb)
ip dhcp excluded-address 172.20.0.1 172.20.0.10
ip dhcp pool VOICE-ZG
 network 172.20.0.0 255.255.254.0
 default-router 172.20.0.3
 option 150 ip 172.20.0.3
 dns-server 8.8.8.8
 lease 1
exit

! CME
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.0.3 port 2000
 system message Zagreb-CME
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit

ephone-dn 1
 number 1001
exit
ephone-dn 2
 number 1002
exit

ephone 1
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:1
exit
ephone 2
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:2
exit

! Dial-peers para ligar a Pula e Split (via túneis)
dial-peer voice 200 voip
 description CALLS TO PULA
 destination-pattern 2...
 session-target ipv4:10.0.0.2
exit
dial-peer voice 300 voip
 description CALLS TO SPLIT
 destination-pattern 3...
 session-target ipv4:10.0.0.6
exit

ntp server 172.20.7.97

end
write memory
```

---

### RT1-Pl — Pula (Call Manager Pula)

> Extensões Pula: **2XXX**.

```cisco
enable
configure terminal

clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00

! Pool DHCP para a VLAN 40 (VoIP Pula) — adicionar ao pool existente ou criar novo
ip dhcp excluded-address 172.20.11.65 172.20.11.70
ip dhcp pool VOICE-PL
 network 172.20.11.64 255.255.255.224
 default-router 172.20.11.65
 option 150 ip 172.20.11.65
 dns-server 8.8.8.8
 lease 1
exit

! CME
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.11.65 port 2000
 system message Pula-CME
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit

ephone-dn 1
 number 2001
exit
ephone-dn 2
 number 2002
exit

ephone 1
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:1
exit
ephone 2
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:2
exit

! Dial-peers para ligar a Zagreb e Split
dial-peer voice 100 voip
 description CALLS TO ZAGREB
 destination-pattern 1...
 session-target ipv4:10.0.0.1
exit
dial-peer voice 300 voip
 description CALLS TO SPLIT
 destination-pattern 3...
 session-target ipv4:10.0.0.10
exit

ntp server 172.20.7.97

end
write memory
```

---

### RT1-St — Split (Call Manager Split)

> Extensões Split: **3XXX**.

```cisco
enable
configure terminal

clock timezone WET 0 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00

! Pool DHCP para a VLAN 40 (VoIP Split)
ip dhcp excluded-address 172.20.13.65 172.20.13.70
ip dhcp pool VOICE-ST
 network 172.20.13.64 255.255.255.192
 default-router 172.20.13.65
 option 150 ip 172.20.13.65
 dns-server 8.8.8.8
 lease 1
exit

! CME
telephony-service
 max-ephones 64
 max-dn 128
 ip source-address 172.20.13.65 port 2000
 system message Split-CME
 cnf-file location flash:
 load 7912 CP7912080004SCCP080108A.sbin
 create cnf-files
exit

ephone-dn 1
 number 3001
exit
ephone-dn 2
 number 3002
exit

ephone 1
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:1
exit
ephone 2
 mac-address MMMM.MMMM.MMMM
 type 7912
 button 1:2
exit

! Dial-peers para ligar a Zagreb e Pula
dial-peer voice 100 voip
 description CALLS TO ZAGREB
 destination-pattern 1...
 session-target ipv4:10.0.0.5
exit
dial-peer voice 200 voip
 description CALLS TO PULA
 destination-pattern 2...
 session-target ipv4:10.0.0.9
exit

ntp server 172.20.7.97

end
write memory
```

---

### Verificação Telephony

```cisco
show telephony-service
show ephone registered
show ephone summary
show dial-peer voice summary
show ip dhcp binding
```

| Teste | Resultado esperado |
|---|---|
| `show ephone registered` | Phones registados no CME |
| Ligar 1001 → 2001 | Telefone em Pula toca |
| Ligar 2001 → 3001 | Telefone em Split toca |
| Ligar 3001 → 1001 | Telefone em Zagreb toca |

> **Nota sobre o `ip source-address`:** em Zagreb o gateway HSRP é `172.20.0.3`, mas o DHCP-SRV está em `172.20.7.36`. O CME tem de estar no DHCP-SRV com `source-address 172.20.0.3`, e essa interface tem de ser alcançável pelo phone. O DHCP-SRV tem a Gig0/0 na VLAN 10 (172.20.7.36); a VLAN 40 é servida pelos MLS com HSRP. Para o CME funcionar no DHCP-SRV, criar uma interface loopback com o IP `172.20.0.3` ou mudar o `ip source-address` para `172.20.7.36` e ajustar a `option 150`.

---

## Parte 8: Implement NTP

Nesta parte, será configurado o protocolo **NTP (Network Time Protocol)** para garantir que todos os equipamentos da rede têm a data e a hora sincronizadas.

O router **RT1-Zg** sincroniza com um servidor NTP externo e atua como servidor NTP interno (`172.20.7.97`) para todos os restantes equipamentos de Zagreb, Pula e Split.

Como `no ip domain-lookup` está ativo nos equipamentos, utiliza-se o endereço IP direto do servidor NTP externo (ex.: `162.159.200.1` — Cloudflare, ou `216.239.35.0` — Google).

### RT1-Zg — Zagreb (Servidor NTP interno)

```cisco
enable
configure terminal

clock timezone WET 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00

ntp server 162.159.200.1
ntp master 5
ntp update-calendar

end
write memory
```

### Restantes equipamentos Cisco IOS (MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, DHCP-SRV, RT1-Pl, SW1-Pl, RT1-St, SW1-St)

```cisco
enable
configure terminal

clock timezone WET 0
clock summer-time WEST recurring last Sun Mar 1:00 last Sun Oct 2:00

ntp server 172.20.7.97

end
write memory
```

### WLC1-Zg (CLI)

```cisco
config time ntp server 1 172.20.7.97
save config
```

*(Alternativa na GUI da WLC: **Controller > NTP > Server > New** e adicionar `172.20.7.97`.)*

### Verificação

Depois de configurar todos os equipamentos, aguardar 1 a 2 minutos pela sincronização e executar:

```cisco
show ntp status
show ntp associations
show clock
```

### Resultados esperados

- No **RT1-Zg**, `show ntp status` indica `Clock is synchronized` e `show ntp associations` mostra o servidor externo com `*` (sincronizado).
- Nos restantes routers, switches e `DHCP-SRV`, `show ntp status` indica `Clock is synchronized` e `show ntp associations` mostra `172.20.7.97` com `*`.
- O comando `show clock` devolve a hora atual correta com fuso horário `WET` (ou `WEST` no horário de verão) em todos os equipamentos.

---

## Parte 9: Implement Syslog and SNMP

Nesta parte, todos os equipamentos ativos enviam **syslog** (nível *informational*) e respondem a **SNMPv2c** (community `cisco`, só leitura). O destino é o **Server 1**, que corre o **LibreNMS** numa VM.

### Server 1 (Network Monitor Station)

O enunciado não dá o IP do Server 1. Fica na VLAN 10 (Servers) de Zagreb, ao lado do DHCP-SRV:

| Device | Ligação | IPv4 | Prefix | Gateway | DNS |
|---|---|---|---|---|---|
| Server 1 (VM LibreNMS) | SW1-Zg Fa0/2 (VLAN 10) | **172.20.7.37** | /27 | 172.20.7.35 (vIP HSRP) | 8.8.8.8 |

> Se usarem outro IP, troquem `172.20.7.37` em **todos** os comandos das Partes 9 e 10.

### Interface de origem por equipamento

O LibreNMS associa cada mensagem de syslog ao equipamento pelo IP de origem. Por isso cada equipamento envia sempre a partir do IP com que foi adicionado ao LibreNMS (os mesmos dos `ip host`).

| Equipamento | Interface de origem | IPv4 | `snmp-server location` |
|---|---|---|---|
| RT1-Zg | GigabitEthernet0/0 | 172.20.7.97 | Zagreb |
| MLS1-Zg | Vlan6 | 172.20.7.1 | Zagreb |
| MLS2-Zg | Vlan6 | 172.20.7.2 | Zagreb |
| SW1-Zg | Vlan6 | 172.20.7.4 | Zagreb |
| SW2-Zg | Vlan6 | 172.20.7.5 | Zagreb |
| DHCP-SRV | GigabitEthernet0/0 | 172.20.7.36 | Zagreb |
| WLC1-Zg | management | 172.20.7.6 | Zagreb |
| RT1-Pl | GigabitEthernet0/1.6 | 172.20.11.105 | Pula |
| SW1-Pl | Vlan6 | 172.20.11.106 | Pula |
| RT1-St | GigabitEthernet0/1.6 | 172.20.13.233 | Split |
| SW1-St | Vlan6 | 172.20.13.234 | Split |

O SW0 deixou de existir no CCNA3 (a ligação entre localizações passou a ser a Internet), por isso não entra.

### Template para todos os equipamentos Cisco IOS

Substituir `<IF_ORIGEM>` e `<LOCAL>` pelos valores da tabela acima.

```cisco
enable
configure terminal

! ---- SNMPv2c ----
snmp-server community cisco RO
snmp-server location <LOCAL>
snmp-server contact admin@isepacademy.ccna.itn.com
snmp-server trap-source <IF_ORIGEM>
snmp-server host 172.20.7.37 version 2c cisco
snmp-server enable traps
snmp-server ifindex persist

! ---- Syslog ----
service timestamps log datetime msec localtime show-timezone
logging on
logging trap informational
logging source-interface <IF_ORIGEM>
logging host 172.20.7.37

end
write memory
```

> `snmp-server ifindex persist` mantém os índices das interfaces depois de um reload, para os gráficos do LibreNMS não se baralharem. Num 2960 pode não existir: se der erro, ignorar.
> A ACL que limita o SNMP ao Server 1 é aplicada na **Parte 10c**.

#### Exemplo completo: RT1-Pl

```cisco
enable
configure terminal
snmp-server community cisco RO
snmp-server location Pula
snmp-server contact admin@isepacademy.ccna.itn.com
snmp-server trap-source GigabitEthernet0/1.6
snmp-server host 172.20.7.37 version 2c cisco
snmp-server enable traps
snmp-server ifindex persist
service timestamps log datetime msec localtime show-timezone
logging on
logging trap informational
logging source-interface GigabitEthernet0/1.6
logging host 172.20.7.37
end
write memory
```

#### Exemplo completo: SW1-Zg

```cisco
enable
configure terminal
snmp-server community cisco RO
snmp-server location Zagreb
snmp-server contact admin@isepacademy.ccna.itn.com
snmp-server trap-source Vlan6
snmp-server host 172.20.7.37 version 2c cisco
snmp-server enable traps
service timestamps log datetime msec localtime show-timezone
logging on
logging trap informational
logging source-interface Vlan6
logging host 172.20.7.37
end
write memory
```

### WLC1-Zg (CLI AireOS)

```
config snmp version v2c enable
config snmp community delete public
config snmp community delete private
config snmp community create cisco
config snmp community accessmode ro cisco
config snmp community ipaddr 172.20.7.37 255.255.255.255 cisco
config snmp community mode enable cisco
config snmp trapreceiver create LIBRENMS 172.20.7.37
config logging syslog host 172.20.7.37
config logging syslog level informational
config ap syslog host global 172.20.7.37
save config
```

> Na GUI: **Management > SNMP > Communities** (apagar `public`/`private`, criar `cisco` Read-Only com IP 172.20.7.37/255.255.255.255) e **Management > Logs > Config** (Syslog Server 172.20.7.37, Syslog Level *Informational*).
> `config ap syslog host global` faz com que os APs também mandem syslog para o LibreNMS.

### LibreNMS no VirtualBox

1. Descarregar o `.ova` **VirtualBox** da página de releases indicada em https://docs.librenms.org/Installation/Images/ (GitHub `librenms/packer-builds`).
2. VirtualBox > **File > Import Appliance** > escolher o `.ova`.
3. Antes de arrancar: **Settings > Network > Adapter 1 > Bridged Adapter**, escolhendo a placa do PC que está ligada ao **SW1-Zg Fa0/2**. Em NAT a VM não fica com um IP na VLAN 10 e os equipamentos não a conseguem alcançar.
4. Arrancar a VM e entrar com as credenciais da secção *Access/Credentials* da mesma página dos docs.
5. Pôr IP fixo (Ubuntu, netplan). Confirmar o nome da placa com `ip a`:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses: [172.20.7.37/27]
      routes:
        - to: default
          via: 172.20.7.35
      nameservers:
        addresses: [8.8.8.8]
```

```bash
sudo netplan apply
ping 172.20.7.35
ping 172.20.11.105
```

6. Pôr o fuso horário igual ao dos equipamentos (senão as horas dos syslogs ficam desfasadas):

```bash
sudo timedatectl set-timezone Europe/Lisbon
```

7. Abrir no browser `http://172.20.7.37` e fazer login.

#### Adicionar os equipamentos ao LibreNMS

Pela GUI: **Devices > Add Device** > Hostname = IP da tabela, SNMP Version = v2c, Community = `cisco`.

Ou pela CLI da VM, todos de uma vez:

```bash
for ip in 172.20.7.97 172.20.7.1 172.20.7.2 172.20.7.4 172.20.7.5 172.20.7.36 172.20.7.6 \
          172.20.11.105 172.20.11.106 172.20.13.233 172.20.13.234; do
  sudo -u librenms lnms device:add --v2c -c cisco $ip
done
```

> O LibreNMS faz ping antes de adicionar o equipamento. Se falhar, o problema está no routing ou no SNMP, não no LibreNMS.

#### Syslog no LibreNMS

A imagem oficial já vem com o syslog ativo. Confirmar:

```bash
cat /etc/syslog-ng/conf.d/librenms.conf
sudo ss -ulnp | grep 514
sudo -u librenms lnms config:get enable_syslog
```

Se o ficheiro não existir ou `enable_syslog` estiver `false`, seguir https://docs.librenms.org/Extensions/Syslog/ (secção syslog-ng):

```bash
sudo nano /etc/syslog-ng/conf.d/librenms.conf
```

```
source s_net {
        tcp(port(514) flags(syslog-protocol));
        udp(port(514) flags(syslog-protocol));
};

destination d_librenms {
        program("/opt/librenms/syslog.php" template ("$HOST||$FACILITY||$PRIORITY||$LEVEL||$TAG||$R_YEAR-$R_MONTH-$R_DAY $R_HOUR:$R_MIN:$R_SEC||$MSG||$PROGRAM\n") template-escape(yes));
};

log {
        source(s_net);
        destination(d_librenms);
};
```

```bash
sudo -u librenms lnms config:set enable_syslog true
sudo systemctl restart syslog-ng
```

### Verificação

Nos equipamentos:

```cisco
show snmp community
show snmp host
show logging
show running-config | include snmp|logging
```

Para gerar mensagens de teste num equipamento:

```cisco
configure terminal
interface Loopback99
 shutdown
 no shutdown
exit
no interface Loopback99
end
send log 6 "Teste syslog para o LibreNMS"
```

No LibreNMS:

- **Devices > All Devices**: os 11 equipamentos aparecem como *up*.
- **Overview > Syslog**: aparecem as mensagens (`%LINK-5-CHANGED`, `%SYS-6-...`) com o equipamento certo associado.

### Resultados esperados

- `show logging` mostra `Trap logging: level informational` e `Logging to 172.20.7.37`.
- `show snmp community` mostra a community `cisco`.
- Todos os equipamentos são descobertos pelo LibreNMS por SNMPv2c e os syslogs aparecem associados ao equipamento correto.

---

## Parte 10: Restrict Accesses

### Redes envolvidas

| Rede | Zagreb | Pula | Split |
|---|---|---|---|
| GUESTS (VLAN 60) | 172.20.6.0/24 | 172.20.11.0/26 | 172.20.13.192/27 |
| VoIP (VLAN 40) | 172.20.0.0/23 | 172.20.11.64/27 | 172.20.13.64/26 |
| ADMINISTRATION (VLAN 20) | 172.20.4.0/24 | - | - |
| STAFF (VLAN 30) | 172.20.5.0/24 | 172.20.10.128/25 | 172.20.12.0/25 |
| Server 1 | 172.20.7.37/32 | - | - |

Todas as redes internas cabem em **172.20.0.0/16**. Os túneis ficam em **10.0.0.0/28**. "Internet" é tudo o resto.

### Onde aplicar cada ACL

| Requisito | Tipo | Onde | Direção |
|---|---|---|---|
| a. GUESTS só Internet | Extended | MLS1-Zg e MLS2-Zg `Vlan60`; RT1-Pl `Gig0/1.60`; RT1-St `Gig0/1.60` | in |
| b. VoIP sem Internet | Extended | MLS1-Zg e MLS2-Zg `Vlan40`; RT1-Pl `Gig0/1.40`; RT1-St `Gig0/1.40` | in |
| c. SNMP só do Server 1 | Standard | `snmp-server community` em todos os equipamentos (+ WLC) | - |
| d. SSH só de ADMIN e STAFF | Standard | `line vty 0 15` (`access-class`) em todos os equipamentos | in |

As ACLs extended ficam perto da origem. Em Zagreb aplicam-se nos **dois** MLS, porque com HSRP qualquer um deles pode estar a encaminhar a VLAN.

Notas sobre as linhas `permit` iniciais:
- **DHCP (`bootps`)**: as VLANs recebem IP do DHCP-SRV (via `ip helper-address`) ou do próprio router. Sem esta linha os clientes ficam sem endereço.
- **HSRP (`224.0.0.102` udp 1985)**: os MLS usam `standby version 2`. Sem esta linha, os hellos do outro MLS chegam pela SVI e podem ser cortados, e ficam os dois MLS como *active*.

### a. GUESTS: só acesso à Internet

#### MLS1-Zg e MLS2-Zg (comandos iguais nos dois)

```cisco
enable
configure terminal

ip access-list extended GUESTS-ZG-IN
 remark DHCP (via helper para o DHCP-SRV)
 permit udp any any eq bootps
 remark HSRPv2
 permit udp any host 224.0.0.102 eq 1985
 remark Bloquear todas as redes internas e tuneis
 deny ip any 172.20.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Resto = Internet
 permit ip 172.20.6.0 0.0.0.255 any
exit

interface Vlan60
 ip access-group GUESTS-ZG-IN in
exit

end
write memory
```

#### RT1-Pl

```cisco
enable
configure terminal

ip access-list extended GUESTS-PL-IN
 remark DHCP (servido pelo proprio router)
 permit udp any any eq bootps
 remark Bloquear todas as redes internas e tuneis
 deny ip any 172.20.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Resto = Internet
 permit ip 172.20.11.0 0.0.0.63 any
exit

interface GigabitEthernet0/1.60
 ip access-group GUESTS-PL-IN in
exit

end
write memory
```

#### RT1-St

```cisco
enable
configure terminal

ip access-list extended GUESTS-ST-IN
 remark DHCP (servido pelo proprio router)
 permit udp any any eq bootps
 remark Bloquear todas as redes internas e tuneis
 deny ip any 172.20.0.0 0.0.255.255
 deny ip any 10.0.0.0 0.0.0.15
 remark Resto = Internet
 permit ip 172.20.13.192 0.0.0.31 any
exit

interface GigabitEthernet0/1.60
 ip access-group GUESTS-ST-IN in
exit

end
write memory
```

> O DNS (8.8.8.8) é Internet, por isso continua a funcionar. O `deny 172.20.0.0/16` também impede os guests de fazer SSH/ping ao próprio gateway, o que é o objetivo.

#### (Recomendado) GUESTS em IPv6

A rede é dual-stack. Sem isto, os guests chegam às redes internas por IPv6 e a ACL IPv4 não serve de nada:

```cisco
ipv6 access-list GUESTS-V6-IN
 deny ipv6 any 2001:A::/61
 deny ipv6 any 2001:B::/61
 deny ipv6 any 2001:C::/61
 permit ipv6 any any
exit
! MLS1-Zg / MLS2-Zg
interface Vlan60
 ipv6 traffic-filter GUESTS-V6-IN in
! RT1-Pl / RT1-St
interface GigabitEthernet0/1.60
 ipv6 traffic-filter GUESTS-V6-IN in
```

O DHCPv6 (FF02::1:2) e o ND não estão em nenhum dos prefixos bloqueados, por isso continuam a funcionar.

### b. VoIP: sem acesso à Internet

Os telefones precisam de falar com o Call Manager (DHCP-SRV em Zagreb, RT1-Pl/RT1-St nas filiais: SCCP, TFTP da option 150) e com os telefones das outras localizações (RTP pelos túneis). Tudo isso é interno. Permite-se o interno e bloqueia-se o resto.

#### MLS1-Zg e MLS2-Zg (comandos iguais nos dois)

```cisco
enable
configure terminal

ip access-list extended VOIP-ZG-IN
 remark DHCP
 permit udp any any eq bootps
 remark HSRPv2
 permit udp any host 224.0.0.102 eq 1985
 remark So trafego interno (CME, TFTP, RTP entre sites)
 permit ip 172.20.0.0 0.0.1.255 172.20.0.0 0.0.255.255
 remark Internet bloqueada
 deny ip any any
exit

interface Vlan40
 ip access-group VOIP-ZG-IN in
exit

end
write memory
```

#### RT1-Pl

```cisco
enable
configure terminal

ip access-list extended VOIP-PL-IN
 remark DHCP
 permit udp any any eq bootps
 remark So trafego interno (CME, TFTP, RTP entre sites)
 permit ip 172.20.11.64 0.0.0.31 172.20.0.0 0.0.255.255
 remark Internet bloqueada
 deny ip any any
exit

interface GigabitEthernet0/1.40
 ip access-group VOIP-PL-IN in
exit

end
write memory
```

#### RT1-St

```cisco
enable
configure terminal

ip access-list extended VOIP-ST-IN
 remark DHCP
 permit udp any any eq bootps
 remark So trafego interno (CME, TFTP, RTP entre sites)
 permit ip 172.20.13.64 0.0.0.63 172.20.0.0 0.0.255.255
 remark Internet bloqueada
 deny ip any any
exit

interface GigabitEthernet0/1.40
 ip access-group VOIP-ST-IN in
exit

end
write memory
```

> A sinalização entre routers do `dial-peer` (Parte 7) é gerada pelo próprio router. Não passa por ACLs `in` da VLAN de voz, por isso não é afetada.

### c. SNMP: só a partir do Server 1

Em **todos** os equipamentos IOS (RT1-Zg, RT1-Pl, RT1-St, MLS1-Zg, MLS2-Zg, SW1-Zg, SW2-Zg, SW1-Pl, SW1-St, DHCP-SRV):

```cisco
enable
configure terminal

ip access-list standard SNMP-SERVER1
 remark SNMP so do Server 1 (LibreNMS)
 permit host 172.20.7.37
 deny any log
exit

snmp-server community cisco RO SNMP-SERVER1

end
write memory
```

Voltar a escrever o `snmp-server community cisco RO ...` substitui a linha da Parte 9. Não é preciso apagá-la antes.

**WLC1-Zg**: já ficou limitado com `config snmp community ipaddr 172.20.7.37 255.255.255.255 cisco` na Parte 9.

### d. SSH: só a partir das redes ADMIN e STAFF

Inclui a ADMINISTRATION de Zagreb e as STAFF das três localizações. Em **todos** os equipamentos IOS:

```cisco
enable
configure terminal

ip access-list standard SSH-ADMIN-STAFF
 remark ADMINISTRATION Zagreb
 permit 172.20.4.0 0.0.0.255
 remark STAFF Zagreb / Pula / Split
 permit 172.20.5.0 0.0.0.255
 permit 172.20.10.128 0.0.0.127
 permit 172.20.12.0 0.0.0.127
 deny any log
exit

line vty 0 15
 access-class SSH-ADMIN-STAFF in
exit

end
write memory
```

O mesmo para IPv6, senão o SSH por IPv6 fica aberto a toda a gente:

```cisco
ipv6 access-list SSH-ADMIN-STAFF-V6
 permit ipv6 2001:A:0:2::/64 any
 permit ipv6 2001:A:0:3::/64 any
 permit ipv6 2001:B:0:3::/64 any
 permit ipv6 2001:C::/64 any
 deny ipv6 any any log
exit
line vty 0 15
 ipv6 access-class SSH-ADMIN-STAFF-V6 in
exit
```

> **Atenção à Parte 11 (Ansible):** o PC com WSL tem de estar numa rede ADMIN ou STAFF, senão o Ansible também leva com o `deny`.
> Fazer o `access-class` **pela consola**. Se o fizerem por SSH a partir de uma rede que não está na lista, a sessão seguinte é recusada.

**WLC1-Zg**: o acesso de gestão faz-se por CPU ACL (**Security > Access Control Lists > CPU Access Control Lists**). Criar uma ACL com `permit` TCP/22 e TCP/443 a partir de 172.20.4.0/24, 172.20.5.0/24, 172.20.10.128/25 e 172.20.12.0/25, `permit` UDP/161 a partir de 172.20.7.37, e `deny` ao resto para o IP de gestão. Cuidado: a CPU ACL também filtra o CAPWAP. Se os APs caírem, falta um `permit` UDP 5246-5247 a partir da rede dos APs.

### Verificação

```cisco
show access-lists
show ip interface Vlan60 | include access list
show ip interface GigabitEthernet0/1.40 | include access list
show running-config | section line vty
show snmp community
```

Os contadores de `show access-lists` (`(N matches)`) mostram se cada linha está a ser usada.

| Teste | De | Para | Resultado esperado |
|---|---|---|---|
| a | PC/portátil em GUESTS | `ping 8.8.8.8`, browser | ✅ |
| a | PC/portátil em GUESTS | `ping 172.20.7.36`, `ping 172.20.5.3`, SSH a qualquer equipamento | ❌ |
| b | PC temporário na VLAN 40 (ou um IP phone) | `ping 8.8.8.8` | ❌ |
| b | IP phone | Chamada para outra localização / registo no CME | ✅ |
| c | Server 1 (LibreNMS) | Poll SNMP | ✅ |
| c | Qualquer outro PC | `snmpwalk -v2c -c cisco 172.20.7.97` | ❌ (timeout + `%SEC-6-IPACCESSLOGS` no log) |
| d | PCA (ADMIN) / PCB, PCC, PCD (STAFF) | `ssh -l cisco <IP equipamento>` | ✅ |
| d | Portátil em WIRELESS (VLAN 50) | `ssh -l cisco <IP equipamento>` | ❌ (connection refused) |

> Para testar a VoIP, não serve `ping 8.8.8.8 source Gig0/1.40` no router: tráfego gerado pelo próprio router não passa pela ACL `in`. Liguem um PC a uma porta com `switchport access vlan 40` ou vejam os contadores de matches.

### Resultados esperados

- GUESTS navegam na Internet mas não chegam a nenhuma rede 172.20.0.0/16 nem aos túneis.
- Os telefones registam-se e fazem chamadas, mas a VLAN 40 não sai para a Internet.
- Só o Server 1 consegue fazer pedidos SNMP. Os outros pedidos são descartados e registados no syslog/LibreNMS.
- Só se entra por SSH nos equipamentos a partir das redes ADMINISTRATION e STAFF.
