# Infraestructura de servidores Calistenia Bolivia

En esta sección explicaremos detalladamente como funciona la arquitectura de servidores de calistenia, si lee detalladamente entendera el funcionamiento a detalle de cada punto de sistema que hace que todo fluya de manera adecuada.

Una vez finiliazado este proyecto, se espera tener este documento con todas las instrucciones y comandos para replicarlo.


![servers_tpUYrxn](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/792d90b4-ed52-4d45-bb1b-bb141b729af0)


## Conexion a internet

Antes que nada es necesario que las paginas web de las computadoras y aplicaciones de los diferentes dispositivos lleguen a ver el sitio de calistenia y para esto es necesario que el Data Center de la empresa tenga una buena conexion a internet de Subida y Bajada.

Se recomienda colocar dos Proveedores de intenernet (Que no compartan banda) por si una falla el otro continua, para garantizar la alta disponibilidad de nuestro datacenter.

![imagen-52](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/9ec011f9-7db6-44eb-9502-b94ef0a3e2e4)


Es por esto que podriamos optar por minimo 2 de:

- Tigo
- Entel
- Cotas
- Axes

## Firewall

 Un firewall es un sistema de seguridad que monitorea y controla el tráfico de red entrante y saliente en función de políticas y reglas de seguridad determinadas. Puede ser hardware o software. Su función principal es establecer una barrera entre una red interna de confianza y redes externas no confiables, como Internet.

En este firewall se conectan de entrada los diferentes proveedores de internet para luego ditribuirlos por la red.

![how-vpn-works-blog](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/4617111b-bc46-405d-ab38-2ef10a20936e)

En nuestro caso el firewall es necesario para la conexion de (VPN IPSEC IKEV2) con el banco ganadero.

## Server Nginx

Este es un servidor independiente, que es donde redireccionamos todo el trafico  que llega a nuestro firewall a ños puertos asignados.

![images](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/a6bc4e8c-d578-46cd-aceb-7b7a2bd2d565)

El nginx funciona como proxi inverso para redireccionar nuestras peticiones http a los diferentes servidores de la red.

Este server necesita minimamente:
- Procesador Xeon.
- 16 Gb de ram
- Disco Duro SSD 100+Gb


## Server Backend

Este server procesa los diferentes microservicios y base de datos que utilizan los sistemas.

![server](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/085e2a1a-9e8b-4669-941a-7d8e57d755f0)

Este server necesita minimamente:
- Procesador Xeon.
- 64 Gb de ram
- Disco Duro HDD 2Tb

## Server banco ganadero

Este server procesa el microservicio y la base de datos que utilizan la integracion con el banco ganadero.

![images](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/43203b9c-0f97-4372-9041-a6b4234781ac)


Este server necesita minimamente:
- Procesador Xeon.
- 32 Gb de ram
- Disco Duro SSD 200Gb+

## Servidor NAS

Un NAS, que significa "Network Attached Storage" (Almacenamiento Conectado a la Red, en español), es un dispositivo diseñado principalmente para almacenar datos y permitir que los usuarios accedan a esos datos a través de una red. Un NAS es esencialmente una combinación de hardware y software que proporciona almacenamiento y servicios de administración de archivos en una red local (LAN).

![Dura-OmniStreamsTrayless](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/c084758a-926b-4d34-abbc-7dd18774aea3)

Este server almacenara los videos de los usuarios.


