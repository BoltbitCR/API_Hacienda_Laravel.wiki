`POST /api/v1/documents` hace el ciclo completo en **una sola llamada**:

```
consecutivo ─► clave (50 dígitos) ─► XML v4.4 ─► firma XAdES-EPES ─► token ATV ─► envío a recepción ─► se guarda
```

El **emisor sale de la empresa del token**: cédula, nombre, ubicación, teléfono y correo vienen de `GET /company`, así que no se mandan. El cliente envía el tipo de comprobante, el receptor, las líneas y los totales.

## Requisitos previos

- Datos del emisor completos y sus credenciales ATV y certificado `.p12` para el ambiente en que va a emitir. Ver [[Recursos de la empresa]].
- Token de la cuenta. Ver [[Autenticación]].

## Tipos de comprobante

| `tipo` | Comprobante | Receptor |
|---|---|---|
| `FE` | Factura electrónica | **Obligatorio** |
| `TE` | Tiquete electrónico | Opcional |
| `NC` | Nota de crédito | Opcional. Requiere `informacion_referencia`. |
| `ND` | Nota de débito | Opcional. Requiere `informacion_referencia`. |
| `FEC` | Factura electrónica de compra | Obligatorio |
| `FEE` | Factura electrónica de exportación | Obligatorio |
| `MR` | Mensaje receptor | **No use la vía REST.** Ver [[Limitaciones conocidas]]. |

## Ejemplo: tiquete con una línea exenta

```bash
curl -X POST https://su-servidor/api/v1/documents \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" -H "Accept: application/json" \
  -d @tiquete.json
```

```json
{
  "tipo": "TE",
  "environment": "stag",
  "fecha_emision": "2026-10-15T10:30:00-06:00",
  "codigo_actividad_emisor": "472101",
  "condicion_venta": "01",
  "omitir_receptor": "true",
  "medios_pago": [{ "tipoMedioPago": "01", "totalMedioPago": 1000 }],
  "detalles": [{
    "codigoCABYS": "2399999000000",
    "cantidad": 1,
    "unidadMedida": "Unid",
    "detalle": "Producto exento",
    "precioUnitario": 1000.00,
    "montoTotal": 1000.00,
    "subTotal": 1000.00,
    "baseImponible": 1000.00,
    "impuesto": [{ "codigo": "01", "codigoTarifa": "10", "tarifa": 0, "monto": 0 }],
    "impuestoAsumidoEmisorFabrica": 0,
    "impuestoNeto": 0,
    "montoTotalLinea": 1000.00
  }],
  "total_merc_exenta": 1000.00,
  "total_exento": 1000.00,
  "total_ventas": 1000.00,
  "total_ventas_neta": 1000.00,
  "total_impuestos": 0,
  "totalDesgloseImpuesto": "[{\"Codigo\":\"01\",\"CodigoTarifaIVA\":\"10\",\"TotalMontoImpuesto\":0}]",
  "total_comprobante": 1000.00
}
```

El código CABYS de este ejemplo es ilustrativo. Use el que le corresponde a su producto. **La tarifa de la línea tiene que coincidir con la que el catálogo CABYS le asigna a ese código.**

## Ejemplo: factura con IVA 13 %

```json
{
  "tipo": "FE",
  "environment": "stag",
  "fecha_emision": "2026-10-15T10:30:00-06:00",
  "codigo_actividad_emisor": "620100",
  "condicion_venta": "02",
  "plazo_credito": "30",
  "medios_pago": [{ "tipoMedioPago": "04", "totalMedioPago": 11300 }],
  "receptor_nombre": "Cliente Ejemplo S.A.",
  "receptor_tipo_identif": "02",
  "receptor_num_identif": "3101123456",
  "receptor_email": "facturas@cliente.cr",
  "detalles": [{
    "codigoCABYS": "8399000000000",
    "cantidad": 1,
    "unidadMedida": "Sp",
    "detalle": "Servicio profesional",
    "precioUnitario": 10000.00,
    "montoTotal": 10000.00,
    "subTotal": 10000.00,
    "baseImponible": 10000.00,
    "impuesto": [{ "codigo": "01", "codigoTarifa": "08", "tarifa": 13, "monto": 1300.00 }],
    "impuestoAsumidoEmisorFabrica": 0,
    "impuestoNeto": 1300.00,
    "montoTotalLinea": 11300.00
  }],
  "total_serv_gravados": 10000.00,
  "total_gravados": 10000.00,
  "total_ventas": 10000.00,
  "total_ventas_neta": 10000.00,
  "totalDesgloseImpuesto": "[{\"Codigo\":\"01\",\"CodigoTarifaIVA\":\"08\",\"TotalMontoImpuesto\":1300.00}]",
  "total_impuestos": 1300.00,
  "total_comprobante": 11300.00
}
```

