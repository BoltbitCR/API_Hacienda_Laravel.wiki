Hacienda procesa los comprobantes **de forma asíncrona**. Puede avisar del resultado a la `callback_url` que mande al emitir (la recibe su sistema, no el API), o puede preguntarle. El API ofrece estas consultas.

> En la capa legacy, `w=send` sí acepta `callbackUrl`. El receptor incluido (`w=callback&r=callback`) solo **anota el aviso en el log**: no actualiza ningún comprobante.

## De un comprobante emitido aquí

`GET /api/v1/documents/{id}/status`

Usa las credenciales ATV de la empresa para el ambiente del comprobante, le pregunta a Hacienda y **guarda en `estado`** el valor de `ind-estado` y en `respuesta_mh_base64` el `respuesta-xml` (el `MensajeHacienda`) que responde Hacienda. `document` trae los mismos campos que `GET /documents/{id}`, incluidos `xml_enviado_base64` y `respuesta_mh_base64`.

Un `MR` se consulta como `{clave}-{consecutivo}`: la clave del comprobante recibido y el consecutivo de 20 dígitos de la confirmación (`consecutivoReceptor`). Así lo identifica Hacienda; con la clave sola respondería el estado de la factura del proveedor. `hacienda.clave` trae esa forma compuesta.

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

| Status | Cuándo |
|---|---|
| `200` | Hacienda respondió con el estado. |
| `404` | Hacienda no tiene esa clave: nunca recibió el comprobante. Hacienda lo responde con `400` y `X-Error-Cause` «El comprobante [clave] no ha sido recibido.»; el API lo traduce a `404`. `estado` no cambia. |
| `422` | La empresa no tiene credenciales para ese ambiente o el IdP las rechazó. |
| `502` | No se pudo consultar Hacienda (sin conexión, `5xx`, otro `400`, o un `200` sin estado; `message` trae la causa). `estado` no cambia. |
| `503` | El IdP de Hacienda no responde. Header `Retry-After`. |

## De cualquier comprobante, por su clave

`GET /api/v1/hacienda/status?clave=<50 dígitos>&environment=prod`

Sirve para comprobantes **que este API no emitió**, por ejemplo la factura de un proveedor antes de aceptarla. Hacienda responde a cualquier contribuyente que tenga un token válido.

| Parámetro | Requerido | Notas |
|---|---|---|
| `clave` | sí | Exactamente 50 caracteres alfanuméricos. |
| `environment` | no | `prod` o `stag`. Sin él, usa producción si la empresa tiene credenciales de producción, y si no, las de pruebas. |

```json
{ "clave": "506...", "environment": "prod", "hacienda": { "ind-estado": "aceptado", "respuesta-xml": "..." } }
```

| Status | Cuándo |
|---|---|
| `200` | Hacienda respondió. |
| `404` | Hacienda no tiene esa clave registrada (responde `400` «no ha sido recibido», o `404`). |
| `422` | La clave no tiene 50 dígitos, la empresa no tiene credenciales, o las credenciales no autenticaron. |
| `502` | No se pudo consultar Hacienda (sin conexión, `5xx`, otro `400`, o un `200` sin estado; `message` trae la causa). |
| `503` | El IdP de Hacienda no responde. Header `Retry-After`. |
| `429` | Más de 60 consultas por minuto. |

## Comprobantes registrados del emisor

`GET /api/v1/hacienda/comprobantes?environment=prod`

Lista **todo lo que Hacienda tiene registrado con la empresa como emisor**, también lo emitido con otro sistema. Sirve para retomar la numeración: los consecutivos que ya existen en Hacienda se rechazan con **-99**.

El API arma el emisor con el `tipo_cedula` y la `cedula` de la empresa: el tipo a 2 dígitos y la cédula rellenada con ceros a 12, por ejemplo `01000702150493`. Hacienda pagina de 50 en 50 y el API recorre todas las páginas.

| Parámetro | Requerido | Notas |
|---|---|---|
| `environment` | no | `prod` o `stag`. Sin él, la misma regla que la consulta por clave. |

```json
{
  "environment": "prod",
  "emisor": "01000702150493",
  "total": 97,
  "comprobantes": [{ "clave": "506...", "fecha": "2026-10-22T10:00:00-06:00", "...": "..." }]
}
```

Cada comprobante viaja tal como lo da Hacienda. El consecutivo está dentro de la clave, en las posiciones 22 a 41 (contando desde 1): sucursal (3), terminal (5), tipo (2) y número (10).

| Status | Cuándo |
|---|---|
| `200` | Hacienda respondió todas las páginas. `comprobantes` puede venir vacío. |
| `422` | La empresa no tiene tipo y número de identificación, no tiene credenciales, o las credenciales no autenticaron. |
| `502` | Hacienda falló en alguna página o no se pudo hablar con ella. |
| `503` | El IdP de Hacienda no responde. Header `Retry-After`. |
| `429` | Más de 10 consultas por minuto. |

Las confirmaciones del receptor (tipos 05 a 07) **no aparecen** en esta lista: Hacienda no las expone ahí.

La URL de Hacienda se puede cambiar con `HACIENDA_STAG_COMPROBANTES` y `HACIENDA_PROD_COMPROBANTES`.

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
- Guarde el `respuesta-xml` del estado final en su sistema. El API lo conserva en `documents.respuesta_mh_base64` y lo devuelve en `GET /documents/{id}`, pero la conservación de 5 años es responsabilidad del emisor.
- El token de Hacienda se reutiliza mientras esté vigente (5 minutos): consultar seguido no pide un token por consulta.
- En la [[capa legacy|API legacy]], la consulta es `w=consultar&r=consultarCom` con `clave`, `token` y `client_id`.
