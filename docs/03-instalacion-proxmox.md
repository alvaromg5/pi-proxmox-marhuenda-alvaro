# 03-instalacion-proxmox

# Fase 3. Instalación de Proxmox

## Objetivo
Instalación máquina proxmox y configuración.

## Procedimiento

### 1. Abre VirtualBox en tu equipo y registra su version.
- Oracle VirtualBox -->
[Versión VirtualBox](../evidencias/Sesion04_05/capturas-o-salidas/04img1.png)

### 2-3. Crea una VM Linux de 64 bits para Proxmox con CPU, RAM y VDI del diseno.
#### Según: [Requisitos recomendados](./01-inventario-hardware.md#1-puedo-instalar-proxmox-en-este-equipo)
#### Al crear la máquina se le asigna:
- SO: Debian 13x 64 bits --> [Sistema operativo](../evidencias/Sesion04_05/capturas-o-salidas/04img2.png)
- CPU: 1 Procesador, 4 Núcleos --> [Procesadores asignados](../evidencias/Sesion04_05/capturas-o-salidas/04img3.png)
- RAM: 8 GB de RAM --> [RAM Asignada](../evidencias/Sesion04_05/capturas-o-salidas/04img4.png)
- VDI: 64 GB --> [Espacio disco asignado](../evidencias/Sesion04_05/capturas-o-salidas/04img5.png)

### 4. Configura los adaptadores NAT y solo-anfitrion conforme al diseño local.
### Creación adaptadores: Según --> [Diseño de red](./02-diagrama-red.md)
Se usará **VBnat** para la interfaz ``vmbr0`` y **vboxnet0** para la interfaz ``vmbr1``
![Adaptadores creados](../evidencias/Sesion04_05/capturas-o-salidas/04img6host.png)<br>
[Adaptador para red host](../evidencias/Sesion04_05/capturas-o-salidas/04img6host.png)<br><br>
![Adaptador para red nat](../evidencias/Sesion04_05/capturas-o-salidas/04img6nat.png)<br>
[Adaptador para red nat](../evidencias/Sesion04_05/capturas-o-salidas/04img6nat.png)<br>

Añadimos dos adaptadores de red a la máquina proxmox, uno con **VBnat** y otro con **vboxnet0**.

### 5. Con la VM apagada, habilita virtualizacion anidada si esta disponible y necesitas VMs KVM internas; comprueba luego su funcionamiento real.
### Activar virtualización anidada en VirtualBox
![Virtualización anidada](../evidencias/Sesion04_05/capturas-o-salidas/04img7.jpeg)<br>
[Virtualización anidada](../evidencias/Sesion04_05/capturas-o-salidas/04img7.png)

### 6. Monta la ISO autorizada e instala Proxmox dentro del VDI, no sobre el host.
Montamos la ISO de **proxmox** ``(proxmox-ve_9.2-1.iso)`` en la máquina virtual.<br>
[ISO](../evidencias/Sesion04_05/capturas-o-salidas/04img8.png)

**Proxmox instalado:** [Proxmox](../evidencias/Sesion04_05/capturas-o-salidas/04img9.png)

### 7. Configura IP de gestion, hostname y DNS; abre el panel desde el navegador del mismo equipo anfitrion.
Configuramos la dirección IP y el puente al adaptador de red ``vboxnet0`` que tiene la red "only-host". El DNS correspondiente y el hostname en /etc/hostname y vinculamos el hostname a mi IP local en /etc/hosts.<br>
[Configuración IP](../evidencias/Sesion04_05/capturas-o-salidas/04img10.png)<br>
[Configuración DNS](../evidencias/Sesion04_05/capturas-o-salidas/04img11.png)<br>

### Entramos al panel desde el equipo anfitrión
[Panel general PROXMOX](../evidencias/Sesion04_05/capturas-o-salidas/04img12.jpeg)
![Panel PROXMOX](../evidencias/Sesion04_05/capturas-o-salidas/04img12.jpeg)<br>

[Panel Red](../evidencias/Sesion04_05/capturas-o-salidas/04img13.jpeg)

