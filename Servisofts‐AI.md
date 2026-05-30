# API SERVISOFTS SRL

Integración de servicios para asistentes de Inteligencia Artificial, bots de WhatsApp y aplicaciones de terceros.

## Información de contacto



<table>
  <tr>
    <td>
      <img src="https://avatars.githubusercontent.com/u/69025139?v=4" width="80" style="border-radius:5%" alt="Servisofts SRL"/>
    </td>
    <td>

* Empresa: **SERVISOFTS SRL**
* Contacto: Ing. Ruddy Paz
* Teléfono: +591 75666929
    </td>
  </tr>
</table>

 

---

## Autenticación

Todos los endpoints privados requieren el siguiente encabezado HTTP:

```http
Authorization: <TOKEN>
```

---

## Endpoints Disponibles

| Método | Endpoint                                                | Descripción                                                     |
| ------ | ------------------------------------------------------- | --------------------------------------------------------------- |
| GET    | `/rest/servisoftsai/help`                               | Verifica el estado y disponibilidad de la API.                  |
| GET    | `/rest/servisoftsai/sucursales`                         | Obtiene el listado de sucursales registradas.                   |
| GET    | `/rest/servisoftsai/paquetes`                           | Consulta los paquetes disponibles para caja.                    |
| GET    | `/rest/servisoftsai/paquetes_app`                       | Consulta los paquetes disponibles para la aplicación móvil.     |
| GET    | `/rest/servisoftsai/getUser?key_usuario={id}`           | Obtiene la información de un usuario mediante su identificador. |
| GET    | `/rest/servisoftsai/getUserPhone?telefono={telefono}`   | Busca un usuario por número telefónico.                         |
| GET    | `/rest/servisoftsai/getUserEmail?correo={correo}`       | Busca un usuario por correo electrónico.                        |
| GET    | `/rest/servisoftsai/getUserCi?ci={ci}`                  | Busca un usuario por documento de identidad.                    |
| GET    | `/rest/servisoftsai/clientes_activos`                   | Obtiene el listado de clientes con membresías activas.          |
| GET    | `/rest/servisoftsai/usuarios`                           | Obtiene todos los usuarios registrados.                         |
| GET    | `/rest/servisoftsai/comprobante?key_paquete_venta={id}` | Recupera el comprobante asociado a una venta.                   |
| GET    | `/rest/servisoftsai/verificar_pago?qrid={qrid}`         | Verifica el estado de un pago mediante QR.                      |
| POST   | `/rest/servisoftsai/solicitud_compra`                   | Genera una solicitud de compra y devuelve el QR de pago.        |

---

## Formato de Respuesta

### Respuesta Exitosa

```json
{
  "result": "success",
  "data": {}
}
```

### Error de Autenticación

```json
{
  "result": "unauthorized",
  "message": "No estás autorizado"
}
```

### Error de Procesamiento

```json
{
  "result": "error",
  "message": "Descripción del error"
}
```

---

## Verificación de Servicio

```bash
curl https://calistenia.servisofts.com/rest/servisoftsai/help
```

Respuesta:

```json
{
  "result": "success",
  "time": "2024-11-08T00:34:19.000233",
  "message": "Bienvenido a Calistenia Bolivia"
}
```
