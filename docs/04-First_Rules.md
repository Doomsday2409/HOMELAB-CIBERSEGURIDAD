# Primeras reglas de firewall

Las reglas dentro de un firewall son instrucciones configuradas para bloquear o permitir trafico.


## Objetivos
- Crear alias para manejar las VLANS
- Establecer reglas de comunicacion

## PASO 1: ALIAS
Dentro de nuestra MV administrativa vamos al apartado Firewall, Alias, IP, dentro de este nos aparecera un apartado para crear un alias con el cual podemos agrupar diferentes rangos de redes, host e incluso URL para manejar las reglas.

![Confirmacion ](img/1-ALIAS.png)

## PASO 2: PRIMER REGLA

## PASO 3: SEGUNDA REGLA
Esta regla nos permitira hacre troubleshoot. 
Permite que desde cualquier ip dentro de VLAN1 se envie un ping a su gateway 10.10.0.1/24
Al mirar la interfaz vemos que el protocolo permitido es ICMP, al seleccionarlo nos aparecen varios tipos, el que nos interesa es echo replay.

En fuente de entre todas las opciones, OPT1 subnet nos permite que de entre toda las IP que abarca la VLAN1 se permitira hacia OPT1 addres que corresponde a nuestro gateway.

Marcamos la casilla Log para poder revisar los logs ante cualquier falla al hacerle ping a nuestro gateway, guardamos y aplicamos cambios.

![Confirmacion ](img/3-REGLA_PING.png)