[Panel almacenamiento](../evidencias/Sesion04_05/capturas-o-salidas/04img14.jpeg)

-----------------------------------------------------------------------

# Fase 4. Configuración base del nodo

## Objetivo
Comprobaciones y revisiones

## Procedimiento

### 1. Revisa dónde se guardará cada cosa
[/datacenter/storage](../evidencias/Sesion04_05/capturas-o-salidas/05img3.png)<br><br>
Muestra lo siguiente:
#### local<br>
🟢 Enabled: Yes

    Tipo: Directory

    Ruta: /var/lib/vz

    Contenido admitido:

        Backup

        Import

        ISO image

        Container template

    Uso: guardar imágenes ISO, plantillas y copias de seguridad.

#### local-lvm<br>
🟢 Enabled: Yes

    Tipo: LVM-Thin

    Contenido admitido:

        Disk image

        Container

    Uso: guardar los discos de las máquinas virtuales y contenedores.

> Lo comparamos con los siguientes comandos en la consola del nodo:<br>
[pvesm status](../evidencias/Sesion04_05/capturas-o-salidas/pvesm.txt)<br>
[df -h](../evidencias/Sesion04_05/capturas-o-salidas/inf_discos.txt)
[lsblk](../evidencias/Sesion04_05/capturas-o-salidas/lsblk.txt)
[findmnt](../evidencias/Sesion04_05/capturas-o-salidas/findmnt.txt)
[lvs](../evidencias/Sesion04_05/capturas-o-salidas/lvs.txt)

### Ampliación: añade un segundo disco virtual

El objetivo es disponer de un segundo disco dedicado a las copias de seguridad de las máquinas virtuales.

#### 1A. Comprobación de los discos actuales

Antes de añadir el segundo disco, comprobamos los dispositivos de almacenamiento del nodo mediante el siguiente comando:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

![Discos antes de la ampliación](../evidencias/Sesión06/capturas-o-salidas/06img1.png)

#### 2A. Creación del segundo disco en VirtualBox

Apagamos la máquina Proxmox y desde Configuración > Almacenamiento añadimos un nuevo disco al controlador SATA.

Características del nuevo disco:

| Parámetro | Valor |
|---|---|
| Nombre | pve-datos.vdi |
| Formato | VDI |
| Tipo | Dinámico |
| Capacidad | 25 GiB |
| Uso | Copias de seguridad |

![Segundo disco VirtualBox](../evidencias/Sesión06/capturas-o-salidas/06img2.png)

#### 3A. Identificación del nuevo disco

Volvemos a arrancar Proxmox y ejecutamos de nuevo el comando:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Comparamos el resultado anterior con el actual para identificar el nuevo disco y diferenciarlo del disco donde está instalado Proxmox.

![Discos después de la ampliación](../evidencias/Sesión06/capturas-o-salidas/06img3.png)

#### 4A. Creación del almacenamiento

> Nodo > Disks

Comprobamos que el nuevo disco no está siendo utilizado.

![Discos Proxmox](../evidencias/Sesión06/capturas-o-salidas/06img4.png)

> Nodo > Disks > Directory > Create: Directory

Seleccionamos únicamente el nuevo disco y lo configuramos de la siguiente manera:

| Parámetro | Valor |
|---|---|
| Disk | [Dispositivo identificado] |
| Filesystem | ext4 |
| Name | copias-disco |
| Add Storage | Yes |

![Creación del almacenamiento](../evidencias/Sesión06/capturas-o-salidas/06img5.png)

#### 5A. Configuración del almacenamiento

> Datacenter > Storage > copias-disco > Edit

Configuramos el almacenamiento para que únicamente se utilice para las copias de seguridad.

| Parámetro | Valor |
|---|---|
| ID | copias-disco |
| Directory | /mnt/pve/copias-disco |
| Content | VZDump backup file |
| Nodes | pve-amg |
| Shared | No |
| Enabled | Yes |

![Configuración del almacenamiento](../evidencias/Sesión06/capturas-o-salidas/06img6.png)

#### 6A. Comprobación del montaje

