![image](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/42baee84-1a99-4138-bd00-5c2e1f166b51)

# Cotizacion QR Hibrid

## Introducción
El sistema de `Calistenia Bolivia` necesita implementar una cuenta diferente cobro QR para las diferentes sucursales. Este documento detalla los antecedentes, objetivos y pasos necesarios para llevar a cabo este desarrollo, así como el tiempo y costo estimados.

## Antecedentes
`Calistenia Bolivia` actualmente cuenta con una integración QR con el `Banco Ganadero`, la cual se utiliza para realizar cobros mediante la aplicación móvil de la empresa. Con el fin de tener más organizado el dinero, se requiere poder configurar diferentes cuentas bancarias y asignarlas a las direfentes sucursales.

## Objetivo General
El objetivo principal de este proyecto es utilizar la integración QR con el `Banco Ganadero` para desarrollar un módulo de gestión de cobros. Que permits solicitar y distribuir los cobros de las diferents sucursales en las distintas cuentas del `Banco Ganadero`. 

## Objetivos Específicos

### 👤 Registro de cobrador en Gananet.

- ✅ El primer paso para la integración es tener configurado el Cobrador Qr en la plataforma [Gananet](https://www.bg.com.bo/canales-digitales/gananet/)
- ✅ Esta configuración puede hacerla `Calistenia Bolivia` ya que hace poco tiempo ocurrió un prblema en la configuración de la cuenta y se solicitó a `Calistenia Bolivia` documentar la creación en el siguiente enlace [Link](https://github.com/CalisteniaBolivia-SRL/.github/wiki/Cambio-de-credenciales-API-gananet) (Documentación que quedó a medias).
- ⚠️ En caso de no lograr la intecración `Servisofts` acompañará en la configuración por un costo.
- ⏳ El tiempo será de un dia habil.

### ⚙️ Creación del módulo de `perfil Gananet`.

- ✅ Para que en un futuro cuando `Calistenia Bolivia` requiere agregar otra cuenta, no sea necesario un cobro por parte de la empresa `Servisofts` se debe crear un módulo de registro de `perfil Gananet`, de esta manera un ejecutivo de `Calistenia Bolivia` podrá registrar cobradores en Gananet y crear un perfil asignado a este en el panel administrativo de [calisteniabolivia.com](https://www.calisteniabolivia.com/).

### ⚙️🏦Asignación de `perfil Gananet` a la sucursal.

- ✅ Una vez finalizado el módulo de de `perfil Gananet`, ninguna secursal tendrá un `perfil Gananet` asignado, por lo cual es necesario agregar a el panel administrativo un lugar donde se seleccione el `perfil Gananet` que utilizará cada sucursal.
- ✅ Este desarrollo puede hacerlo `Calistenia Bolivia` ya que hace su equipo de sistema posee la capacidad de realizar este desarrollo.
- ⚠️ En caso de no lograr el desarrollo `Servisofts` acompañará en la configuración por un costo.



## Tiempo de desarrollo
Se estima que el desarrollo completo del proyecto tomará aproximadamente `4 semanas`. Este tiempo incluye el desarrollo, las pruebas y el lanzamiento en producción.

### Desglose del Tiempo de Desarrollo:

#### Semana 1:
- Desarrollo de la Interfaz Gráfica de Usuario (GUI).
- Integración inicial con la API del Banco Ganadero.
- Pruebas preliminares para asegurar la funcionalidad básica.

#### Semana 2:
- Ajustes y refinamientos basados en los resultados de las pruebas preliminares.
- Preparación del sistema para el lanzamiento Beta.
- Implementación de ABM (Altas, Bajas y Modificaciones) en la base de datos.

### Desglose del Tiempo de Desarrollo:

#### Semana 3:
- Realización de pruebas internas detalladas con el equipo de Servisofts.
- Identificación y resolución de cualquier problema o bug.
- Verificación de la integridad de los datos y la seguridad del sistema.

#### Semana 4:
- Pruebas internas con el equipo de Calistenia Bolivia.
- Ajustes finales basados en la retroalimentación recibida.
- Preparación para el lanzamiento en producción y monitoreo post-lanzamiento.


Este cronograma permite un desarrollo ágil y enfocado en la calidad, asegurando que el sistema esté listo para ser utilizado de manera eficiente y segura en el entorno de producción.


## Costo de desarrollo
|Descripción|Monto|Estado|Fecha Pago|
|-|-|-|-|
|Inicio de proyecto|$450|⚠️ Pendiente||
|Fin de proyecto|$400|⚠️ Pendiente||
|**COSTO TOTAL**|**$850**|||


## Recomendarciones 
Se recomienda que durante las dos semanas de pruebas se asigne la mayor cantidad de personal posible para asegurar la identificación y resolución de cualquier posible bug futuro. 
Esta asignación de recursos permitirá realizar pruebas exhaustivas y garantizar la estabilidad y fiabilidad del sistema antes de su lanzamiento en producción.

