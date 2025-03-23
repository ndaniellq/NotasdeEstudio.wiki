# DESCUBRIMIENTO DE HOSTS


> Para hacer descubrimiento de hosts usualmente utilizamos comandos como nmap, arp-scan o netdiscovery, la manera como se utilizan son las siguientes:



## NMAP
  
**-PR**  --> ARP Host Discovery

**-sn**  --> Sin escaneo de puertos

**-n**   --> Sin resolucion de nombres

**-PE**  --> Escaneo con ping ECHO

**-PP**  --> Escaneo con ping timestamp

**-PM**  --> Sirve si el ping esta bloqueado aunque hay otras opciones como el -PS

**-sS**  --> Para evadir el firewall no completando el Three Way Handshake, contrario al -ST que el Full Connect 

**-PA <port>**  --> Envia un ACK vacio esperando un RST a nivel de TCP

**-PU <port>**  --> 

**-PS <port>**  --> Envia SYNC vacios esperando un ACK haciendo un sondeo TCP por defecto por el puerto 80 pero uno mismo puede indicar los puertos, se recomienda poner los puerto mas comunes.

**-sF**  --> TCP FIN

**-sX**  --> TCP Xmas

**-sN**  --> TCP NULL

**-sA**  --> TCP ACK


> El comando de NMAP que usualmente utizo para descubrimiento de host es el siguiente:

``nmap -sn -sS --min-rate 5000 -T3 <IP_HOST> -oX <archivo_de_salida.txt>``


> En caso de que el ping este bloqueado uso el comando PS para que le haga una consulta directa al puerto:

``nmap -sn -sS -PS80,443,22,3389,139,445,53,389,21,23 --min-rate 5000 -T3 <IP_HOST> -oX <archivo_de_salida.txt>``



## ARP-SCAN

> El nombre lo indica


``arp-scan -I <interfaz> <IP_NET/MASK> --ignoredups``