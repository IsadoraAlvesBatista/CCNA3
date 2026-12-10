# Parte 11: Backup com Ansible (WSL)

No Windows (PowerShell como administrador):

```powershell
wsl --install -d Ubuntu
```

Dentro do Ubuntu (WSL):

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv sshpass
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible paramiko ansible-pylibssh
ansible-galaxy collection install cisco.ios ansible.netcommon
```

Copiar esta pasta `ansible/` para o WSL e correr:

```bash
cd ansible
ansible cisco -m cisco.ios.ios_command -a "commands='show clock'"
ansible-playbook backup.yml
ls backups/
```

O PC tem de estar ligado a uma porta da VLAN 20 (ADMIN) ou 30 (STAFF), por exemplo o PC1 no SW1-Zg Fa0/10. Doutra rede, a `SSH-ACL` (Parte 10d) recusa a ligação.
