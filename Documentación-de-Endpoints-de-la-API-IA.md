
## Documentación de Endpoints de la API

![image](https://github.com/user-attachments/assets/9655a17b-2e78-4157-a19d-858e22956c74)

### Configuración General  
- **Base URL:** `https://calistenia.servisofts.com/images/rest/uplabsai/`  
- **Autorización:**  
  - **Método:** API Key  
  - **Clave (Key):** `Authorization`  
  - **Valor (Value):** `Uplabsai123.`  

---

### Endpoints Disponibles  

#### 1. Obtener Información de un Usuario  

Este endpoint devuelve la información completa de un usuario específico identificado por su `key_usuario`. Es útil para obtener detalles individuales como nombre, correo, o estado.  

**Endpoint:**  
`GET /getUser`  

**Parámetros:**  
- `key_usuario`: Identificador único del usuario.  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/getUser?key_usuario=fad45bc1-015a-48e9-9e7a-1162daaad707' \
--header 'Authorization: Uplabsai123.'
```  

---

#### 2. Listar Usuarios  

Este endpoint retorna una lista de todos los usuarios registrados en el sistema. Es útil para administrar y visualizar todos los usuarios disponibles.  

**Endpoint:**  
`GET /usuarios`  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/usuarios' \
--header 'Authorization: Uplabsai123.'
```  

---

#### 3. Obtener Comprobante de Venta  

Este endpoint devuelve información detallada de una venta específica, incluyendo datos del cliente, sucursal, y el paquete asociado. Es útil para generar comprobantes o validar ventas realizadas.  

**Endpoint:**  
`GET /comprobante`  

**Parámetros:**  
- `key_paquete_venta`: Identificador único del paquete de venta.  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/comprobante?key_paquete_venta=434e53de-153a-4424-a5a7-ddf3171d8acd' \
--header 'Authorization: Uplabsai123.'
```  

---

#### 4. Listar Paquetes  

Este endpoint devuelve todos los paquetes disponibles para la venta en cada sucursal. Es útil para consultar las opciones de paquetes activos en las cajas.  

**Endpoint:**  
`GET /paquetes`  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/paquetes' \
--header 'Authorization: Uplabsai123.'
```  

---

#### 5. Listar Paquetes para la App  

Este endpoint devuelve los paquetes activos disponibles para los usuarios en la aplicación móvil. Los paquetes son gestionados y habilitados por el encargado del call center.  

**Endpoint:**  
`GET /paquetes_app`  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/paquetes_app' \
--header 'Authorization: Uplabsai123.'
```  

---

#### 6. Consultar Clientes Activos  

Este endpoint retorna una lista de usuarios que tienen paquetes activos en cada sucursal. Es útil para identificar clientes activos en tiempo real.  

**Endpoint:**  
`GET /clientes_activos`  

**Ejemplo:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/clientes_activos' \
--header 'Authorization: Uplabsai123.'
```  



 
---

 
#### 7. Obtener Información de un Usuario por Teléfono

Este endpoint devolverá la información completa de un usuario específico identificado por su número de teléfono.

**Endpoint:**  
`GET /getUserPhone`  

**Parámetros:**  
- `telefono`: El número de teléfono del usuario (identificador único).  

**Ejemplo de solicitud:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/getUserPhone?telefono=+59169055412' \
--header 'Authorization: Uplabsai123.'
```

---

#### 8. Obtener Información de un Usuario por Correo Electrónico

Este endpoint devolverá la información completa de un usuario específico identificado por su correo electrónico.

**Endpoint:**  
`GET /getUserEmail`  

**Parámetros:**  
- `correo`: El correo electrónico del usuario (identificador único).  

**Ejemplo de solicitud:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/getUserEmail?correo=ruddypazd@gmail.com' \
--header 'Authorization: Uplabsai123.'
```

---

#### 9. Obtener Información de un Usuario por Cédula de Identidad (CI)

Este endpoint devolverá la información completa de un usuario específico identificado por su cédula de identidad (CI).

**Endpoint:**  
`GET /getUserCi`  

**Parámetros:**  
- `ci`: La cédula de identidad del usuario (identificador único).  

**Ejemplo de solicitud:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/getUserCi?ci=8943861' \
--header 'Authorization: Uplabsai123.'
```


---

 

#### 10. Generar Código QR  

Este endpoint genera un código QR que permite proceder con el pago de un paquete en la empresa **Calistenia Bolivia**. Se debe enviar la información del paquete y el usuario.  

**Endpoint:**  
`POST /solicitud_compra`  

**Parámetros (Body en formato JSON):**  
```json
{
  "component": "paqueteVentaUsuario",
  "version": "2.0.45",
  "key_paquete": "397c3437-8237-44b2-9f6b-38e1f8e847d9",
  "key_sucursal": "ff7f8192-ff66-4e97-8a8e-23daefe57743",
  "key_usuario": "fad45bc1-015a-48e9-9e7a-1162daaad707",
  "nit": "8943861",
  "razon_social": "cocacola",
  "correos": ["alvarosiles1@gmail.com"]
}
```  

**Ejemplo de solicitud:**  
```bash
curl --location --request POST 'https://calistenia.servisofts.com/images/rest/uplabsai/generarQr' \
--header 'Authorization: Uplabsai123.' \
--header 'Content-Type: application/json' \
--data-raw '{
  "component": "paqueteVentaUsuario",
  "version": "2.0.45",
  "key_paquete": "397c3437-8237-44b2-9f6b-38e1f8e847d9",
  "key_sucursal": "ff7f8192-ff66-4e97-8a8e-23daefe57743",
  "key_usuario": "fad45bc1-015a-48e9-9e7a-1162daaad707",
  "nit": "8943861",
  "razon_social": "cocacola",
  "correos": ["alvarosiles1@gmail.com"]
}'
```  

**Respuesta esperada:**  
```json

