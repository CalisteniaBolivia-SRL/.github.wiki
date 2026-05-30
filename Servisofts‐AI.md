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


## 🌐 Base URL

| Entorno    | URL                                                   |
| ---------- | ----------------------------------------------------- |
| Producción | `https://calistenia.servisofts.com/rest/servisoftsai` |

---

# 🚀 Endpoints

| Método | Endpoint                              | Descripción                  | Ejemplo curl                                                                                                                                                |
| ------ | ------------------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GET    | `/help`                               | Verifica estado del servicio | `curl https://calistenia.servisofts.com/rest/servisoftsai/help`                                                                                             |
| GET    | `/sucursales`                         | Lista de sucursales          | `curl -H "Authorization: <TOKEN>" https://calistenia.servisofts.com/rest/servisoftsai/sucursales`                                                           |
| GET    | `/paquetes`                           | Paquetes de caja             | `curl -H "Authorization: <TOKEN>" https://calistenia.servisofts.com/rest/servisoftsai/paquetes`                                                             |
| GET    | `/paquetes_app`                       | Paquetes app móvil           | `curl -H "Authorization: <TOKEN>" https://calistenia.servisofts.com/rest/servisoftsai/paquetes_app`                                                         |
| GET    | `/getUser?key_usuario={id}`           | Usuario por ID               | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/getUser?key_usuario=123"`                                            |
| GET    | `/getUserPhone?telefono={telefono}`   | Usuario por teléfono         | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/getUserPhone?telefono=59170000000"`                                  |
| GET    | `/getUserEmail?correo={correo}`       | Usuario por correo           | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/getUserEmail?correo=test@mail.com"`                                  |
| GET    | `/getUserCi?ci={ci}`                  | Usuario por CI               | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/getUserCi?ci=1234567"`                                               |
| GET    | `/clientes_activos`                   | Clientes activos             | `curl -H "Authorization: <TOKEN>" https://calistenia.servisofts.com/rest/servisoftsai/clientes_activos`                                                     |
| GET    | `/usuarios`                           | Lista de usuarios            | `curl -H "Authorization: <TOKEN>" https://calistenia.servisofts.com/rest/servisoftsai/usuarios`                                                             |
| GET    | `/comprobante?key_paquete_venta={id}` | Comprobante de venta         | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/comprobante?key_paquete_venta=123"`                                  |
| GET    | `/verificar_pago?qrid={qrid}`         | Verifica pago QR             | `curl -H "Authorization: <TOKEN>" "https://calistenia.servisofts.com/rest/servisoftsai/verificar_pago?qrid=ABC123"`                                         |
| POST   | `/solicitud_compra`                   | Genera solicitud de compra   | `curl -X POST -H "Authorization: <TOKEN>" -H "Content-Type: application/json" -d '{}' https://calistenia.servisofts.com/rest/servisoftsai/solicitud_compra` |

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
