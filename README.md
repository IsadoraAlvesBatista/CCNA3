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
