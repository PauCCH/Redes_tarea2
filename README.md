# Tarea Corta II — VPN con OpenVPN y Ansible

**Instituto Tecnológico de Costa Rica**
**Escuela de Ingeniería en Computación**
**Redes (IC7602) — Verano 2026-2027**

| Estudiante | Carné |
|---|---|
| María Paula Castillo Chinchilla | 2024181394 |

## Descripción

Instalación y configuración automatizada de un servidor VPN con **OpenVPN** en Ubuntu Server 24.04, mediante **Ansible**. La VPN es de capa 3: usa una interfaz virtual TUN y transporta los paquetes IP cifrados sobre UDP. Cada cliente se autentica con su propio certificado X.509, y el servidor le da salida a Internet con IP forwarding y NAT.

## Arquitectura

```mermaid
flowchart LR
    subgraph pc["Computadora con Windows 11"]
        ans["Nodo de control: Ansible en WSL2"]
        cli["Cliente: OpenVPN Connect, 10.8.0.x"]
    end
    subgraph vm["VM vpn-server en VirtualBox, red en modo puente"]
        ssh["SSH, TCP 22"]
        ovpn["OpenVPN, tun0: 10.8.0.1"]
        nat["IP forwarding y NAT con nftables"]
    end
    ans -->|"SSH / TCP 22"| ssh
    cli <-->|"Túnel cifrado / UDP 1194"| ovpn
    ovpn --> nat
    nat --> net["Internet IPv4"]
```

### Recorrido de un paquete

```mermaid
flowchart TB
    a["1. Una aplicación envía un paquete IP: origen 10.8.0.x"] --> b["2. La tabla de rutas lo dirige a la interfaz TUN"]
    b --> c["3. OpenVPN lo cifra y lo encapsula en UDP 1194"]
    c --> d["4. El servidor lo recibe, lo descifra y lo entrega en tun0"]
    d --> e["5. El kernel lo reenvía hacia la interfaz de salida (IP forwarding)"]
    e --> f["6. NAT cambia el origen 10.8.0.x por la IP del servidor"]
    f --> g["7. El paquete sale hacia Internet"]
```

### Orden de las tareas de Ansible

```mermaid
flowchart LR
    i["install.yml: paquetes"] --> p["pki.yml: CA y certificados"] --> n["network.yml: forwarding, firewall y NAT"] --> s["server.yml: servicio OpenVPN"] --> c["clients.yml: perfiles .ovpn"]
```

## Estructura del repositorio

```text
.
├── README.md
├── .gitattributes
└── T2/
    ├── .gitignore              # Excluye llaves y perfiles
    ├── site.yml                # Playbook principal
    ├── inventory/hosts.ini     # Servidor administrado y conexión SSH
    ├── group_vars/vpn.yml      # Variables de la VPN
    └── roles/openvpn/
        ├── tasks/              # main, install, pki, network, server, clients, client
        ├── handlers/main.yml   # Recarga nftables y reinicia OpenVPN
        └── templates/          # nftables, servidor y perfil de cliente (Jinja2)
```

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| WSL2 con Ubuntu | 24.04 | Nodo de control |
| Ansible Core | 2.16.3 | Automatización |
| VirtualBox | 7.2.24 | Hipervisor de la VM |
| Ubuntu Server | 24.04.5 LTS | Servidor VPN |
| OpenVPN, Easy-RSA y nftables | Paquetes de Ubuntu 24.04 | VPN, certificados, firewall y NAT |
| OpenVPN Connect | 3.9.1 | Cliente en Windows |

## Prerrequisitos

- Windows con WSL2 y Ubuntu, o un sistema Linux o macOS.
- Una VM con Ubuntu Server 24.04, una interfaz IPv4 con salida a Internet, OpenSSH, Python 3 y un usuario con `sudo`.
- Un cliente compatible con OpenVPN.
- La VM debe ser alcanzable por TCP 22 y UDP 1194. Con VirtualBox se usa un **adaptador puente**.

## Ejecución

Los comandos se ejecutan en Ubuntu (WSL), salvo donde se indica.

### 1. Preparar el nodo de control

```bash
sudo apt update
sudo apt install -y ansible-core git openssh-client
```

Si el repositorio está en una carpeta de Windows (`/mnt/c`), se agrega esto a `/etc/wsl.conf` para que se conserven los permisos de Linux:

```ini
[automount]
options = "metadata,umask=022,fmask=133"
```

Después se ejecuta `wsl --shutdown` en PowerShell y se vuelve a abrir Ubuntu.