Desde la consola del nodo ejecutamos los siguientes comandos:

```bash
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status
```
[lsblk -f](../evidencias/Sesión06/capturas-o-salidas/lsblk-f.txt)<br>
[findmnt](../evidencias/Sesión06/capturas-o-salidas/findmnt.txt)<br>
[df -h](../evidencias/Sesión06/capturas-o-salidas/df-h.txt)<br>
[pvesm](../evidencias/Sesión06/capturas-o-salidas/pvesm.txt)<br>

Con estos comandos comprobamos el sistema de archivos, el punto de montaje, el espacio disponible y el estado del nuevo almacenamiento.

#### 7A. Comprobación después de reiniciar

Reiniciamos el nodo y volvemos a ejecutar los comandos anteriores para comprobar que el almacenamiento sigue montado y activo.

![Comprobación después del reinicio](../evidencias/Sesión06/capturas-o-salidas/06img7.png)

> [!IMPORTANT]
> Aunque disponemos de dos discos virtuales diferentes, ambos se encuentran en el mismo disco físico. Por lo tanto, si este falla, se podrían perder tanto las máquinas virtuales como las copias de seguridad.

### 2. Relaciona las interfaces con tu diseño
> En Nodo > System > Network
![network](../evidencias/Sesion04_05/capturas-o-salidas/05img4.png)

> Comprobando en el nodo:<br>
[ip -br addr](../evidencias/Sesion04_05/capturas-o-salidas/conf_red.txt)<br>
[Ip route](../evidencias/Sesion04_05/capturas-o-salidas/ip_route.txt)

![Esquema de red Proxmox](../evidencias/Sesion04_05/capturas-o-salidas/05esquema_red.svg)

#### Se han identificado las dos interfaces, sus bridges, las direcciones IP y la puerta de enlace, están correctamente.

### 3. Revisa quién puede administrar el nodo
> **Actualmente solo existe el usuario "root"**
![usuarios](../evidencias/Sesion04_05/capturas-o-salidas/05img5.png)
> **Y los siguientes roles:**
![roles](../evidencias/Sesion04_05/capturas-o-salidas/05img6.png)

### Crear y probar un acceso limitado
>#### 1. Crear la cuenta de prueba   
![Creacion_usuario](../evidencias/Sesion04_05/capturas-o-salidas/05img7.png)

>#### 2. Entra sin asignarle un rol<br>
Al entrar este usuario no puede ver toda la información del nodo.<br>
[Panel_usuario](../evidencias/Sesion04_05/capturas-o-salidas/05img8.png)

>#### 3. Crear el rol<br>
Rol creado con privilegios sys.audit.<br>
![Rol_creado](../evidencias/Sesion04_05/capturas-o-salidas/05img9.png)

>#### 4. Asígnalo al nodo<br>
![Rol_Asignado](../evidencias/Sesion04_05/capturas-o-salidas/05img10.png)

>#### 5. Comprueba una operación permitida y otra denegada.<br>
[Operación permitida_status](../evidencias/Sesion04_05/capturas-o-salidas/05img11.png)<br>
[Operación denegada_syslog](../evidencias/Sesion04_05/capturas-o-salidas/05img12.png)

>#### 6. Retira el permiso y repite la consulta<br>
Eliminamos el rol de Aula-Lectura al usuario creado.<br>
Volvemos a cargar la página.<br>
[Opearación denegada_status](../evidencias/Sesion04_05/capturas-o-salidas/05img13.png)

>#### 7. Guarda lo que has comprobado
| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| `amg-lectura@pve`, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Se ha podido iniciar sesión, pero el usuario no podía consultar la información del nodo al no tener permisos asignados. |
| Con `AulaLectura` en el nodo | Consultar `status` | Permitido | HTTP 200. Se muestra la información del nodo en formato JSON, ya que el usuario dispone del privilegio `Sys.Audit`. |
| Con `AulaLectura` en el nodo | Consultar `syslog` | Denegado, HTTP 403 | HTTP 403. No se permite consultar los registros del sistema porque el rol no incluye el privilegio `Sys.Syslog`. |
| Tras retirar la asignación | Consultar `status` | Denegado, HTTP 403 | HTTP 403. Al retirar la asignación del rol, el usuario pierde el privilegio `Sys.Audit` y deja de tener acceso a la información del nodo. |

