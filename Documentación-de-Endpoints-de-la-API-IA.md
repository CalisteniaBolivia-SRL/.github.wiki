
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

### Notas Importantes  
1. **Reemplazo de Parámetros:**  
   - Sustituye `key_usuario` y `key_paquete_venta` con valores válidos antes de realizar las solicitudes.  
2. **Seguridad:**  
   - Mantén la clave `Authorization` segura y evita compartirla en entornos públicos.  
3. **Pruebas:**  
   - Asegúrate de probar los endpoints en un entorno seguro antes de desplegar en producción.  