### 2. Crear la llave SSH y copiarla a la VM

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/vpn-lab.pem
ssh-copy-id -i ~/.ssh/vpn-lab.pem.pub ubuntu@<IP_DE_LA_VM>
```

### 3. Clonar y configurar

```bash
git clone https://github.com/PauCCH/Redes_tarea2.git
cd Redes_tarea2/T2
```

| Archivo | Qué cambiar |
|---|---|
| `inventory/hosts.ini` | `ansible_host`, usuario y ruta de la llave |
| `group_vars/vpn.yml` | `vpn_endpoint` y, si se desea, `vpn_clients` |

### 4. Probar la conexión

```bash
ansible-inventory -i inventory/hosts.ini --graph
ansible vpn -i inventory/hosts.ini -m ansible.builtin.ping
```

### 5. Ejecutar el playbook

```bash
ansible-playbook -i inventory/hosts.ini site.yml --syntax-check
ansible-playbook -i inventory/hosts.ini site.yml --ask-become-pass
```

`--ask-become-pass` pide la contraseña de `sudo` de la VM. No hace falta si el usuario tiene `sudo` sin contraseña.

### 6. Conectar un cliente

Los perfiles quedan en `T2/profiles/`. Se importa `estudiante1.ovpn` en OpenVPN Connect y se activa la conexión. Cada persona o dispositivo debe usar su propio perfil.

> Un archivo `.ovpn` contiene una llave privada: es una credencial y no se debe publicar.

## Resultados

### 5.1 Ansible y máquina virtual

- Ansible Core 2.16.3 con Python 3.12.3 en WSL2.
- VM `vpn-server`: 2 CPU, 2 GB de RAM, 15 GB de disco y un adaptador en modo puente.

Verificación en la VM por SSH, antes de ejecutar el playbook:

| Comando | Resultado |
|---|---|
| `cat /etc/os-release` | Ubuntu 24.04.5 LTS (Noble Numbat) |
| `python3 --version` | Python 3.12.3 |
| `ip -4 address` | `enp0s3` con `192.168.5.187/24`; todavía no existe `tun0` |
| `ip route` | `default via 192.168.5.50 dev enp0s3` |
| `ls -l /dev/net/tun` | `crw-rw-rw- 1 root root 10, 200`: el dispositivo TUN está disponible |
| `sudo -n true` | `sudo: a password is required`, por lo que se usa `--ask-become-pass` |

### 5.2 Inventario y conexión

```text
@all:
  |--@ungrouped:
  |--@vpn:
  |  |--vpn-server
```

```text
vpn-server | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

El módulo `ping` prueba SSH y la ejecución de Python en el servidor; no envía un ping ICMP.

### 5.3 a 5.7 Rol `openvpn`

| Subsección | Archivos | Resultado esperado en el servidor |
|---|---|---|
| 5.3 | `install.yml` | Paquetes instalados y directorio de la PKI con modo `0700` |
| 5.4 | `pki.yml` | CA, certificado del servidor, uno por cliente y llave `tls-crypt` |
| 5.5 | `network.yml`, `nftables.conf.j2` | IP forwarding, firewall y NAT |
| 5.6 | `server.yml`, `server.conf.j2`, `handlers/main.yml` | Servicio `openvpn-server@server` activo |
| 5.7 | `clients.yml`, `client.yml`, `client.ovpn.j2` | Un perfil `.ovpn` por cliente en el nodo de control |

`--syntax-check` termina sin errores.

### 5.8 Ejecución e idempotencia

| Ejecución | ok | changed | unreachable | failed |
|---|---|---|---|---|
| Primera | 26 | 18 | 0 | 0 |
| Segunda | 23 | **0** | 0 | 0 |

En la segunda ejecución no se regeneraron certificados ni se cambiaron las reglas. Hay tres resultados `ok` menos porque:

- Los dos handlers no se ejecutaron, ya que ninguna tarea notificó cambios.
- La tarea "Habilitar forwarding en el kernel" se omitió (`skipped=1`), porque el forwarding ya estaba activo.

| Verificación | Resultado |
|---|---|
| `systemctl is-active openvpn-server@server` | `active` |
| `ip -4 addr show tun0` | `inet 10.8.0.1/24` |
| `ss -lun` | Escucha en UDP `0.0.0.0:1194` |
| `sysctl net.ipv4.ip_forward` | `1` |
| `ls -l profiles/` | `estudiante1.ovpn` y `estudiante2.ovpn`, con permisos `-rw-------` |
| `nft list ruleset` | Tablas `vpn_filter` (política `drop`) y `vpn_nat` (`masquerade`), sin reglas duplicadas |

### 5.9 Conexión y análisis del tráfico

| Prueba | Antes de conectar | Conectado |
|---|---|---|
| IP pública del cliente | `190.x.x.x` | La misma, e igual a la del servidor |
| IP del túnel | Ninguna | `10.8.0.2/24` |
| Rutas `0.0.0.0/1` y `128.0.0.0/1` | No existen; la ruta por defecto usa `192.168.5.50` | Ambas van por `10.8.0.1` |
| `ping 10.8.0.1` | Sin respuesta (100 % perdidos) | Responde |

Capturas: [antes, IP](T2/docs/img/5.9.antesConectar.png), [antes, rutas](T2/docs/img/5.9.antesConectar2.png), [conectado](T2/docs/img/5.9.despuesVPN.png) y [tráfico en el servidor](T2/docs/img/ping.png).

La VM y el cliente salen a Internet por el mismo router, así que la IP pública es la misma antes y después de conectarse. Por eso el túnel se demuestra con las rutas, la IP TUN, las capturas de tráfico y los contadores de NAT.

