### Juan Camilo Monterrosa Sanchez
### Andrés Leonardo Leguizamón Gutiérrez

# INTRODUCCION
## ¿Qué es BDS?

(BSD) Berkeley Software Distribution.

Es el nombre dado a las distribuciones de código fuente de las universidades de California, originalmente estas eran extensiones del sistema operativo UNIX (AT&T) Incluyendo paquetes de otros proyectos de código abierto (Como GNU).

**Algunas características:**

* Kernel propio, encargado de la programación de procesos, gestión de memoria etc…
* C como api base del sistema (Basado en Berkeley, no en GNU).
* Utilidades propias para gestión de archivos, compiladores… (Algunas de estas provienen de GNU).
* Entorno grafico x Widow (Que proporciona la base para el manejo de ventanas, pero no se encarga de la interfaz de usuario).
* Varias utilidades adicionales.

## ¿Qué es FreeBDS?

Es un sistema operativo Open Source, “Unix-Like” para sistemas x86, ARM entre otros. Con funcionalidades de multitasking, protección de memoria, memoria virtual, facilidades multiusuario etc. Con compatibilidad para la ejecución de binarios basados en Linux y entorno grafico con base x Window y funcionalidades básicas de todo SO. Con buenas funcionalidades de RED y protocolos de internet como:

* Web servers
* IPv4 and IPv6 routing
* Firewalls and NAT (“IP masquerading”) gateways
* FTP servers
* Email servers

# HISTORIA

Si bien su origen se basa en sistemas Unix, no implementa código de este. 

Es un derivado de este sistema operativo. En un inicio el Computer Systems Research Group (CSRG) de la universidad de california trabajaba en cooperación con AT&T en su sistema operativo Unix, pero el CSRG decidió (Por un alza de precios muy significativa de 20.000 a 100/200.000 dólares en la licencia comercial) crear una versión independiente, usando las extensiones ya desarrolladas por ellos del sistema operativo, y reemplazando las secciones originarias de AT&T, para crear una distribución independiente. (Lo que derivó en acciones legales por parte de AT&T) La versión 4.4BDS-Lite es la versión licenciada por BSD de código abierto. Así también, con ayuda de net/2 William F. Jolitz crea 386BSD y de manera simultánea un grupo de estudiantes (Que fundaron BSD Inc) crean lo que después se llamaría BSD/OS.

De 386BDS (Que no fue del todo estable) nace FreeBDS buscando mejoras a dicha falta de estabilidad, basado en 4.4BDS-Lite como fuente.

# INSTALACIÓN

Hay diferentes recursos de instalación, desde imágenes para máquinas virtuales, SD imágenes para proyectos de máquinas tipo Raspberry Pi o las comunes imágenes de instalación para discos duros de computadoras usuales o servidores.

La instalación requiere un disco duro exclusivo (Sin otro sistema operativo instalado en este, puede instalarse en un disco particionado bajo algunos requerimientos especiales) la arquitectura amd64 es soportada en la gran mayoría de casos.

Configuración de internet, según sea necesario este paso es requerido para descargar los archivos de instalación.

**FreeBDS Errata:** El sistema operativo es estable, pero es posible que se generen bugs durante la instalación del sistema, este documento contiene información relevante para asegurar que esto no suceda.

El recurso de instalación puede ser un USB o un USB con imágenes ISO, éstas pueden ser descargadas desde el repositorio oficial acorde la configuración necesaria.

**En amd64 e i386:** Al contar con un selector de arranque desde la BIOS el dispositivo de arranque puede ser seleccionado.

Una vez hecho esto aparece un menú como el siguiente: Donde un contador de 10 segundos definirá la espera por la respuesta del usuario, una vez transcurrido este tiempo iniciará con la ejecución regular de la instalación. (La cuenta regresiva puede ser detenida presionando SPACE en el teclado).

