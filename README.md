# CCNA3

Continuação do CCNA2 (SRWE). As bases de configuração são os ficheiros por equipamento de Zagreb, Pula e Split. Este README regista **o que muda no CCNA3** e o **plano de endereçamento completo e atualizado**.

## Índice

1. [Visão geral](#visão-geral)
2. [VLANs](#vlans)
3. [Parte 1: Clear Configs and Reload the Equipment](#parte-1-clear-configs-and-reload-the-equipment)
4. [Parte 3: Change Interface Configuration](#parte-3-change-interface-configuration-2-pontos)
   - [Step 1: Subnetting](#step-1-subnetting)
   - [Step 2: Interface addressing](#step-2-interface-addressing)
   - [Step 3: Nova rede de voz (VLAN 40)](#step-3-nova-rede-de-voz-vlan-40-voip)
   - [Comandos](#comandos)
   - [Rotas estáticas ajustadas aos túneis](#rotas-estáticas-ajustadas-aos-túneis)
   - [Notas](#notas)
5. [Parte 4: Configure and Verify IPsec VPN Tunnels](#parte-4-configure-and-verify-ipsec-vpn-tunnels)
6. [Parte 5: Configure Routing](#parte-5-configure-routing)
8. [Parte 8: Implement NTP](#parte-8-implement-ntp) 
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
