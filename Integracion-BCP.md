
![image001](https://github.com/CalisteniaBolivia-SRL/.github/assets/7370358/dd18184d-eda5-4819-8f4b-f8288cd3b47f)


## Introducción
Integración para la emision de QR del sistema Calistenia Bolivia por medio del banco BCP.

## Objetivo
Realizar y documentar los pasos a seguir para la integracion con la APA del BCP.

## Desarrollo

### Información de la API
|||
|--|--|
|Título|Generación de QR v4|
|Versión|4.0.0|
|Protocolo|HTTPS|
|Sandbox URI|https://www99.bancred.com.bo/sandbox/api/v4/Qr/Generated|
|Live URI|https://apis.bcp.com.bo/OpenAPI_Qr/WebApi_Qr/api/v4/Qr/Generated|

Para el uso la API de generación de QR v4 se debe solicitar al BCP la generación de los siguientes
parámetros:
- Username
- Password
- appUserId
- Certificado.Pfx (.Pem) y Password del Certificado
- Cuenta de ahorro o corriente asociada a la Empresa




### Llenar los contratos correspondientes
- [Contrato de Recaudación - V1.2024.docx](https://github.com/user-attachments/files/15908632/Contrato.de.Recaudacion.-.V1.2024.docx)
- [Anexo I Contrato de Recaudación - V1.2024.docx](https://github.com/user-attachments/files/15908642/Anexo.I.Contrato.de.Recaudacion.-.V1.2024.docx)
- [Anexo II Contrato de Recaudación - V1.2024 (1).docx](https://github.com/user-attachments/files/15908634/Anexo.II.Contrato.de.Recaudacion.-.V1.2024.1.docx)

### Especificaciones técnicas
- [INTERACCION APIS DE PAGOS BCP.pdf](https://github.com/user-attachments/files/15908675/INTERACCION.APIS.DE.PAGOS.BCP.pdf)
- [1.- Especificaciones_Apis_QR_Generacion.pdf](https://github.com/user-attachments/files/15908668/1.-.Especificaciones_Apis_QR_Generacion.pdf)
- [2.- Especificaciones_Apis_QR_Consulta.pdf](https://github.com/user-attachments/files/15908669/2.-.Especificaciones_Apis_QR_Consulta.pdf)
- [3.- Especificaciones_Apis_QR_CallBack_NotificacionPago.pdf](https://github.com/user-attachments/files/15908670/3.-.Especificaciones_Apis_QR_CallBack_NotificacionPago.pdf)
- [4.- Especificaciones_Apis_QR_Actualizacion_Estado.pdf](https://github.com/user-attachments/files/15908673/4.-.Especificaciones_Apis_QR_Actualizacion_Estado.pdf)
- [5.- Especificaciones_Apis_ReportesQr.pdf](https://github.com/user-attachments/files/15908674/5.-.Especificaciones_Apis_ReportesQr.pdf)

### Contacto
Personal de contacto del BCP.
- Llerena Adrian Rodrigo <ALlerena@bcp.com.bo>
- Zegada Roda Jose Miguel <JZegada@bcp.com.bo>
- Gonzales Calderon Mariana Magaly <MGonzalesC@bcp.com.bo>

## Tiempos

El tiempo de desarrollo de la integración es de `2 meses` a partir de obtener los parámetros.

## Costo

El precio de la integración es de `$us 2.800,00`. No es necesario ningún firewall para la integración.