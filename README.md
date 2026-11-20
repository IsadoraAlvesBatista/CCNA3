# CCNA3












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

​```
Router# erase startup-config
Router# reload
​```

Responde `confirm` ao erase e `no` se perguntar para guardar alterações antes do reload.

### Switches (4x 2960 e 2x multilayer)

​```
Switch# erase startup-config
Switch# delete flash:vlan.dat
Switch# reload
Switch# show sdm prefer
​```

Confirma o nome do ficheiro com `dir flash:` antes. Se o vlan.dat não existir, dá erro e não há problema.

### WLC (CLI, 2100/2500)

​```
(Cisco Controller) > clear config
Are you sure you want to clear the configuration? (y/n) y
(Cisco Controller) > reset system
Would you like to save them now? (y/N) n
​```

### APs (1702)

​```
AP# capwap ap erase all
AP# reload
​```

Alternativa: reset físico, carregando no botão MODE enquanto liga o AP, durante cerca de 20 s.

# Parte 3: Change Interface Configuration (2 pontos)

## Step 1: Subnetting

Os endereços usados nas ligações entre localizações passam a ser usados nos túneis IPsec.

| Localização | Subnet | Prefixo |
|---|---|---|
| Zagreb-Pula (Tunnel) | 10.0.0.0 | /30 |
| Zagreb-Split (Tunnel) | 10.0.0.4 | /30 |
| Pula-Split (Tunnel) | 10.0.0.8 | /30 |

### Correção ao endereçamento de Split

A rede **Guests-St** estava em `172.20.13.192/26` (.192 a .255), o que se sobrepunha às redes APs e Management. Para 30 hosts, o correto é **/27**.

| Rede | Hosts | IPv4 Subnet | Prefix | IPv6 Subnet |
|---|---|---|---|---|
| Staff | 100 | 172.20.12.0 | /25 | 2001:C::/64 |
| Wireless-St | 100 | 172.20.12.128 | /25 | 2001:C:0:1::/64 |
| Multimedia | 50 | 172.20.13.0 | /26 | 2001:C:0:2::/64 |
| **VoIP (ex-Design)** | 50 | 172.20.13.64 | /26 | 2001:C:0:3::/64 |
| Communication | 50 | 172.20.13.128 | /26 | 2001:C:0:4::/64 |
| Guests-St | 30 | 172.20.13.192 | **/27** | 2001:C:0:5::/64 |
| APs | 6 | 172.20.13.224 | /29 | 2001:C:0:6::/64 |
| Management | 6 | 172.20.13.232 | /29 | 2001:C:0:7::/64 |
| Free Space | - | 172.20.13.240 | /28 | - |

Em Pula, a rede **Design** (172.20.11.64/27, 2001:B:0:5::/64) passa a ser **VoIP (VLAN 40)**. Os restantes endereços mantêm-se.

## Step 2: Interface addressing

As subinterfaces Gig0/2.102, .103 e .203 desaparecem. As Gig0/2 passam a DHCP e os endereços 10.0.0.x passam para as interfaces Tunnel. Os link-locals duplicados foram corrigidos (cada lado de um link tem um valor diferente).

### RT1-Zg

| Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|
| Gig0/0 | 172.20.7.97 | /30 | FE80::1:1 (link-local) | To MLS1-Zg | N/A |
| Gig0/1 | 172.20.7.101 | /30 | FE80::1:4 (link-local) | To MLS2-Zg | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | Internet Connection | N/A |
| Tunnel102 | 10.0.0.1 | /30 | FE80::1:2 (link-local) | Tunnel to RT1-Pl | N/A |
| Tunnel103 | 10.0.0.5 | /30 | FE80::1:3 (link-local) | Tunnel to RT1-St | N/A |

### RT1-Pl

| Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|
| Gig0/1.5 | 172.20.11.97 | /29 | 2001:B:0:6::1/64 | APs VLAN 5 | N/A |
| Gig0/1.6 | 172.20.11.105 | /29 | 2001:B:0:7::1/64 | Management VLAN 6 | N/A |
| Gig0/1.30 | 172.20.10.129 | /25 | 2001:B:0:3::1/64 | Staff VLAN 30 | N/A |
| **Gig0/1.40** | **172.20.11.65** | **/27** | **2001:B:0:5::1/64** | **VoIP VLAN 40** | N/A |
| Gig0/1.50 | 172.20.9.1 | /24 | 2001:B:0:1::1/64 | Wireless-Pl VLAN 50 | N/A |
| Gig0/1.60 | 172.20.11.1 | /26 | 2001:B:0:4::1/64 | Guests-Pl VLAN 60 | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | Internet Connection | N/A |
| Tunnel102 | 10.0.0.2 | /30 | FE80::2:1 (link-local) | Tunnel to RT1-Zg | N/A |
| Tunnel203 | 10.0.0.9 | /30 | FE80::2:3 (link-local) | Tunnel to RT1-St | N/A |
| Lo0 | 172.20.8.1 | /24 | 2001:B::1/64 | Engineering | N/A |
| Lo1 | 172.20.10.1 | /25 | 2001:B:0:2::1/64 | Communication | N/A |

Lo2 (Design) é removida.

### RT1-St

| Interface | IPv4 | Prefix | IPv6 | Description | Gateway |
|---|---|---|---|---|---|
| Gig0/1.5 | 172.20.13.225 | /29 | 2001:C:0:6::1/64 | APs VLAN 5 | N/A |
| Gig0/1.6 | 172.20.13.233 | /29 | 2001:C:0:7::1/64 | Management VLAN 6 | N/A |
| Gig0/1.30 | 172.20.12.1 | /25 | 2001:C::1/64 | Staff VLAN 30 | N/A |
| **Gig0/1.40** | **172.20.13.65** | **/26** | **2001:C:0:3::1/64** | **VoIP VLAN 40** | N/A |
| Gig0/1.50 | 172.20.12.129 | /25 | 2001:C:0:1::1/64 | Wireless-St VLAN 50 | N/A |
| Gig0/1.60 | 172.20.13.193 | **/27** | 2001:C:0:5::1/64 | Guests-St VLAN 60 | N/A |
| Gig0/2 | DHCP (ISEP ACADEMY) | - | - | Internet Connection | N/A |
| Tunnel103 | 10.0.0.6 | /30 | FE80::3:1 (link-local) | Tunnel to RT1-Zg | N/A |
| Tunnel203 | 10.0.0.10 | /30 | FE80::3:2 (link-local) | Tunnel to RT1-Pl | N/A |
| Lo0 | 172.20.13.1 | /26 | 2001:C:0:2::1/64 | Multimedia | N/A |
| Lo2 | 172.20.13.129 | /26 | 2001:C:0:4::1/64 | Communication | N/A |

Lo1 (Design) é removida.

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
```

### SW1-Pl e SW1-St

```
vlan 40
 name VoIP
!
interface GigabitEthernet0/1
 switchport trunk allowed vlan add 40
!
interface FastEthernet0/X
 description IP Phone
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 40
```

Troca `Gig0/1` pela porta de trunk para o router e `Fa0/X` pela porta onde está ligado o IP phone. A VLAN 30 (Staff) é a VLAN de dados do PC ligado atrás do phone.

## Notas

- As interfaces Tunnel só ficam `up/up` depois de configurares `tunnel source` e `tunnel destination` na Parte 4.
- Como o endereço da Gig0/2 vem por DHCP, o `tunnel source` e o `crypto map` devem usar a interface `GigabitEthernet0/2`, e o ACL do crypto usa `permit gre host <ip local> host <ip remoto>` com os IPs que o DHCP atribuir.