Se puede seleccionar entre las opciones presionando en el teclado el número resaltado en cada opción o la letra asociada.

* Boot multi user:     FreeBSD boot process, (1, b, B, ENTER)
* Boot Single User:    Repara una instalación existente de FreeBSD (2, s, S);
* Escape to loader prompt: Entra a una “reparación rápida” con comandos limitados de bajo nivel (3, ESC)
* Reboot:        Reinicia el sistema. (4)
* Configure Boot Options:Abre una nueva interface donde se modifican opciones de boot (5,o,O)

## Opciones de Booteo:

* ACPI Support: If the system hangs during boot, try toggling this option to Off.
* Safe Mode: If the system still hangs during boot even with ACPI Support set to Off, try setting this option to On.
* Single User: Toggle this option to On to fix an existing FreeBSD installation as described in Section 12.2.4.1, * * * “Single-User Mode”. Once the problem is fixed, set it back to Off.
* Verbose: Toggle this option to On to see more detailed messages during the boot process. This can be useful when troubleshooting a piece of hardware.

Una vez iniciado el proceso una nueva ventana aparece, permitiendo seleccionar entre la instalación y el LiveCD.

Después de la selección de “Install” seguirá una serie de ventanas donde se seleccionará la distribución de teclado, config hostname, componentes opcionales a instalar, configuración de red (En caso de no tener los archivos de instalación), la creación y configuración correspondiente de las particiones de disco o la opción automática de esta.

Toda esta configuración aún no ha sido aplicada al disco, solo será ejecutada después de esta ventana de aviso, donde menciona que toda la información escrita se perderá en el formateo y pide confirmación para realizar este proceso.

Seguido de esto solo quedan configuraciones como el root y la configuración de interfaz de red (Muy amplia configuración), zona horaria, habilitar servicios y creación de usuarios, etc… Este OS no instala un entorno gráfico por default, así que de ser requerido la instalación será manual.

# ESTRUCTURA DE DIRECTORIOS

El directorio raíz, «/» es el primero en ser montado en el arranque. Prepara el sistema operativo para su funcionamiento en modo multiusuario.

El directorio raíz también contiene puntos de montaje para cualquier otro sistema de ficheros que se pretenda montar.

Un punto de montaje es un directorio del que se pueden colgar sistemas de ficheros adicionales en un sistema padre.

Los puntos de montaje estándar son, por ejemplo, /usr, /var, /tmp, /mnt y /cdrom. 

# ORGANIZACIÓN DE DISCO

En FreeBSD, un sistema de ficheros recibe el nombre de sistema de ficheros raíz. El directorio raíz del sistema de ficheros raíz se representa como /. Cualquier otro sistema de ficheros, por tanto, se monta bajo el sistema de ficheros raíz. No importa cuántos discos tenga en su sistema FreeBSD, cada directorio parecerá ser parte del mismo disco.

Un ejemplo:

* ad0s1a     La primera partición (a) en la primera slice (s1) en el primer disco IDE (ad0).
* da1s2e  La quinta partición (e) en la segunda slice (s2) en el segundo disco SCSI (da1).

# SISTEMA DE PAQUETES

Un gestor de paquetes mantiene un registro del software que está instalado en su ordenador, y le permite instalar software nuevo, actualizarlo a versiones más recientes, o eliminar software de una manera sencilla. Como su propio nombre sugiere, los gestores de paquetes gestionan paquetes: conjuntos de ficheros que se agrupan y que puede instalar y eliminar como conjunto.

FreeBSD cuenta con dos tecnologías complementarias para la instalación de software de terceros, el “Free BSD Ports Collection” para instalar desde la fuente, y los “paquetes” para instalar binarios preensamblados.

Básicamente: Un port es el código fuente de algún programa, permitiendo al usuario crear cambios específicos para el sistema, aplicar parches, verificar seguridad etc…

Por otro lado, un paquete ya esta compilado, es más pequeño y relativamente de fácil instalación.

