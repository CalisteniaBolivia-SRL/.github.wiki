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
- ⏳ El tiempo será de seis días habiles.

### ⚙️🏦Asignación de `perfil Gananet` a la sucursal.

- ✅ Una vez finalizado el módulo de de `perfil Gananet`, ninguna secursal tendrá un `perfil Gananet` asignado, por lo cual es necesario agregar a el panel administrativo un lugar donde se seleccione el `perfil Gananet` que utilizará cada sucursal.
- ✅ Este desarrollo puede hacerlo `Calistenia Bolivia` ya que hace su equipo de sistema posee la capacidad de realizar este desarrollo.
- ⚠️ En caso de no lograr el desarrollo `Servisofts` acompañará en la configuración por un costo.
- ⏳ El tiempo será de un dia habil.



## Tiempo de desarrollo
Se estima que el desarrollo completo del proyecto tomará aproximadamente `2 semanas`. Este tiempo incluye el desarrollo, las pruebas y el lanzamiento en producción.

### Desglose del Tiempo de Desarrollo:

#### Semana 1:
- Configuracion del perfil en [Gananet](https://www.bg.com.bo/canales-digitales/gananet/).
- Creación del módulo `perfil Gananet`.
- Modificar la Sucursal del panel administrativo para que se pueda seleccionar el perfil gananet a utilizar.

#### Semana 2:
- Pruebas y gestion de consumo de recursos.


Este cronograma permite un desarrollo ágil y enfocado en la calidad, asegurando que el sistema esté listo para ser utilizado de manera eficiente y segura en el entorno de producción.


## Costo de desarrollo
|Descripción|Monto|Estado|Fecha Pago|
|-|-|-|-|
|Apoyo en la configuración del Perfil Cobrador en Gananet|$450.00|⚠️ Pendiente||
|Creación del módulo de `perfil Gananet`|$0.00|⚠️ Pendiente||
|Modificación de la sucursal en el panel administrativo|$450.00|⚠️ Pendiente||
|**COSTO TOTAL**|**$850.00**|||


## Recomendarciones 
Se recomienda que durante las dos semanas de pruebas se asigne la mayor cantidad de personal posible para asegurar la identificación y resolución de cualquier posible bug futuro. 
Esta asignación de recursos permitirá realizar pruebas exhaustivas y garantizar la estabilidad y fiabilidad del sistema antes de su lanzamiento en producción.

