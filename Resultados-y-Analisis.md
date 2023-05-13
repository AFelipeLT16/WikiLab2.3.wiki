


#Servicios de red 
## DHCPV6 SLAAC
Como grupo decidimos utilizar SLAAC porque trae consigo algunas ventajas que nos ayudarian a entregar un mejor lab y con menor complejidad como lo es la simplificación de la configuración SLAAC no requiere un servidor DHCPv6, lo que reduce la complejidad de la configuración de red y elimina la necesidad de un servidor centralizado para asignar direcciones IP tambien su Configuración automática de la red y las direcciones IPv6 se pueden asignar automáticamente a través de SLAAC utilizando la información de red disponible en la red local, lo que facilita la configuración de dispositivos de red y de los clientes. Su escalabilidad tambien es muy util debido a que SLAAC permite una asignación de direcciones IP escalable y automática para redes grandes, lo que ahorra tiempo y reduce la probabilidad de errores humanos al configurar cada dispositivo manualmente.
Por estas razones decidimos quedarnos con  SLAAC porque ofrece una forma simplificada y escalable de asignar direcciones IPv6 automáticamente en una red, lo que ahorra tiempo y reduce la complejidad de la configuración.

porque no utilizamos otro metodo debido a que la asignación de direcciones IPv6 con estado, a diferencia de SLAAC, utiliza un servidor DHCPv6 para asignar direcciones IPv6 a los clientes de la red. Aunque tiene algunas ventajas, como la posibilidad de asignar información adicional de configuración de red, hay algunas razones por las cuales alguien podría optar por no utilizar la asignación con estado y en su lugar utilizar SLAAC como el aumento de la complejidad de red imponiendo el uso de un servidor ademas aumenta la posibilidad de error humano porque se configuran los dispositivos manualmente

### Configuracion de SLAAC
### EUI-64
`R3(config)#ipv6 unicast-routing 
R3(config)#interface f0/0 
R3(config-if)# ipv6 address 2001:aaaa:aaaa:aaaa::/64 eui-64` 
### Server pool
Se utilizo como base ejemplo la siguiente configuracion
![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/b9dccbd1-3346-4f47-86cc-99d84096ef7e) 
tomado de http://giret.ufps.edu.co/cisco/modulos/5.0/m2/course/module10/10.2.2.1/10.2.2.1.html
## ACL 80 443
Crear una ACL para denegar el acceso al puerto 80 y permitir solo al puerto 443 analizamos que seria útil para restringir el acceso a un servidor web. El puerto 80 es utilizado para conexiones HTTP no seguras, mientras que el puerto 443 es utilizado para conexiones HTTPS seguras. Al permitir solo el acceso al puerto 443, se garantiza que las conexiones al servidor web se realicen de forma segura y que los datos transmitidos estén protegidos.

Además, esto puede ser útil en escenarios donde se desea restringir el acceso a ciertas aplicaciones o servicios. Por ejemplo, en una empresa donde se desea restringir el acceso a sitios web no relacionados con el trabajo, se podría configurar una ACL para permitir solo el acceso a sitios web relacionados con el trabajo a través de HTTPS. De esta forma, se puede mejorar la seguridad de la red y evitar distracciones innecesarias por parte de los empleados.

En conclusion, crear una ACL para denegar el acceso al puerto 80 y permitir solo al puerto 443 es útil para restringir el acceso a un servidor web y garantizar que las conexiones se realicen de forma segura, así como para restringir el acceso a ciertas aplicaciones o servicios en la red.

Como configurarlo ejemplo de la topologia del lab
`ipv6 access-list lim_c //aqui pones el nombre del access list que desees
 deny tcp any 2001:1200:C5:1::/64 eq www 
 permit ipv6 any any`
## ACL 161
Encontramos útilidad al crear una ACL para denegar y permitir el acceso al puerto 161 para VLANs específicas si se desea limitar el acceso al protocolo SNMP (Simple Network Management Protocol) a ciertos dispositivos o redes dentro de la red. SNMP se utiliza para monitorear y administrar dispositivos en una red, pero si se deja abierto para todo el tráfico, podría permitir a un atacante obtener información confidencial o tomar el control de los dispositivos.

La ACL permitiría controlar el acceso al puerto 161 y permitir solo a dispositivos específicos o redes que necesitan acceder a él, y denegar el acceso al resto. Esto ayudaría a mantener la seguridad de la red y a prevenir posibles ataques.
### configuracion ACL 161
`ipv6 access-list 101 permit udp <Direccion ipv6> any eq 161
access-list 101 deny udp <Direccion ipv6> any eq 161
access-list 101 permit ip any any
`