FreeBSD cuenta con una lista de aplicaciones disponibles [en este link]( www.freebsd.org/ports/index.html).

Comandos propios del sistema también permiten buscar las aplicaciones dentro del SO, como #whereis (____) o #makesearch (____) 

**# pkg_add -r lsof**

Esto permitirá la instalación del paquete deseado desde el repositorio por default de FreeBSD, si se desea instalar de otro sitio en necesario contar con el paquete o configurar la variable de entorno PACKAGESITE y modificar el sitio a descargar. (Solo en versiones CURRENT o STABLE).

Si se desea manejar desde otro repositorio, puede que sea necesario configurar una nueva herramienta de administración de ports.

La configuración default ofrece instalación y eliminado, obtener información de aplicaciones instaladas, restaurar el package Database, eliminar paquetes anteriores, y modificar el metadata de cada app.

Los ports pueden ser manejados de manera similar, aunque con limitaciones de seguridad en algunos casos y limitaciones en actualización.

“Los paquetes se distribuyen en formatos .tgz y. tbz. Puede encontrarlos en el servidor FTP propio del sistema o en la distribución de FreeBSD en CD-ROM. Todos los CDs en el set de 4 CDs de FreeBSD (y en el PowerPak, etc.) contienen packages en el directorio /packages. La estructura de los packages es similar a la del árbol de /usr/ports. Cada categoría tiene su propio directorio, y todos los paquetes se pueden encontrar dentro del directorio All.”

# PROS Y CONTRAS

## Ventajas:

* Es un sistema basado (Casi clon) de UNIX en su kernel
* Es más veloz (En la gran mayoria de escenarios) que cualquier distro de Linux*
* Estabilidad, especialmente comparado con Windows OS
* Seguridad, especialmente comparado con Windows OS nuevamente pues no hay tantas violaciones de seguridad como gusanos y virus
* FREE
* Gran capacidad de manejo y configuración de redes, siendo esta su más importante y principal característica. Siendo por esto un sistema ampliamente usado en servidores y host.
* Cuenta con compatibilidad con binarios de Linux, sin tener una diferencia apreciable de rendimiento o uso de recursos
* ZFS (Sistema de archivos y administrador de volúmenes) Ya está integrado en el kernel a diferencia de Linux, lo cual crea una mejora de rendimiento notable.
* Licencia, básicamente es “has lo que quieras”

## Desventajas: 

* Drivers, son genéricos (No por esto malos...) y dejan de lado una importante cantidad de hardware que simplemente no podrá ser empleado por FreeBSD
* Sin entorno gráfico, lo cual es indispensable para un usuario final. En necesario configurarlo e instalarlo, lo cual puede ser complicado si no se maneja bien el sistema.
* Variedad de aplicaciones, casi como cualquier sistema diferente de Windows, es complicado encontrar aplicaciones específicas, pese a contar con un buen repositorio.
* Popularidad, fue marcado por los problemas legales con AT&T

# BIBLIOGRAFÍA:

* https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/index.html
* https://www.freebsd.org/doc/es/articles/explaining-bsd/article.html
* https://www.debian.org/doc/manuals/aptitude/pr01s02.es.html
* https://www.ocf.berkeley.edu/~reinholz/freebsd/3reasons.html

* https://www.ecured.cu/Archivo_binario
* http://www.control-escape.com/linux/lx-x.html 
* https://en.wikipedia.org/wiki/Computer_Systems_Research_Group
* https://itsfoss.com/why-use-bsd/
 
* https://www.freebsd.org/doc/es/books/handbook/dirstructure.html
* https://maslinux.es/freebsd-vs-gnu-linux-20-cosas-que-debes-saber-sobre-ambos-sistemas/
* https://www.freebsd.org/doc/es/books/handbook/disk-organization.html
* https://www.freebsd.org/cgi/man.cgi?query=hier&sektion=7