### Usuarios y permisos final
| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesitas |
|---|---|---|---|---|
| `root@pam` | Panel de Proxmox | Administración completa | Toda la instalación (/) | Configuración, administración y recuperación del nodo. |
| `amg-lectura@pve` | Panel de Proxmox | Sin permisos tras retirar la asignación de AulaLectura | Sin ámbito asignado actualmente | Realizar pruebas de acceso limitado al nodo. |

Inicialmente solo existía el usuario root@pam, que no
es una cuenta limitada ya que dispone de todos los
permisos de administración.

### Acceso de red y recuperación

#### 1. Configuración de las reglas

> Nodo > Firewall > Add

Creamos dos reglas para permitir el acceso al panel
web y mediante SSH desde el equipo anfitrión.

| Dirección | Acción | Interfaz | Origen | Protocolo | Puerto destino |
|---|---|---|---|---|---|
| IN | ACCEPT | vmbr1 | 192.168.56.1/32 | TCP | 8006 |
| IN | ACCEPT | vmbr1 | 192.168.56.1/32 | TCP | 22 |

![Reglas firewall](../evidencias/Sesión06/capturas-o-salidas/06img8.png)

#### 2. Activación del firewall

> Datacenter > Firewall > Options

Activamos el firewall con las siguientes políticas:

- Input Policy: DROP
- Output Policy: ACCEPT

![Firewall Datacenter](../evidencias/Sesión06/capturas-o-salidas/06img9.png)

> Nodo > Firewall > Options

Activamos también el firewall del nodo.

![Firewall Nodo](../evidencias/Sesión06/capturas-o-salidas/06img10.png)

#### 3. Comprobaciones

Comprobamos que seguimos teniendo acceso al panel
web de Proxmox después de activar el firewall.

![Acceso web](../evidencias/Sesión06/capturas-o-salidas/06img11.png)

Comprobamos también el acceso mediante SSH.

![Acceso SSH](../evidencias/Sesión06/capturas-o-salidas/06img12.png)

#### 4. Medidas de aislamiento y recuperación

Se ha dejado el firewall activado tanto en el Datacenter
como en el nodo, con reglas que permiten el acceso
administrativo desde el equipo anfitrión.

Además, disponemos de dos redes:

- **Host-only (vmbr1):** comunicación interna y
  administración del laboratorio.
- **NAT (vmbr0):** salida a Internet sin exponer
  directamente el laboratorio a la red exterior.

En caso de perder el acceso al panel web, podemos
acceder desde la consola de VirtualBox y desactivar
el firewall mediante el siguiente comando:

```bash
pvesh set /cluster/firewall/options --enable 0
```

### 4. Ajusta el reparto de recursos
> [!IMPORTANT]
> Los datos de hardware cambian respecto al del inventario ya que esos datos se tomaron sobre ordenadores que al final no se usaron

Se ha comprobado el equipo anfitrión dispone de un procesador Intel Core i3-12100 de 4 núcleos y 8 hilos, 16 GiB de RAM y en la máquina virtual disponemos de 64 GB dinámicos:

| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---:|---:|---|---|
| **Nodo Proxmox** | 4 vCPU compartidas | 2 GiB de reserva | 64 GiB de disco virtual total | Sistema operativo, hipervisor y servicios de administración. |
| **srv-aso** | 2 vCPU | 2,5 GiB | 12 GiB (`local-lvm`) | Servidor principal del laboratorio. |
| **cli-linux** | 1 vCPU | 2 GiB | 6 GiB (`local-lvm`) | Cliente ligero para realizar pruebas de conectividad y servicios. |
| **Plantillas, ISO y copias** | — | — | 20,1 GiB libres actualmente en `local` y almacenamiento externo | Guardar imágenes ISO, plantillas y realizar copias de seguridad. |
| **Margen del nodo** | Compartida | 1,5 GiB | 2,07 GiB previstos en `local-lvm` | Evitar saturar los recursos del nodo. |
| **Reserva del anfitrión** | CPU compartida | 8 GiB | Almacenamiento físico | Permitir el correcto funcionamiento del equipo anfitrión y VMware. |