## Campos de control

| Campo | Requerido | Notas |
|---|---|---|
| `tipo` | sí | `FE`, `TE`, `NC`, `ND`, `FEC`, `FEE` o `MR`. |
| `environment` | no | `stag` o `prod`. Sin él, se usa el `env` de la empresa. |
| `fecha_emision` | **en la práctica, sí** | ISO 8601 con zona: `2026-10-15T10:30:00-06:00`. El validador no lo exige, pero sin ella el XML sale con `FechaEmision` vacía. **Tiene que caer el mismo día que la clave**, que se arma con la hora de Costa Rica del servidor. |
| `consecutivo` | no | Si no lo manda, el API toma el siguiente del contador de la empresa para ese tipo y ambiente. |
| `sucursal` / `terminal` | no | Default `001` / `00001`. Van en la clave y en el consecutivo. |
| `codigoSeguridad` | no | 8 dígitos de la clave. Default `00000000`. |
| `params` | no | Objeto con parámetros extra del generador. Se combinan con el resto del cuerpo. |

Todos los demás campos (receptor, condición de venta, líneas, totales, referencias…) usan **los mismos nombres que el generador del API original**. Están todos en [[Referencia de parámetros]].

`detalles`, `medios_pago`, `informacion_referencia`, `otrosCargos` y `otros` pueden ir como arreglos u objetos JSON normales: el API los convierte al formato que espera el generador. **Excepción: `totalDesgloseImpuesto` tiene que ir como string JSON**, como en los ejemplos. El API no lo convierte, y el generador espera texto.

## Respuesta

`201 Created`:

```json
{
  "clave": "50615102600310112345600100001010000000001100000000",
  "consecutivo": "00100001010000000001",
  "xml": "<XML sin firmar, en base64>",
  "xmlFirmado": "<XML firmado, en base64>",
  "envio": { "Status": 202, "text": ["HTTP/1.1 202 Accepted", "...headers...", ""] },
  "document_id": 15
}
```

> [!IMPORTANT]
> **Que la respuesta sea `201` no quiere decir que Hacienda recibió el comprobante.** Hay que revisar `envio.Status`:
>
> | `envio.Status` | Significado |
> |---|---|
> | `202` | Hacienda lo recibió y lo está procesando. |
> | `400` | Hacienda lo rechazó en la recepción. La causa va en el header `X-Error-Cause`, dentro de `envio.text`. |
> | `401` / `403` | Problema con el token o las credenciales. |
> | `0` | No se pudo conectar con Hacienda (`text` trae el error). |
>
> En todos esos casos el comprobante queda guardado con estado `enviado` y la clave y el consecutivo se consumen.

La aceptación o el rechazo **definitivo** llega después, porque Hacienda procesa en segundo plano. La API REST no registra una `callbackUrl`, así que hay que consultar. Consulte con `GET /api/v1/documents/{id}/status`. Ver [[Consulta de estado]].

## Errores

| Status | Cuándo |
|---|---|
| `422` con `errors` | Falló la validación del cuerpo: falta `tipo`, `detalles`, los totales, etc. |
| `422` con `message` | No se pudo emitir: la empresa no tiene credenciales para el ambiente, no se encuentra el `.p12`, el PIN es incorrecto, el token de Hacienda falló o el generador no produjo XML. |
| `403` | El token no tiene una empresa asociada. |
| `429` | Más de 60 emisiones por minuto. |

## Consecutivos

El contador vive en la tabla `consecutives`, uno por **empresa × ambiente × tipo de comprobante**. Se incrementa con un bloqueo de fila, así que dos emisiones simultáneas no reciben el mismo número.

**Cada llamada consume un consecutivo**, aunque Hacienda después rechace el comprobante. Para re-emitir un comprobante rechazado, haga una emisión nueva: le toca otra clave.

## Comprobantes emitidos

| Endpoint | Qué hace |
|---|---|
| `GET /api/v1/documents` | Lista paginada, del más nuevo al más viejo. Filtros: `?environment=stag\|prod`, `?tipo=FE`, `?per_page=25`. |
| `GET /api/v1/documents/{id}` | `id`, `clave`, `consecutivo`, `tipo_documento`, `estado`, `environment`, `fecha_creacion`. |
| `GET /api/v1/documents/{id}/status` | Consulta a Hacienda y actualiza `estado`. Ver [[Consulta de estado]]. |
