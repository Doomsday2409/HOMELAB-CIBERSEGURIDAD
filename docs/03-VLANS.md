# Creacion de VLANS y configuracion del pfsense

Las reglas dentro de un firewall son instrucciones configuradas para bloquear o permitir trafico.
Las VLANS es una forma de dividir una red fisica en varias redes logicas

## Objetivos
- Crear seis VLAN para segmentar los servicios del laboratorio.
- Establecer el direccionamiento IPv4 de cada segmento.
- Verificar la conectividad entre pfSense y las máquinas virtuales.
## Paso 1: Creacion de VLANS 
Como se menciono anteriormente, la creacion de las VLANS sera desde nuestro GUI web.
En el navegador de la maquina debian que creamos colocamos la IP del LAN.
Dentro de pfsense elegimos el apartado Interfaces, Assigments y VLANS
Ahi nos da la opcion de añadir.
Nos mostrara un apartado como este:


![Confirmacion ](img/CONFIGURACION_VLAN.png)

Como mencionamos antes la interfaz padre debe de ser LAN
El tipo de etiqueta elegimos C-tag al tener que segmentar trafico interno de nuestro servidor
En etiqueta usaremos de 10 en 10 hasta 60.
Todos tendran una prioridad de 0
En descripcion sera el nombre. Las VLANS quedaran asi:

![Confirmacion ](img/VLANS.png)

10 DMZ sera utilizada para nuestro DMZ exponiendo solo los puertos necesarios para nginx

20 BACKENDmanejara nuestra BD en mariadb y Apache al tener un proxy inverso con el nginx antes mencionado

30 SECURITY sera nuestro SOC donde estara wazuh y zeek

40 CLIENTS sera usado para clientes

50 ATTACK para ataque con un kali linux

60 INFRA colocaremos Technitium para manejar el DNS 

## Paso 2: Configuracion VLANS

Una vez creadas las VLAN haremos la configuracion inicial.
Seleccionamos Interfaces y elegimos la vnet correspondiente.
Marcamos la casilla enable para activarla.

![Confirmacion ](img/CONFIGURACION_VLAN2.png)

En descripcion colocamos su nombre.
La IP sera estatica, lo distribuiremos asi:

DMZ        10.10.0.1/24

BACKEND    10.10.1.1/24

SECURITY   10.10.2.1/24

CLIENTS    10.10.3.1/24

ATTACK     10.10.4.1/24

INFRA      10.10.5.1/24
Lo maneje asi para a la hora de aplicar reglas en el firewall hacer uso de sumarizacion para distribuirlo de forma eficiente 

DMZ, BACKEND,SECURITY,CLIENTS---> 10.10.0.0/22

ATTACK,INFRA--->10.10.4.0/23

## Paso 3: DHCP

Algunos de nuestras VLAN las manejaremos por DHCP para facilitar su administracion.
Debemos  seleccionar el apartado Services y despues DHCP server.
Ahi nos mostrara todas las interfaces y VLAN que hemos hecho seleccionamos CLIENTS y ATTACK

En este punto debemos seleccionar enable para activar el DHCP y mas abajo viene el apartado "POOL range" para delimitar el rango de DHCP

Asignaremos de 100 a 200, siendo 10.10.3.100-10.10.3.200 y 10.10.4.100-10.10.4.200 respectivamente quedandonos asi:

![Confirmacion ](img/DHCP.png)

Damos guardar y despues aplicar cambios.
## Paso 4: Conectar VLAN

Ya con las VLANS configuradas debemos conectarlas, dentro de proxmox vamos a nuestra maquina virtual, elegiremos hardware y dispositivo de red.

Le daremos el mismo numero de etiqueta que en Pfsense y asi quedara

![Confirmacion ](img/CONECTAR_VLAN.png)
