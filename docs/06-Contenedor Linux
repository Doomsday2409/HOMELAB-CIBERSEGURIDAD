# LXC Contenedor Linux

LXC o Linux Conteiners es una tecnología de virtualización a nivel de sistema operativo que permite ejecutar varios entornos Linux aislados sobre un mismo kernel anfitrión
Aprovecha funcionas nativas consumiendo menor memoria.

Crearemos este contenedor Debian con el fin de manejar el servicio Apache2 para en conjunto con el anterior ubuntu server gestionar peticiones web.

## Objetivos
- Crear contenedor LXC
- Probar conexion

## Paso 1: Creacion LXC
Lo primero que necesitamos para crear el contenedor, es una plantilla.
Dentro de nuestro proxmox seleccionamos el nodo y nuestro almacenamiento Local.
Ahi seleccionamos CT Templates y nos aparece un menu con una barra de busqueda

Buscamos el contenedor segun la distro que necesitamos, hay muchas oipciones como fedora, rockylinux, centOS etc, nosotros escogemos DEBIAN

![UBUNTU ](img/PLANTILLA.png)

Pasamos al boton de "CREATE CT" 
![UBUNTU ](img/BOTON.png)

Desplegara una ventana con diferentes apartados

*-GENERAL* En este apartado podemos elegir algunas cosas como el nodo al que pertenece,  nombre contraseña, y dos puntos importantes, nestening y unprivileged container
Contenedor sin privilegios hace referencia a que el root del contenedor no es el root real, puede actualizar, instalar y mas detalles, pero dentro del contenedor si un atacante comprometiera nuestro Apache y escapa.
Terminaria siendo igual a un usuario comun.

Nestening o anindado hace referencia a que proxmox le da permisio al contenedor de crear espacios aislados en si mismo, permitiendo por ejemplo correr docker dentro del LXC.
Asi quedaria
![UBUNTU ](img/CREAR_CONTENEDOR.png)

*-PLANTILLA* Muy sencillo, elegir en cual almacenamiento se encuentra la plantilla a usar y la plantilla en si

![UBUNTU ](img/CONTENEDOR_PLANTILLA.png)

*-DISCO* Asignarle una cantidad de almacenamiento 

![UBUNTU ](img/CONTENEDOR_ALMACENAMIENTO.png)

*-CPU* Para asignarles Cores

![UBUNTU ](img/CONTENEDOR_CORE.png)

*-MEMORIA* Asignar cantidad de memoria RAM y SWAP

![UBUNTU ](img/CONTENEDO_RAM.png)

*-RED* Configuramos interfaz de red, tipo de ip, gateway, la etiqueda de VLAN a usar 

![UBUNTU ](img/CONTENEDOR_RED.png)

Al final quedaria asi:

![UBUNTU ](img/CONTENEDOR_FINAL.png)

## Paso 2: VALIDACIONES

Como lo hemos estado llevando acabo con la mv de administracion y nuestro ubuntu server procedemos a confirmar ping a google.com y a nuestro gateway:

![UBUNTU ](img/CONTENEDOR_VALIDACIONES.png)