**Interfaz física (`enp0s3`):** solo se ven datagramas UDP cifrados entre el cliente y el servidor. No se distingue que dentro va un ping a `1.1.1.1`.

```text
IP 192.168.5.184.58307 > 192.168.5.187.1194: UDP, length 84
IP 192.168.5.187.1194 > 192.168.5.184.58307: UDP, length 84
```

**Interfaz del túnel (`tun0`):** se ven los paquetes IP originales, ya descifrados.

```text
IP 10.8.0.2 > 1.1.1.1: ICMP echo request, id 1, seq 1042, length 40
IP 1.1.1.1 > 10.8.0.2: ICMP echo reply, id 1, seq 1042, length 40
```

**Contadores de nftables:** el tráfico del cliente pasó por las reglas de reenvío y de NAT.

```text
iifname "tun0" oifname "enp0s3" ip saddr 10.8.0.0/24 counter packets 130 bytes 22346 accept
ip saddr 10.8.0.0/24 oifname "enp0s3" counter packets 110 bytes 11669 masquerade
```

El contador de NAT es menor que el de reenvío, porque la tabla de NAT solo evalúa el primer paquete de cada conexión.

## Problemas encontrados

| Problema | Solución |
|---|---|
| WSL no conserva los permisos de Linux en `/mnt/c`, y Ansible marcaría cambios en `profiles/` en cada ejecución | Opción `metadata` en `/etc/wsl.conf` |
| Algunas líneas del enunciado aparecen cortadas en el PDF (inventario, reglas de nftables y expresión regular) | Se unieron en una sola línea, como requiere cada formato |
| Los finales de línea de Windows (CRLF) pueden dañar archivos usados en Linux | `.gitattributes` con `eol=lf` |
| La computadora entró en suspensión y congeló la VM durante la instalación | Evitar la suspensión mientras la VM trabaja |
| `sudo` pide contraseña en la VM local | Opción `--ask-become-pass` |

## Recomendaciones

1. Guardar las llaves privadas y los perfiles `.ovpn` fuera del repositorio, y crear el `.gitignore` antes del primer commit.
2. Dar un certificado distinto a cada cliente.
3. En producción, proteger la CA con contraseña y mantenerla en un equipo separado del servidor VPN.
4. Definir un procedimiento de renovación y revocación de certificados.
5. Comprobar la regla de SSH antes de aplicar un firewall con política `drop`, porque un error puede dejar el servidor inaccesible.
6. Validar los archivos antes de aplicarlos, con `--syntax-check` en Ansible y `nft -c` en nftables.
7. Ejecutar el playbook dos veces y revisar que la segunda no haga cambios.
8. Elegir una red para la VPN que no se traslape con la de la casa, la oficina o el servidor.
9. Reservar la IP del servidor en el router o usar un nombre DNS.
10. Mantener en `group_vars` los valores que cambian, en vez de repetirlos en tareas y plantillas.

## Conclusiones

1. Ansible permite describir el estado deseado del servidor, y de hecho, ese código también sirve como documentación de la configuración.
2. La idempotencia depende de cómo se escribe cada tarea, por ejemplo, los comandos de Easy-RSA necesitan `creates` para no volver a generar los certificados.
3. Se permite usar el mismo rol en otro servidor cambiando pocos valores, si separamos el inventario, variables, tareas y plantillas.
4. Los handlers solo se ejecutan cuando una tarea notifica un cambio, lo que evita reinicios innecesarios.
5. La VPN funciona con cualquier aplicación sin tener que modificarla, porque la interfaz TUN trabaja con paquetes IP.
6. OpenVPN encapsula un paquete IP completo dentro de otro, puesto que en la red se ve tráfico UDP 1194, y no el contenido ni el destino original.
7. UDP es adecuado para el túnel, porque las conexiones TCP internas ya se encargan de las retransmisiones.
8. El servidor comprueba al cliente y el cliente comprueba al servidor.
9. Cifrar no basta para dar acceso a Internet, ya que también se necesitan rutas, IP forwarding, reglas de firewall y NAT.
10. La IP pública no siempre demuestra que una VPN funciona. Cuando el cliente y el servidor comparten la salida a Internet, hay que analizar rutas, interfaces y capturas.

## Referencias

### Enunciado

El código de los playbooks, tareas, handlers y plantillas proviene del enunciado de la *Tarea Corta II* del curso Redes (IC7602). Se corrigieron las líneas cortadas y la indentación, y se adaptaron los valores al ambiente propio.

### Uso de inteligencia artificial

Se utilizó Claude Code para planificar el trabajo, transcribir el código del enunciado, validar la sintaxis, creación de diagramas y organizar la información para redactar esta documentación.

### Documentación

- Ansible: <https://docs.ansible.com>
- OpenVPN 2.6, manual de referencia: <https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual.html>
- Easy-RSA: <https://easy-rsa.readthedocs.io>
- nftables: <https://wiki.nftables.org>
- Configuración de WSL: <https://learn.microsoft.com/windows/wsl/wsl-config>