>![RepartoRecursos](../evidencias/Sesion04_05/capturas-o-salidas/05reparto_recursos.svg)

## Comandos usados

```bash
hostnamectl
ip -br addr
pveversion
df -h
pvesm status
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
lvs -o lv_name,vg_name,lv_size,data_percent,metadata_percent
```
### Salidas en:

### Sesion 04-05

- [hostnamectl](../evidencias/Sesion04_05/capturas-o-salidas/hostname.txt)
- [ip -br addr](../evidencias/Sesion04_05/capturas-o-salidas/conf_red.txt)
- [Ip route](../evidencias/Sesion04_05/capturas-o-salidas/ip_route.txt)
- [pveversion](../evidencias/Sesion04_05/capturas-o-salidas/pveversion.txt)
- [conf_red](../evidencias/Sesion04_05/capturas-o-salidas/conf_red.txt)
- [df -h](../evidencias/Sesion04_05/capturas-o-salidas/inf_discos.txt)
- [pvesm](../evidencias/Sesion04_05/capturas-o-salidas/pvesm.txt)
- [inf_disco](../evidencias/Sesion04_05/capturas-o-salidas/inf_discos.txt)
- [lsblk](../evidencias/Sesion04_05/capturas-o-salidas/lsblk.txt)
- [findmnt](../evidencias/Sesion04_05/capturas-o-salidas/findmnt.txt)
- [lvs](../evidencias/Sesion04_05/capturas-o-salidas/lvs.txt)

### Sesion 06

- [lsblk -f](../evidencias/Sesión06/capturas-o-salidas/lsblk-f.txt)
- [findmnt](../evidencias/Sesión06/capturas-o-salidas/findmnt.txt)
- [df -h](../evidencias/Sesión06/capturas-o-salidas/df-h.txt)
- [pvesm](../evidencias/Sesión06/capturas-o-salidas/pvesm.txt)

## Evidencias

### Sesion 04-05

- [Versión VirtualBox](../evidencias/Sesion04_05/capturas-o-salidas/04img1.png)
- [Sistema operativo](../evidencias/Sesion04_05/capturas-o-salidas/04img2.png)
- [Procesadores](../evidencias/Sesion04_05/capturas-o-salidas/04img3.png)
- [RAM](../evidencias/Sesion04_05/capturas-o-salidas/04img4.png)
- [Espacio Disco duro](../evidencias/Sesion04_05/capturas-o-salidas/04img5.png)
- [Adaptador red host](../evidencias/Sesion04_05/capturas-o-salidas/04img6host.png)
- [Adaptador red nat](../evidencias/Sesion04_05/capturas-o-salidas/04img6nat.png)
- [Virtualización anidada](../evidencias/Sesion04_05/capturas-o-salidas/04img7.png)
- [ISO](../evidencias/Sesion04_05/capturas-o-salidas/04img8.png)
- [Proxmox interfaz de comandos](../evidencias/Sesion04_05/capturas-o-salidas/04img9.png)
- [Configuración IP](../evidencias/Sesion04_05/capturas-o-salidas/04img10.png)
- [Configuración DNS](../evidencias/Sesion04_05/capturas-o-salidas/04img11.png)
- [Panel Red](../evidencias/Sesion04_05/capturas-o-salidas/04img13.jpeg)
- [Panel almacenamiento](../evidencias/Sesion04_05/capturas-o-salidas/04img14.jpeg)
- [Mejora1](../evidencias/Sesion04_05/capturas-o-salidas/05img1.png)
- [Mejora2](../evidencias/Sesion04_05/capturas-o-salidas/05img2.png)
- [/datacenter/storage](../evidencias/Sesion04_05/capturas-o-salidas/05img3.png)
- [network](../evidencias/Sesion04_05/capturas-o-salidas/05img4.png)
- [usuarios](../evidencias/Sesion04_05/capturas-o-salidas/05img5.png)
- [roles](../evidencias/Sesion04_05/capturas-o-salidas/05img6.png)
- [Creacion_usuario](../evidencias/Sesion04_05/capturas-o-salidas/05img7.png)
- [Panel_usuario](../evidencias/Sesion04_05/capturas-o-salidas/05img8.png)
- [Rol_creado](../evidencias/Sesion04_05/capturas-o-salidas/05img9.png)
- [Rol_Asignado](../evidencias/Sesion04_05/capturas-o-salidas/05img10.png)
- [Operación permitida_status](../evidencias/Sesion04_05/capturas-o-salidas/05img11.png)
- [Operación denegada_syslog](../evidencias/Sesion04_05/capturas-o-salidas/05img12.png)
- [Operación denegada_status](../evidencias/Sesion04_05/capturas-o-salidas/05img13.png)

