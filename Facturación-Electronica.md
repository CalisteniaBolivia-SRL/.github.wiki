## Sistema de Facturación Electrónica.

El módulo de facturación automática se está desarrollando en conjunto con la empresa Strasol SRL. El proceso de integración consta de 4 partes principales.

1. Compra del certificado a Impuestos Nacionales. ( 136 Bs. )
2. Registro y configuración por parte de Strasol SRL. ( 50$ )
3. Acuerdo de precio por uso del servicio a Strasol SRL. ( ? )
4. Integración del sistema de Calistenia por parte de Servisofts SRL ( 3500 Bs. )


### Tareas.

28/12/2023
- Alvaro Siles realizo la compra del certificado en 28 Diciembre de 2023.
29/12/2023
- Ruddy Paz inicio la configuración la cuenta de Calistenia en el sistema iFacturacion. 
31/01/2024
- Se realizo el diseño del modulo de facturación en el sistema Calistenia y observamos la ventana /PaquetesVendidos se acordo que se creara un campo en la tabla donde dira si la factura fue generada o no generada, tenemos un link para ver la factura en impuestos, un link para descargar el pdf, y tenemos un botón anular. Se creara un nuevo reporte para mostrar el libro de ventas del `IFACTURACION`.
Dentro del paquete se creara un campo donde se escogerá el código de producto con el que se creara en la factura. Estos códigos nos los brinda impuestos a travez de su API de parametricas. El paquete que no cuente con un código de producto no será facturado automáticamente.



## Requerimientos

1. Usuario y contraseña de impuestos nacionales. ( Alvaro lo entrego en la fecha 01/02/2024) por whatsapp.
2. Nuevo certificado ( Ruddy lo esta revisando ).
3. Definir que compras serán facturadas automáticamente. 
4. Definir la glosa de la factura.






