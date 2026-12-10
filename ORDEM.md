# Ordem de configuração (ENSA final)

Os ficheiros a colar são os `FINAL` de cada pasta. Cada um tem tudo, da config base do SRWE às Partes 3 a 10, e foi feito para colar **depois de um `erase` + `reload`**.

| Equipamento | Ficheiro |
|---|---|
| RT1-Zg | `Zagreb/RT1-ZG FINAL` |
| MLS1-Zg | `Zagreb/MLS1-ZG FINAL` |
| MLS2-Zg | `Zagreb/MLS2-ZG FINAL` |
| SW1-Zg | `Zagreb/SW1-ZG FINAL` |
| SW2-Zg | `Zagreb/SW2-ZG FINAL` |
| DHCP-SRV | `Zagreb/DHCP-SRV FINAL` |
| RT1-Pl | `Pula/RT1-PL FINAL` |
| SW1-Pl | `Pula/SW1-PL FINAL` |
| RT1-St | `Split/RT1-ST FINAL` |
| SW1-St | `Split/SW1-ST FINAL` |
| Ansible | `ansible/` |

## Cablagem (dos desenhos do lab)

Etiquetas no rack: RT1-Zg = RT1.2, DHCP-SRV = RT1.3, MLS1 = SW6.1, MLS2 = SW6.2, SW1-Zg = SW6.4, SW2-Zg = SW6.5, RT1-Pl = RT6.1, SW1-Pl = SW4.3, RT1-St = RT1.1 (ISR 4451), SW1-St = SW4.4. A caixa grande na SW1-Zg Fa0/2 é o Server 1 (LibreNMS, 172.20.7.37).

| Local | Ligação |
|---|---|
| Zagreb | RT1-Zg G0/0 ↔ MLS1 Fa0/1, RT1-Zg G0/1 ↔ MLS2 Fa0/1, RT1-Zg G0/2 ↔ ISEP |
| Zagreb | MLS1 ↔ MLS2 (Fa0/2-3, Po1) |
| Zagreb | MLS1 Fa0/4 ↔ SW2 G0/1, MLS1 Fa0/5 ↔ SW1 G0/2, MLS2 Fa0/4 ↔ SW1 G0/1, MLS2 Fa0/5 ↔ SW2 G0/2 |
| Zagreb | SW1 Fa0/2 ↔ Server 1 (LibreNMS), SW1 Fa0/3 ↔ DHCP-SRV G0/0, SW1 Fa0/10 ↔ IP Phone ↔ PC1, SW2 Fa0/20 ↔ IP Phone ↔ PC2 |
| Pula | RT1-Pl G0/1 ↔ SW1-Pl Fa0/2, RT1-Pl G0/2 ↔ ISEP, SW1-Pl Fa0/1 ↔ PC3, SW1-Pl Fa0/16 ↔ IP Phone |
| Split | RT1-St G0/0/1 ↔ SW1-St Fa0/2, RT1-St G0/0/2 ↔ ISEP, SW1-St Fa0/1 ↔ PC4, SW1-St Fa0/16 ↔ IP Phone |

## Passo 0: consola

1. Ligar o cabo USB-to-Console (azul) ao PC e à porta **CONSOLE** do equipamento.
2. No Windows: *Gestor de Dispositivos > Portas (COM e LPT)* para ver o número da porta COM. Se não aparecer, instalar o driver do cabo (normalmente FTDI ou Prolific).
3. PuTTY / Tera Term: **Serial**, porta COMx, **9600** baud, 8 data bits, sem paridade, 1 stop bit, **flow control: None**.

## Passo 1: limpar tudo (Parte 1)

Em todos os equipamentos, pode ser em paralelo:

```
enable
erase startup-config
delete flash:vlan.dat      ! só nos switches
reload                     ! responder "no" se perguntar para guardar
```

Nos switches 2960/3560, depois do reload: `show sdm prefer` e, se não for `dual-ipv4-and-ipv6`, fazer `sdm prefer dual-ipv4-and-ipv6 default` + `reload`.

## Passo 2: IPs públicos (ANTES de colar os routers)

Nos 3 routers, só isto:

```
enable
configure terminal
interface GigabitEthernet0/2
 ip address dhcp
 no shutdown
end
show ip interface brief
show dhcp lease
```

No RT1-St a porta de Internet é a **GigabitEthernet0/0/2** (não G0/2).

Anotar o IP da porta de Internet de cada um e substituir nos 3 ficheiros dos routers:

| Placeholder | Router |
|---|---|
| `<IP_PUB_ZG>` | RT1-Zg |
| `<IP_PUB_PL>` | RT1-Pl |
| `<IP_PUB_ST>` | RT1-St |

## Passo 3: Zagreb

Por esta ordem:

1. **MLS1-Zg**: STP root, HSRP ativo e SVIs. Os outros dependem dele.
2. **MLS2-Zg**: Po1 e HSRP com o MLS1.
3. **SW1-Zg**
4. **SW2-Zg**
5. **RT1-Zg**: OSPF com os MLS, NAT, servidor NTP. Depois disto, Zagreb já sai para a Internet.
6. **DHCP-SRV**: colar até ao bloco `Parte 7`, sacar o firmware dos telefones (passo 6) e só depois colar a Parte 7.
7. **Server 1** (VM LibreNMS no PC da SW1 Fa0/2, IP 172.20.7.37/27, gw 172.20.7.35). Ver README, Parte 9.