{"component":"paqueteVentaUsuario","estado":"exito","key_usuario":"fad45bc1-015a-48e9-9e7a-1162daaad707","correos":["alvarosiles1@gmail.com"],"data":{"estado":1,"key_usuario":"fad45bc1-015a-48e9-9e7a-1162daaad707","fecha_inicio":"2025-02-13T14:25:29.00092","fecha_on":"2025-02-13T14:25:29.00092","fecha_vencimiento":"2025-02-14T14:25:29.92","key_paquete":"397c3437-8237-44b2-9f6b-38e1f8e847d9","qrid":"25021301018000119157","razon_social":"cocacola","key_sucursal":"ff7f8192-ff66-4e97-8a8e-23daefe57743","fecha_pago":null,"monto":40,"correos":["alvarosiles1@gmail.com"],"nit":"8943861","qrImage":"xxxxx","key":"f8776ced-cc1f-4306-8864-88b2380cbfbf"},"key_paquete":"397c3437-8237-44b2-9f6b-38e1f8e847d9","nit":"8943861","razon_social":"cocacola","key_sucursal":"ff7f8192-ff66-4e97-8a8e-23daefe57743","version":"2.0.45"}
 
```  
---

 

#### 11. Verificar Pago de Paquete  

Este endpoint permite verificar si un paquete ha sido pagado o aún está pendiente. Se consulta mediante el identificador único del código QR (`qrid`).  

**Endpoint:**  
`GET /verificar_pago`  

**Parámetros:**  
- `qrid` *(string, requerido)*: Identificador único del código QR generado para el pago.  

**Ejemplo de solicitud:**  
```bash
curl --location 'https://calistenia.servisofts.com/images/rest/uplabsai/verificar_pago?qrid=25021301018000120133' \
--header 'Authorization: Uplabsai123.'
```  

**Ejemplo de respuesta:**  

- **Pago confirmado:** Si el paquete ha sido pagado, la respuesta incluirá una `fecha_pago`.  
```json
{
  "qrid": "25021301018000120133",
  "estado": "pagado",
  "fecha_pago": "2025-02-13T15:30:00.000Z"
}
```
  
- **Pago pendiente:** Si el paquete aún no ha sido pagado, el campo `fecha_pago` estará vacío o nulo.  
```json
{
  "qrid": "25021301018000125380",
  "estado": "pendiente",
  "fecha_pago": null
}
```

**Notas:**  
- Un `qrid` con `fecha_pago` distinta de `null` indica que el pago ha sido realizado con éxito.  
- Si `fecha_pago` es `null`, el pago sigue pendiente y el usuario debe completarlo.  

---


 
---

### Notas Importantes  
1. **Reemplazo de Parámetros:**  
   - Sustituye `key_usuario` y `key_paquete_venta` con valores válidos antes de realizar las solicitudes.  
2. **Seguridad:**  
   - Mantén la clave `Authorization` segura y evita compartirla en entornos públicos.  
3. **Pruebas:**  
   - Asegúrate de probar los endpoints en un entorno seguro antes de desplegar en producción.  
