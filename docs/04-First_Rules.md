# Primeras reglas de firewall

Las reglas dentro de un firewall son instrucciones configuradas para bloquear o permitir trafico.


## Objetivos
- Crear alias para manejar las VLANS
- Establecer reglas de comunicacion

## PASO 1: ALIAS
Dentro de nuestra MV administrativa vamos al apartado Firewall, Alias, IP, dentro de este nos aparecera un apartado para crear un alias con el cual podemos agrupar diferentes rangos de redes, host e incluso URL para manejar las reglas.

![Confirmacion ](img/1-ALIAS.png)

## PASO 2: REGLA DNS
Pasando a la razon de esta pagina de la documentacion, las reglas.
Dentro de Pfsense las reglas se leen de Arriba hacia abajo, por ende debemos tener primero las mas especificas e ir descendiendo a las mas generales, adicional Pfsense es firewall stateful o cortafuegos con estado, esto quiere decir que crea un registro en su tabla de estados, rastreando el estado y contexto de las conexiones no de forma individual cada paquete evitandonos la necesidad de crear reglas espejo.

Al entrar al apartado Firewall elegimos Rules y nos mostrara todas las interfaces WAN, LAN y nuestras VLANS, elegimos OPT1 para darle una regla a la primer VLAN.

La regla nos permitira hacer uso de DNS, como proximamente estaremos configurando nuestro DNS con technitium deberemos tener habilitado ese puerto para que al hacer consulas por ejemplo a google, pueda hablar al puerto 53.

Colocamos primero esta regla porque como mencione antes se leen de arriba hacia abajo y en proximas reglas bloqueare el trafico a las redes privdas(RFC1918).
Una vez seleccionada la VLAN nos mostraran 4 Apartados distintos:

FIREWALLL RULE

Nos permite modificar el comportamiento de la regla, como lidiar con el trafico, a que protocolo etc.
*Action* En esta configuracion tenemos varias opciones, PASS para permitir trafico, BLOCK para bloquear, este suele usarse para cuando hay escaneos externos y bloquearlo de forma silenciosa, y por ultimo reject usado para rechazar inmediatamente.
Por fines de esta regla asignaremos PASS.

*Disabled* casilla marcable, siendo basicamente el boton de apagado.

*Interface* es la interfaz a la cual le asignaremos esta regla, teniendo de opciones WAN, LAN y nuestras VLAN.

*Address family* Separar segun lo que usemos, sea Ipv4, Ipv6 o ambas, como usamos IPv4 sera la elegida

*Protocol* Lo importante, que sera lo que bloqueemos, existe toda una familia TCP, UDP, TCP/UDP,ICMP entre otros o directamente Any para permitir lo que sea.
Elegimos TCP/UDP

SOURCE

La fuente, desde donde saldria el trafico, podemos espeficar desde un host a una red.
Tomaremos la opcion OPT1 subnet, esta abarcara todo el rango que anteriormente configuramos de la VLAN, 10.10.0.0/24 para definer que desde cualquier maquina dentro de nuestra VLAN permita, bloquee o rechace

DESTINATION

Como el caso anterior contamos con varias opciones, en este caso se tomaria OPT1 address, siendo que toda opcion "NOMBRE VLAN address" hace referencia a su respectivo gateway
Al seleccionar opciones avanzadas nos permitira asignar un puerto, teniendo de opcion el 53(DNS) o de ser necesario uno personalizado

EXTRA OPTIONS

Esta opcion permite habilitar la creacion de LOGS

![Confirmacion ](img/2-REGLA_DNS.png)

(*NOTA:* en opciones extra tenemos la casilla para que los paquetes muestren LOGS, en la imagen se muestra marcada, por fines de no consumir memoria, se debe estar desmarcada)

## PASO 3: REGLA PING
Esta regla nos permitira hacer troubleshoot. 
Permite que desde cualquier ip dentro de VLAN1 se envie un ping a su gateway 10.10.0.1/24
FIREWALLL RULE

*Action* Al permitir que se de ping a nuestro gateway debemos tener seleccionado PASS

No es necesario marcar Disable

*Interface* Dentro de nuestro ejemplo se marcara en todas OPT1 a futuro cuando se necesite una en particular se especificara

*Address family* Usaremos IPv4, no se maneja IPv6

*Protocol* El protocolo sera ICMP, esto con el fin de permitir que se haga el pinga  gateway, nos mostrara varias opciones
Especificamos *echo request* para permitir el ping

SOURCE

Tomaremos la opcion OPT1 subnet para abarcar la VLAN

DESTINATION

En destination marcaremos igual que en la anterior regla *OPT1 address* para permitir darle ping a nuestro gateway

EXTRA OPTIONS

En este caso no es vital tener activado el log, podemos usarlo en un inicio para confirmar que funciona el icmp

![Confirmacion ](img/3-REGLA_PING.png)

## PASO 4: REGLA AISLAMIENTO 
Esta regla va a dejar 100 hecho el aislamiento por el que creamos las VLAN en primer lugar
Negara el trafico entre VLANS
FIREWALLL RULE

*Action* Estamos negando trafico, contamos con dos opciones Reject para rechazar de forma directa y Block bloquear silenciosamente, por buenas practicas en redes internas se usa Reject

No es necesario marcar Disable

*Interface* OPT1

*Address family* Usaremos IPv4

*Protocol* El protocolo sera any, directamente no permitiremos nada

SOURCE

Tomaremos la opcion OPT1 subnet para abarcar la VLAN

DESTINATION

En destination elegimos la opcion *address or alias* para seleccionar el alias que anteriormente creamos "Redes_internas"

EXTRA OPTIONS

Aqui es de gran interes para nostros los LOG, asi sabremos que ip desde que vlan intento saltar a cual otra.

![Confirmacion ](img/4-REGLA_AISLAMIENTO.png)

## PASO 5: REGLA INTERNET 
Esta regla va a permitirnos salida a internet

FIREWALLL RULE

*Action* Estamos permitiendo el trafico hacia internet, seleccionamos PASS

No es necesario marcar Disable

*Interface* OPT1

*Address family* Usaremos IPv4

*Protocol* El protocolo sera any, directamente permitiremos todo

SOURCE

Tomaremos la opcion OPT1 subnet para abarcar la VLAN

DESTINATION

En destination elegimos la opcion any para permitir busqueda de cualquier cosa

EXTRA OPTIONS

Aqui no es necesario marcar log

![Confirmacion ](img/5-REGLA_INTERNET.png)

## PASO 6: CONFIRMACION
Por ultimo dentro de un ubuntu server, el cual en la posterior pagina explicare su configuracion, hacemos ping a google, 8.8.8.8 y a nuestro gateway confirmando respuesta

![Confirmacion ](img/CONFIRMACION.png)
