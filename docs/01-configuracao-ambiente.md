# Configuração do Ambiente de Laboratório

## Pré-requisitos

- VirtualBox 7.x instalado ([download](https://www.virtualbox.org/))
- ISO do Kali Linux ([download](https://www.kali.org/get-kali/))
- OVA do Metasploitable 2 ([download](https://sourceforge.net/projects/metasploitable/))
- Mínimo 8 GB de RAM no host (2 GB para cada VM)
- 40 GB de espaço em disco

---

## Passo 1 — Criar a Rede Host-Only no VirtualBox

A rede **Host-Only** garante que as VMs se comuniquem entre si e com o host, mas **não tenham acesso à internet**, isolando completamente o laboratório.

1. Abrir o VirtualBox → Menu **Arquivo** → **Gerenciador de Redes do Host**
2. Clicar em **Criar** para adicionar um novo adaptador (ex: `vboxnet0`)
3. Configurar:
   - **Endereço IPv4:** `192.168.56.1`
   - **Máscara:** `255.255.255.0`
4. Na aba **Servidor DHCP**, desmarcar "Habilitar Servidor" (usaremos IP estático)

---

## Passo 2 — Instalar e Configurar o Kali Linux

### 2.1 Criar a VM

| Configuração | Valor |
|---|---|
| Nome | Kali-Atacante |
| Tipo | Linux |
| Versão | Debian (64-bit) |
| RAM | 2048 MB |
| Disco | 25 GB (dinâmico) |
| Rede | Adaptador 1: Host-Only (vboxnet0) |

### 2.2 Instalar o Kali Linux

1. Iniciar a VM com a ISO do Kali montada
2. Seguir a instalação padrão (Graphical Install)
3. Usuário: `kali` / Senha: `kali`

### 2.3 Configurar IP Estático

```bash
# Editar o arquivo de configuração de rede
sudo nano /etc/network/interfaces
```

Adicionar:
```
auto eth0
iface eth0 inet static
    address 192.168.56.101
    netmask 255.255.255.0
    gateway 192.168.56.1
```

```bash
# Reiniciar o serviço de rede
sudo systemctl restart networking

# Verificar o IP
ip addr show eth0
```

### 2.4 Verificar o Medusa

```bash
# O Medusa já vem pré-instalado no Kali. Verificar:
medusa -V

# Caso não esteja instalado:
sudo apt update && sudo apt install medusa -y

# Verificar módulos disponíveis
medusa -d
```

**Módulos relevantes para este projeto:**
```
  + ftp.mod       : Brute force module for FTP sessions
  + http.mod      : Brute force module for HTTP
  + smbnt.mod     : Brute force module for SMB (NT)
  + ssh.mod       : Brute force module for SSH v2 sessions
```

---

## Passo 3 — Importar e Configurar o Metasploitable 2

### 3.1 Importar a VM

1. Descompactar o arquivo `.zip` do Metasploitable 2
2. No VirtualBox: **Novo** → Usar disco existente (`.vmdk`)
3. Ou: **Arquivo** → **Importar Appliance** (se for `.ova`)

| Configuração | Valor |
|---|---|
| Nome | Metasploitable2-Alvo |
| Tipo | Linux |
| Versão | Ubuntu (64-bit) |
| RAM | 1024 MB |
| Rede | Adaptador 1: Host-Only (vboxnet0) |

### 3.2 Login Padrão

```
Usuário: msfadmin
Senha:   msfadmin
```

### 3.3 Configurar IP Estático

```bash
# Editar a configuração de rede
sudo nano /etc/network/interfaces
```

Adicionar:
```
auto eth0
iface eth0 inet static
    address 192.168.56.102
    netmask 255.255.255.0
    gateway 192.168.56.1
```

```bash
# Reiniciar a rede
sudo /etc/init.d/networking restart

# Verificar
ifconfig eth0
```

---

## Passo 4 — Validar a Conectividade

### Do Kali para o Metasploitable:
```bash
ping -c 4 192.168.56.102
```

**Saída esperada:**
```
PING 192.168.56.102 (192.168.56.102) 56(84) bytes of data.
64 bytes from 192.168.56.102: icmp_seq=1 ttl=64 time=0.523 ms
64 bytes from 192.168.56.102: icmp_seq=2 ttl=64 time=0.321 ms
...
4 packets transmitted, 4 received, 0% packet loss
```

### Do Metasploitable para o Kali:
```bash
ping -c 4 192.168.56.101
```

---

## Passo 5 — Reconhecimento Inicial (Nmap)

A partir do Kali, escanear os serviços do alvo:

```bash
# Scan rápido das portas mais comuns
nmap -sV 192.168.56.102
```

**Serviços esperados no Metasploitable 2:**

| Porta | Serviço | Versão |
|---|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Linux telnetd |
| 80 | HTTP | Apache 2.2.8 |
| 139 | NetBIOS-SSN | Samba 3.x |
| 445 | SMB | Samba 3.x |
| 3306 | MySQL | MySQL 5.0.51a |

---

## Passo 6 — Acessar o DVWA

1. No navegador do Kali, acessar: `http://192.168.56.102/dvwa`
2. Login: `admin` / `password`
3. Ir em **"DVWA Security"** e configurar para **"Low"**
4. Clicar em **"Create / Reset Database"** (primeira vez)

---