Verificar: `show standby brief`, `show ip ospf neighbor` (RT1-Zg vê os 2 MLS), PCs de Zagreb recebem IP por DHCP e fazem ping a 8.8.8.8.

## Passo 4: Pula

1. **RT1-Pl** (até ao bloco `Parte 7`)
2. **SW1-Pl**

Verificar: `show crypto isakmp sa` (QM_IDLE com Zagreb), `show ip ospf neighbor` (vizinho no Tunnel102), PC3 faz ping ao PC1.

## Passo 5: Split

1. **RT1-St** (até ao bloco `Parte 7`)
2. **SW1-St**

Verificar: os 3 túneis em cima, cada router com 2 vizinhos OSPF, `show ip route` com as redes das 3 localizações e o `O*E2 0.0.0.0/0`. PC4 faz ping ao PC1 e ao PC3.

## Passo 6: telefones (Parte 7)

Em cada Call Manager (DHCP-SRV, RT1-Pl, RT1-St):

```
copy http://172.16.208.100/Materiais/Files/CCNA4/CP7912080004SCCP080108A.sbin flash:
dir flash: | include sbin
```

Ligar os telefones e ver o MAC de cada um (etiqueta atrás do telefone, ou no switch):

```
show mac address-table interface FastEthernet0/16
```

Substituir `<MAC_TEL_ZG1>`, `<MAC_TEL_ZG2>`, `<MAC_TEL_PL>`, `<MAC_TEL_ST>` e colar o bloco `Parte 7` de cada ficheiro. Testar com `show ephone registered` e chamadas 1001 → 2001 → 3001.

| Local | CME | Extensões |
|---|---|---|
| Zagreb | DHCP-SRV (172.20.7.36) | 1001 (SW1 Fa0/10), 1002 (SW2 Fa0/20) |
| Pula | RT1-Pl (172.20.11.65) | 2001 |
| Split | RT1-St (172.20.13.65) | 3001 |

Se um telefone não registar: `telephony-service` → `reset all`. O 7912 precisa de PoE ou de fonte própria.

## Passo 7: verificações finais

- **NTP (Parte 8)**: `show ntp associations` com `*` em todos.
- **NAT (Parte 6)**: de um PC da ISEP, `http://<IP_PUB_ZG>`, `https://<IP_PUB_ZG>` e `ssh cisco@<IP_PUB_ZG>` dão no DHCP-SRV.
- **SNMP/Syslog (Parte 9)**: adicionar os 10 equipamentos ao LibreNMS (comando no README, Parte 9).
- **ACLs (Parte 10)**: tabela de testes no README, Parte 10.

## Passo 8: WLC e APs (se estiverem no lab)

Não aparecem nos desenhos. Se existirem: README, Partes 1, 8 e 9 (secções WLC1-Zg).

## Passo 9: Ansible (Parte 11, extra)

A partir do PC1 (VLAN 20 ADMIN): `ansible/README.md`.

## Porquê esta ordem

- Os IPs públicos vêm primeiro porque o IPsec precisa deles nos dois lados de cada túnel.
- Zagreb vem antes das filiais porque tem o servidor NTP, o Server 1 e o CME de Zagreb, que são o destino das outras localizações.
- Os MLS vêm antes dos switches de acesso porque são o STP root e o gateway (HSRP) de todas as VLANs.
- O firmware dos telefones só se consegue sacar quando há Internet (NAT a funcionar), por isso a Parte 7 é a última.
- Em todos os ficheiros, a `access-class` das linhas VTY só deixa entrar SSH de ADMIN/STAFF: colar **sempre pela consola**.

## Diferenças em relação ao README e aos ficheiros antigos

- **Cablagem**: nos SW1-Pl/SW1-St o trunk para o router está na **Fa0/2** (era Fa0/1) e o telefone na **Fa0/16** (estava em shutdown). O MLS1 tem portas **Fa0/x** (era Gi1/0/x). O DHCP-SRV está na **Fa0/3** do SW1-Zg (era Fa0/1). O RT1-St usa **Gi0/0/1** (LAN) e **Gi0/0/2** (Internet).
- **CME de Zagreb**: o `ip source-address` e a `option 150` são o **172.20.7.36** (o DHCP-SRV). Com o 172.20.0.3 (vIP HSRP dos MLS) os telefones não registam.
- **Dial-peers**: as filiais apontam para o CME de Zagreb (172.20.7.36), não para o RT1-Zg (10.0.0.1 / 10.0.0.5).
- **NTP**: os SW1-Pl/SW1-St sincronizam com o RT1-Zg (172.20.7.97), como pede a Parte 8b (antes apontavam para o router local).
- **NAT**: a mesma ACL `NAT-ACL` (172.20.0.0/20) nos 3 routers, como pede a Parte 6a, com os túneis como `inside`.
- **OSPF**: `network <IP da interface> 0.0.0.0`, como pede a Parte 5b.
- **SSH no DHCP-SRV**: a ACL deixa entrar SSH de fora (ISEP) por causa do port forwarding da Parte 6d. Dentro da empresa continua a ser só ADMIN/STAFF.
- **DAI no SW1-Zg**: a Fa0/2 (Server 1) e a Fa0/3 (DHCP-SRV), ambas com IP fixo, são `ip arp inspection trust`. Sem isso, o LibreNMS ficava sem ARP na VLAN 10.
- **Pula**: a Communication é a **Loopback2** (a Loopback1 era a Design, que foi removida).