### Sesion 06

- [Discos antes de la ampliación](../evidencias/Sesión06/capturas-o-salidas/06img1.png)
- [Segundo disco VirtualBox](../evidencias/Sesión06/capturas-o-salidas/06img2.png)
- [Discos después de la ampliación](../evidencias/Sesión06/capturas-o-salidas/06img3.png)
- [Discos Proxmox](../evidencias/Sesión06/capturas-o-salidas/06img4.png)
- [Creación del almacenamiento](../evidencias/Sesión06/capturas-o-salidas/06img5.png)
- [Configuración del almacenamiento](../evidencias/Sesión06/capturas-o-salidas/06img6.png)
- [Comprobación después del reinicio](../evidencias/Sesión06/capturas-o-salidas/06img7.png)
- [Reglas firewall](../evidencias/Sesión06/capturas-o-salidas/06img8.png)
- [Firewall Datacenter](../evidencias/Sesión06/capturas-o-salidas/06img9.png)
- [Firewall Nodo](../evidencias/Sesión06/capturas-o-salidas/06img10.png)
- [Acceso web](../evidencias/Sesión06/capturas-o-salidas/06img11.png)
- [Acceso SSH](../evidencias/Sesión06/capturas-o-salidas/06img12.png)

## Incidencias
Como windows dió muchos problemas, al final se tomó la decisión de rehacer la máquina Proxmox en el ordenador con Linux de clase. La fase 4 ya se realizó en el nuevo proxmox y las configuraciones de esta nueva máquina fueron exactamente las mismas que las que se hicieron en Vmware en windows en la Fase 3.

## Conclusion
Se ha creado la máquina virtual en VirtualBox, instalado Proxmox y configurado los adaptadores de red, consiguiendo acceder correctamente al panel desde el equipo anfitrión.

Posteriormente, se ha revisado la configuración del almacenamiento, las interfaces de red y los permisos de los usuarios mediante comandos y desde el panel de Proxmox. Se ha comprobado el funcionamiento de los roles y privilegios mediante la creación de un usuario con acceso limitado, realizando pruebas de operaciones permitidas y denegadas.

También se ha añadido un segundo disco virtual dedicado exclusivamente a las copias de seguridad, separándolas del almacenamiento donde se encuentra instalado Proxmox y donde se alojarán las máquinas virtuales.

En cuanto a la seguridad, se han preparado las reglas del firewall para permitir el acceso al panel web y mediante SSH desde el equipo anfitrión. Además, se ha previsto el acceso de recuperación mediante la consola de VirtualBox en caso de perder la conexión con el panel web.

Por último, se ha ajustado el reparto de recursos teniendo en cuenta el hardware disponible, dejando un margen tanto para el nodo Proxmox como para el equipo anfitrión y evitando saturar los recursos disponibles.

Con todo esto, se deja el entorno preparado para la posterior creación y configuración de las máquinas virtuales del laboratorio, teniendo en cuenta aspectos como la conectividad, la seguridad, el almacenamiento, las copias de seguridad y el aprovechamiento de los recursos.

----------------------------------------------------

[Volver al indice](../README.md)