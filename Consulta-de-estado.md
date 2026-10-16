Hacienda procesa los comprobantes **de forma asíncrona**. Puede avisar del resultado a una `callbackUrl`, pero la API REST no registra ninguna al emitir, así que hay que preguntarle. El API ofrece dos consultas.

> En la capa legacy, `w=send` sí acepta `callbackUrl`. El receptor incluido (`w=callback&r=callback`) solo **anota el aviso en el log**: no actualiza ningún comprobante.

## De un comprobante emitido aquí

`GET /api/v1/documents/{id}/status`

Usa las credenciales ATV de la empresa para el ambiente del comprobante, le pregunta a Hacienda y **guarda en `estado`** el valor de `ind-estado` que responde Hacienda.

```json
{
  "document": { "id": 15, "clave": "506...", "estado": "aceptado", "environment": "api-stag", "...": "..." },
  "hacienda": {
    "clave": "506...",
    "fecha": "2026-10-15T10:31:02-06:00",
    "ind-estado": "aceptado",
    "respuesta-xml": "<MensajeHacienda en base64>"
  }
}
```

## De cualquier comprobante, por su clave

`GET /api/v1/hacienda/status?clave=<50 dígitos>&environment=prod`

Sirve para comprobantes **que este API no emitió**, por ejemplo la factura de un proveedor antes de aceptarla. Hacienda responde a cualquier contribuyente que tenga un token válido.

| Parámetro | Requerido | Notas |
|---|---|---|
| `clave` | sí | Exactamente 50 dígitos. |
| `environment` | no | `prod` o `stag`. Sin él, usa producción si la empresa tiene credenciales de producción, y si no, las de pruebas. |

```json
{ "clave": "506...", "environment": "prod", "hacienda": { "ind-estado": "aceptado", "respuesta-xml": "..." } }
```

| Status | Cuándo |
|---|---|
| `200` | Hacienda respondió. |
| `404` | Hacienda no tiene esa clave registrada (body vacío). |
| `422` | La clave no tiene 50 dígitos, la empresa no tiene credenciales, o las credenciales no autenticaron. |
| `502` | No se pudo hablar con Hacienda. |
| `429` | Más de 60 consultas por minuto. |

## Valores de `ind-estado`

| Valor | Qué significa |
|---|---|
| `recibido` / `procesando` | Hacienda lo tiene pero todavía no lo resuelve. En el sandbox puede tardar bastante. **No es un error.** Vuelva a consultar más tarde. |
| `aceptado` | Válido. |
| `rechazado` | Inválido. El motivo está en `respuesta-xml`. |
| `error` | Error del lado de Hacienda. |

## Cómo leer un rechazo

`respuesta-xml` es el **MensajeHacienda** en base64. Al decodificarlo, el nodo `DetalleMensaje` trae la lista de errores con su código y la línea:

```bash
echo "$RESPUESTA_XML" | base64 -d | xmllint --format -
```

```xml
<DetalleMensaje>Este comprobante fue procesado en el ambiente de pruebas...
-45  En la línea (1) el campo de Tarifa es obligatorio para el Codigo de Impuesto 01
</DetalleMensaje>
```

Los rechazos más comunes y su causa están en [[Solución de problemas]].

## Recomendaciones

- Consulte cada pocos minutos, no en un ciclo continuo. El límite es de 60 consultas por minuto.
- Guarde el `respuesta-xml` del estado final. El API **no lo guarda**: la columna `respuesta_mh_base64` de `documents` siempre queda vacía.
- En la [[capa legacy|API legacy]], la consulta es `w=consultar&r=consultarCom` con `clave`, `token` y `client_id`.
