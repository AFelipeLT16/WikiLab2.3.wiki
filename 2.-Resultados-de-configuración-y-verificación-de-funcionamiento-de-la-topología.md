# *Funcionamiento del SLAAC-DHCPV6*
A continuacion se demostrara porque el DHCPV6 configurado con autoconfiguracion sin estado esta funcionando

Podemos comprobar que el Eui-64 esta funcionando porque debería poder verse una sección de la dirección IPv6 que comienza con "ff:fe", seguida de los últimos 24 bits de la dirección MAC de la interfaz. Por ejemplo, si la dirección MAC de la interfaz es 00:11:22:33:44:55, la sección de EUI-64 de la dirección IPv6 debería ser 02:11:22:ff:fe:33:44:55. eso lo podemos comprobar primero por observacion de la ip configurada

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/61c20f07-7dda-41ed-ac30-01e91d83171e)

podemos comprobar esto tambien sabiendo que la ip se esta configurando de manera autoamtica y no estatica

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/db566e41-d4a4-44f9-9da4-b7da39395dfd)

y por ultimo utilizando el comando `show ipv6 interface` en el router 

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/d96d40c1-8cd6-41f2-a629-2d4fd699e3fb)

En este ejemplo, la dirección IPv6 global configurada en la interfaz sigue el formato EUI-64, como se indica por el [EUI] al final de la línea.
# Creacion de Vlan
A continuacion podemos comprobar que hubo una correcta creacion y asignacion de vlan lo que hara que nuestra red tenga mejor seguridad, menor congestion y un mas facil manejo 

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/6403dbda-702c-4c30-8c4c-b7764b646252)

Puedes ver la imagen anterior con el comando `show vlan brief`

# Encapsulamiento do1tq
Podemos comprobar la correcta creacion de las subinterfaces con dos sencillos pasos primero con el comando `show ipv6 interface brief`

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/40c9fd1f-b94d-4f50-95ec-af334454c022)

y segundo verificando que dos pc de vlan distintas tengan asignacion diferente y respectiva a su vlan

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/bff24be7-6d27-4ec9-ae87-82adc9432759)

# DNS y HTTPS

Primero podemos revisar que los computadores tengan asignados la direccion del servidor dns funcionando

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/6ff55374-bccf-43c1-ac72-3cf33ec31f3b)

Luego debemos verificar que el servidor DNS  Y EL WEB_SERVER estén correctamente configurado en la red. Para ello, revisamos la configuración de las interfaces de los servidores y nos asegúramos de que tenga una dirección IP válida y que esté configurada correctamente en la sección de Servicios en la pestaña Configuración de Dispositivos.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/76a127df-8eab-4b39-8eda-8f6ffb5a3811)
![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/198fd4c7-c092-486f-b122-e3ec234f4f2e)
![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/03975811-248d-4af6-90ed-7b24e131583f)
![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/e3c96951-57ca-406b-a359-e5fbb6fc2987)

Verificamos que los pcs  tengan conectividad con el servidor DNS. Puedes realizar un ping desde el cliente al servidor DNS para comprobar la conectividad.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/4aab8c3d-6410-40ef-95da-1dd9fab39750)


por ultimo Podemos  probar realizar una resolución de nombres desde el PC utilizando el servidor DNS. Para ello, abre la consola del cliente y utiliza el comando `nslookup` seguido del nombre de dominio que deseas resolver. Si el servidor DNS está funcionando correctamente, deberías recibir una respuesta con la dirección IP correspondiente al nombre de dominio.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/325ea5dd-5cbe-420e-9754-45237cc92b0d)


Pero igualmente para demostrar que la pagina esta funcionando la ejecutaremos

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/979b1a6c-8a04-4ab9-a2a7-60ee58b065ff)

# ACL 80 443
Para ver los resultados y verificacion de la configuracion del ACL primero que todo debemos asegurarnod de que el ACL está aplicado correctamente al puerto o interfaz correspondiente en el router o switch de la red. Para ello, utilizamos el comando `show running-config` para verificar la configuración del dispositivo y comprobar que el ACL está correctamente configurado y aplicado al puerto correspondiente.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/41c4ded6-a296-4f5b-b914-636f33bdcd14)

Una vez que hayas verificado que el ACL está aplicado correctamente, intenta acceder a un sitio web que utilice el puerto 80 o 443 (por ejemplo, http://afb_alt_mav.net) o https://afb_alt_mav.net). Si el ACL está configurado para bloquear el tráfico en estos puertos, el acceso al sitio web debería ser denegado.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/90e7d896-06fc-4405-afc6-202ca4f9d0d8)

en la imagen anterior podemos notar como la pagina carga cuando se accede con el puerto 443 y no por el puerto 80

Si deseas verificar más detalles sobre el funcionamiento del ACL, puedes revisar los registros del ACL utilizando el comando `show access-lists` en el router o switch. Esto te permitirá ver si se ha denegado o permitido algún tráfico en los puertos 80 y 443.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/fa2becaf-9f63-4ce6-a0f6-c4ab72d8c37e)

Verifica las estadísticas de los ACL: Puedes utilizar el comando `show access-lists <Nombre del ACL>` para ver las estadísticas del ACL y comprobar si se ha permitido o denegado tráfico en los puertos 80 y 443.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/d35d0835-a5fa-4c41-a7a6-c6ed9d928b41)

# ACL 161

Una vez que hayas verificado que el ACL está aplicado correctamente, intenta realizar una consulta SNMP utilizando alguna herramienta de gestión de redes, la que nos proporciona cisco es MIB Browser. Si el ACL está configurado para bloquear el tráfico en el puerto 161, la consulta SNMP debería ser denegada.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/a42f6df3-4385-4339-b7cc-2b8b2cbc0f81)

En la imagen anterior podemos ver que para determonadas vlans el SNMP esta perimtido o no y se demuestra por su funcionamiento 

Si deseas verificar más detalles sobre el funcionamiento del ACL, puedes revisar los registros del ACL utilizando el comando `show access-lists` en el router o switch. Esto te permitirá ver si se ha denegado o permitido algún tráfico en el puerto 161.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/59e1bfeb-4491-41be-ac78-067b7712db9b)

Verifica las estadísticas del ACL: Puedes utilizar el comando `show access-lists SNMPACCESS` para ver las estadísticas del ACL y comprobar si se ha permitido o denegado tráfico en el puerto 161.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/6e1ba461-9fef-4686-abe3-8dcebb941f8f)

# Protocolos de enrutamiento
para la verificacion utilizamos los comando `show ip ospf` o `show ip eigrp neighbors` para ver la información sobre los procesos de enrutamiento en el router. Esto te permitirá ver si el router ha establecido vecinos y si está intercambiando información de enrutamiento con otros routers.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/1d5a32ff-eb69-45cc-978e-666f4ed24a3d)
![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/eb88a6dd-2dc7-4880-884e-929bfd31b990)

Utilizamos el comando `show ip route` para ver la tabla de enrutamiento del router. Esto te permitirá ver si el router ha aprendido rutas a través de OSPF o EIGRP, y si está utilizando estas rutas para reenviar el tráfico.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/1d2540e1-54f7-40af-9953-6ab6646efdc4)

Utilizamos el comando `show ip interface brief` para ver el estado de las interfaces del router y verificar si las interfaces de OSPF o EIGRP están activas y funcionando correctamente.

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/961b221a-95be-47e7-ac41-e545343bae79)

Utilizamos el comando `show ip ospf neighbor` o `show ip eigrp neighbors` para ver el estado de los vecinos OSPF o EIGRP del router. Esto te permitirá ver si los vecinos están activos y si el router está intercambiando información de enrutamiento con ellos

![image](https://github.com/AFelipeLT16/WikiLab2.3/assets/105022511/da9d3334-fadf-4ef6-b96b-9b7a868e6353)



