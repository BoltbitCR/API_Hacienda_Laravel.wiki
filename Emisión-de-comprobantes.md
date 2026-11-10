`POST /api/v1/documents` hace el ciclo completo en **una sola llamada**:

```
consecutivo ─► clave (50 dígitos) ─► XML v4.4 ─► firma XAdES-EPES ─► token ATV ─► envío a recepción ─► se guarda
```

El **emisor sale de la empresa del token**: cédula, nombre, ubicación, teléfono y correo vienen de `GET /company`, así que no se mandan. El cliente envía el tipo de comprobante, el receptor, las líneas y los totales. La excepción es la [factura electrónica de compra](#factura-electrónica-de-compra-fec), donde la empresa es el receptor y el cliente manda al proveedor como emisor.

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
| `FEC` | Factura electrónica de compra | **La empresa.** El proveedor va como emisor (`emisor_*`). Requiere `informacion_referencia`. Ver [Factura electrónica de compra](#factura-electrónica-de-compra-fec). |
| `FEE` | Factura electrónica de exportación | Obligatorio |
| `REP` | Recibo electrónico de pago | Obligatorio. Condición de venta `09` u `11` y referencia con código `17`. |
| `MR` | Mensaje receptor (05/06/07) | Confirma un comprobante **recibido**. Campos propios: ver [Mensaje receptor](#mensaje-receptor-mr). |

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

## Factura electrónica de compra (`FEC`)

La FEC respalda una compra a alguien que **no está obligado a emitir comprobantes electrónicos**. Por eso los papeles van al revés que en una factura normal (Anexos 4.4, pág. 60: *«debe de ser firmada por el Receptor que es quien la emite y la envía al validador»*):

- **Receptor = la empresa.** Es quien compra, firma y envía. El API la pone sola en `receptor_*`; **no** mande `receptor_*` (responde `422`).
- **Emisor = el proveedor.** Mándelo en `emisor_*`.

| Campo | Requerido | Nota |
|---|---|---|
| `emisor_nombre`, `emisor_tipo_identif`, `emisor_num_identif` | sí | El proveedor. |
| `emisor_provincia`, `emisor_canton`, `emisor_distrito`, `emisor_otras_senas` | sí, salvo tipo `05` o `06` | Tiene que coincidir con la dirección inscrita del proveedor (rechazo **-37**). Los códigos se rellenan con ceros. |
| `emisor_otras_senas_extranjero` | opc. | Señas de un proveedor `05` (extranjero no domiciliado). |
| `emisor_email` | opc. | |
| `codigo_actividad_receptor` | sí | La actividad de **la empresa**. |
| `codigo_actividad_emisor` | opc. | La del proveedor, si está inscrito. Vacía no se escribe. |
| `informacion_referencia` | sí | El papel del proveedor que respalda la compra. Ver abajo. |

**Quién puede ser el proveedor** (págs. 19-20 de los Anexos 4.4):

| `emisor_tipo_identif` | Cuándo | Condiciones |
|---|---|---|
| `01`–`04` | Proveedor nacional | Tiene que estar **inscrito** ante Hacienda (rechazo **-37** si no). |
| `05` Extranjero no domiciliado | Solo servicios o bienes intangibles comprados a un proveedor no domiciliado (nota al pie 17) | Sin ubicación. La referencia tiene que ser `tipoDoc` `16` (pág. 19; si no, `422`). |
| `06` No contribuyente | Solo bienes usados que vende alguien no inscrito (nota al pie 18) | Sin ubicación. `condicion_venta` `13` «Venta Bienes Usados No Contribuyente» (si no, `422`; Hacienda rechaza con **-502**). La condición `13` existe solo en la FEC (nota al pie 24). |

**La referencia** (notas 9 y 10): el papel del proveedor que respalda la compra, con su número y su fecha. El `tipoDoc` sale de la nota 10; por ejemplo `14` régimen especial, `16` proveedor no domiciliado (obligatorio con un emisor `05`) o `99` otros con `tipoDocOtro`. Los tipos de un comprobante electrónico (`01`–`04` y otros, pág. 58) exigen una clave de 50 caracteres en `numero`. La fecha no puede tener más de 10 años.

La **clave** y el consecutivo son de la empresa, igual que en los demás comprobantes. En el JSON de recepción, `emisor` es el proveedor y `receptor` la empresa, como en el XML.

```json
{
  "tipo": "FEC",
  "environment": "stag",
  "condicion_venta": "01",
  "medios_pago": [{"tipoMedioPago": "01", "totalMedioPago": 11300}],
  "detalles": [{
    "codigoCABYS": "8313100000100", "cantidad": 1, "unidadMedida": "Sp",
    "detalle": "Servicio de mantenimiento", "precioUnitario": 10000,
    "montoTotal": 10000, "subTotal": 10000, "baseImponible": 10000,
    "impuesto": [{"codigo": "01", "codigoTarifa": "08", "tarifa": 13, "monto": 1300}],
    "impuestoAsumidoEmisorFabrica": 0, "impuestoNeto": 1300, "montoTotalLinea": 11300
  }],
  "total_ventas": 10000,
  "total_ventas_neta": 10000,
  "total_comprobante": 11300,
  "emisor_nombre": "Proveedor Ejemplo",
  "emisor_tipo_identif": "01",
  "emisor_num_identif": "111111111",
  "emisor_provincia": "1",
  "emisor_canton": "01",
  "emisor_distrito": "01",
  "emisor_otras_senas": "Frente al parque central",
  "codigo_actividad_receptor": "620100",
  "informacion_referencia": [{
    "tipoDoc": "99",
    "tipoDocOtro": "Factura en papel del proveedor",
    "numero": "000123",
    "fechaEmision": "2026-10-14T00:00:00-06:00",
    "codigo": "04",
    "razon": "Respalda la compra a un no obligado a emitir comprobantes electrónicos"
  }],
  "params": {
    "total_serv_gravados": 10000,
    "total_gravado": 10000,
    "total_impuestos": 1300,
    "totalDesgloseImpuesto": "[{\"Codigo\":\"01\",\"CodigoTarifaIVA\":\"08\",\"TotalMontoImpuesto\":1300}]"
  }
}
```

## Campos de control

| Campo | Requerido | Notas |
|---|---|---|
| `tipo` | sí | `FE`, `TE`, `NC`, `ND`, `FEC`, `FEE` o `MR`. |
| `environment` | no | `stag` o `prod`. Sin él, se usa el `env` de la empresa. |
| `fecha_emision` | no | ISO 8601 con zona: `2026-10-15T10:30:00-06:00`. Sin ella se usa la hora actual de Costa Rica. **La fecha de la clave sale de este campo**, así que siempre coinciden. |
| `situacion` | no | `normal` (default: la de la empresa), `contingencia` o `sininternet`. Va en la posición 42 de la clave. |
| `callback_url` | no | URL `https` a la que Hacienda avisa el resultado (`callbackUrl` del Anexo 3; reintenta 3 veces). El API no recibe ese aviso: lo recibe su sistema. |
| `consecutivo` | no | Si no lo manda, el API toma el siguiente del contador de la empresa para ese tipo y ambiente. |
| `sucursal` / `terminal` | no | Default `001` / `00001`. Van en la clave y en el consecutivo. |
| `codigoSeguridad` | no | 8 dígitos de la clave. Sin él se genera uno **aleatorio**. Mándelo si quiere que un reintento produzca la misma clave. |
| `params` | no | Objeto con parámetros extra del generador. Se combinan con el resto del cuerpo. |
| header `Idempotency-Key` | no | Hasta 100 caracteres. Repetir la petición con la misma llave nunca emite otro comprobante: devuelve el ya emitido o reintenta lo que Hacienda no recibió. Ver [Duplicados](#duplicados-e-idempotencia). |

Todos los demás campos (receptor, condición de venta, líneas, totales, referencias…) usan **los mismos nombres que el generador del API original**. Están todos en [[Referencia de parámetros]].

`detalles`, `medios_pago`, `informacion_referencia`, `otrosCargos` y `otros` pueden ir como arreglos u objetos JSON normales: el API los convierte al formato que espera el generador. **Excepción: `totalDesgloseImpuesto` tiene que ir como string JSON**, como en los ejemplos. El API no lo convierte, y el generador espera texto.

## Respuesta

El código HTTP refleja lo que respondió la recepción de Hacienda. Con `201 Created`:

```json
{
  "clave": "50615102600310112345600100001010000000001100000000",
  "consecutivo": "00100001010000000001",
  "xml": "<XML sin firmar, en base64>",
  "xmlFirmado": "<XML firmado, en base64>",
  "envio": { "Status": 202, "text": ["HTTP/1.1 202 Accepted", "...headers...", ""] },
  "document_id": 15,
  "estado": "enviado",
  "recepcion": { "status": 202, "causa": null }
}
```

`estado` y `recepcion` resumen lo que respondió la **recepción** de Hacienda:

| `recepcion.status` | `estado` | Significado |
|---|---|---|
| `202` | `enviado` | Hacienda lo recibió y lo está procesando. El resultado definitivo (`aceptado`/`rechazado`) llega después: consúltelo con `GET /documents/{id}/status` o reciba el `callback_url`. |
| `400` | `rechazado` | Hacienda lo rechazó en la recepción. `recepcion.causa` trae el header `X-Error-Cause` (por ejemplo, consecutivo ya registrado o XML inválido). |
| `401` / `403` / `5xx` | `error` | Problema con el token, las credenciales o Hacienda. |
| `0` | `error` | No se pudo conectar con Hacienda (`causa` trae el error). |

| Recepción | HTTP | Cuerpo |
|---|---|---|
| `202` | `201` | El de arriba. |
| `400` | `422` | El mismo cuerpo con `estado: rechazado` y, además, `message` con la causa. |
| `0`, `5xx` u otro | `502` | El mismo cuerpo con `estado: error` y `message`. Hacienda **no** lo recibió: se puede reintentar con el mismo `consecutivo` o, mejor, repetir con la misma `Idempotency-Key`, que reenvía el mismo XML firmado. |

`201` quiere decir que Hacienda **recibió** el comprobante; el resultado definitivo (`aceptado`/`rechazado`) llega después. `envio` se conserva por compatibilidad con integraciones viejas.

Si la emisión falla **antes** de enviar (certificado, PIN, credenciales rechazadas, XML), la respuesta es `422` y el intento queda igualmente registrado en `documents` con `estado = error` y el motivo en `mensaje_error`.

## Errores

| Status | Cuándo |
|---|---|
| `422` con `errors` | Falló la validación del cuerpo: falta `tipo`, `detalles`, los totales, etc. |
| `422` con `message` | No se pudo emitir: la empresa no tiene credenciales para el ambiente, no se encuentra el `.p12`, el PIN es incorrecto, el IdP de Hacienda rechazó las credenciales ATV, el generador no produjo XML o (con `HACIENDA_XSD_BEFORE_SEND=true`) el XML no cumple el XSD. También la recepción `400` (ver arriba). |
| `502` con `message` | Hacienda no recibió el comprobante (ver arriba). Se puede reintentar. |
| `503` con `message` y header `Retry-After` | El IdP de Hacienda (el que da el token) no responde, responde `5xx` o `429`. No se consumió consecutivo ni se registró nada: repita la misma petición más tarde. |
| `409` con `message` y `document_id` | Ese consecutivo ya llegó a Hacienda, o hay otra emisión en curso con la misma `Idempotency-Key`. Ver [Duplicados](#duplicados-e-idempotencia). |
| `403` | El token no tiene una empresa asociada. |
| `429` | Más de 60 emisiones por minuto. |

## Consecutivos

El contador vive en la tabla `consecutives`, uno por **empresa × ambiente × tipo de comprobante** (los mensajes receptor llevan una serie por tipo de confirmación: `CCE`, `CPCE`, `RCE`). Se incrementa con un bloqueo de fila, así que dos emisiones simultáneas no reciben el mismo número. Si manda `consecutivo`, se usa el suyo.

Antes de consumir el consecutivo, el API resuelve todo lo que puede fallar sin depender del comprobante: credenciales, certificado y token de Hacienda. Después reserva el número, registra el intento (`estado = generando`), genera, firma y envía. Si falla al generar o firmar, el intento queda en `error` con el motivo y **el número se consumió**: puede reintentar con el mismo `consecutivo` (Hacienda nunca lo vio) o dejar el hueco.

**Si Hacienda rechaza**, el consecutivo también se consumió. Un comprobante rechazado de forma definitiva se vuelve a emitir como un comprobante nuevo con referencia código `16` y `TipoDocIR` `10` a la clave rechazada.

## Duplicados e idempotencia

Dos protecciones, independientes:

1. **`Idempotency-Key`** (header, opcional, hasta 100 caracteres, única por empresa). Úselo con una llave por comprobante de su sistema (por ejemplo, el id de la venta) y repita **la misma petición** con la misma llave cuando no sepa si salió. Según el intento anterior:

   | Intento anterior | Qué hace el API |
   |---|---|
   | Hacienda lo recibió (`202`) o lo rechazó (`400`) | Devuelve lo emitido sin tocar Hacienda ni la numeración: `200` (o `422` si fue rechazado) con `clave`, `consecutivo`, `xmlFirmado`, `document_id`, `estado`, `recepcion` e `idempotent_replay: true`. |
   | Hacienda no lo recibió (`0`, `5xx`…) | Antes consulta la clave en Hacienda, porque el corte pudo darse después de que la recibió. **Si no la tiene**, reenvía **el mismo XML firmado** (misma clave y consecutivo) con un token nuevo y responde como una emisión (`201` / `422` / `502`) con `reenviado: true`. **Si ya la tiene**, no reenvía: el documento queda con recepción `202` y el estado que reporta Hacienda, y responde `201` con `ya_recibido: true`; desde ahí, la misma llave es un replay. Si el reenvío sale `400` y Hacienda ya muestra la clave, también queda recibido (`ya_recibido` y `reenviado: true`), no rechazado. **Si no se puede consultar**, responde `502` con `sin_confirmar: true` y `Retry-After`, no reenvía y el documento no cambia: repita con la misma llave. |
   | Falló antes de firmarse (certificado, PIN…) | Lo vuelve a emitir con **el mismo consecutivo**. El intento fallido queda en `documents` como historial, sin la llave. |
   | Sigue en curso (`generando`, menos de 10 min) u otra petición con la llave está en curso | `409`. |
2. **Consecutivo ya recibido → `409`.** Si el `consecutivo` que manda (o el que toca) ya tiene un comprobante del mismo tipo y ambiente que Hacienda **recibió** (`recepcion.status = 202`, o un registro anterior a esa columna que no quedó en `error`), el API responde `409` con `message` y el `document_id` existente, y no envía nada. Un intento anterior que Hacienda **no** recibió (`error`, `0`, `400`) no bloquea: se puede repetir con el mismo número.

## Validar sin emitir

`POST /api/v1/documents/validate` recibe **el mismo cuerpo** que la emisión, genera el XML con una clave provisional, lo firma con el certificado de la empresa y lo valida contra el XSD oficial v4.4. **No consume consecutivo ni envía nada.**

```json
{ "valid": false, "errors": ["Element '{...}CodigoCABYS': [facet 'length'] The value has a length of '5'; this differs from the allowed length of '13'. (línea 23)"], "xml": "<XML sin firmar, en base64>" }
```

Responde `200` aunque el comprobante no valide; `422` si el cuerpo no pasa la validación de la API o no hay credenciales/certificado.

Con `HACIENDA_XSD_BEFORE_SEND=true` la emisión hace esta misma validación con el XML firmado antes de enviarlo, y responde `422` (intento en `error`) si no cumple. Está apagado por defecto. Ver [[Configuración]].

## Mensaje receptor (`MR`)

Confirma un comprobante que **otro** emisor le mandó a la empresa (aceptación `1`, aceptación parcial `2` o rechazo `3`). A diferencia de los demás tipos, la `clave` es la del comprobante **recibido** y el consecutivo es el de la serie propia de confirmaciones (`05`, `06` o `07` según `mensaje`).

```json
{
  "tipo": "MR",
  "environment": "stag",
  "clave": "50601102600310199988800100001010000000001100000001",
  "mensaje": "1",
  "tipo_identificacion_emisor": "02",
  "numero_cedula_emisor": "3101999888",
  "fecha_emision": "2026-10-30T09:00:00-06:00",
  "total_factura": 1130.00,
  "monto_total_impuesto": 130.00,
  "codigo_actividad": "620100",
  "condicion_impuesto": "01"
}
```

| Campo | Requerido | Notas |
|---|---|---|
| `clave` | sí | 50 caracteres: la clave del comprobante recibido. |
| `mensaje` | sí | `1` aceptado, `2` aceptado parcialmente, `3` rechazado (nota 11). |
| `detalle_mensaje` | con `2` y `3` | Motivo, 5 a 160 caracteres. |
| `tipo_identificacion_emisor`, `numero_cedula_emisor` | sí | Quién emitió el comprobante recibido (`01`–`06` y su número). |
| `total_factura` | sí | Debe coincidir con el total del comprobante recibido. |
| `monto_total_impuesto` | si el comprobante tiene impuesto | |
| `codigo_actividad` | no | Actividad económica (6 caracteres) a la que se aplica el crédito. |
| `condicion_impuesto` | no | `01`–`05` (nota 18). |
| `monto_total_impuesto_acreditar`, `monto_total_gasto_aplicable` | no | Nota 18. |
| `fecha_emision` / `fecha_emision_doc` | no | Fecha de la confirmación; sin ella, ahora. |

El API arma `NumeroCedulaReceptor` y `NumeroConsecutivoReceptor` con los datos de la empresa y manda a la recepción el mismo JSON que `sendMensaje` de la capa legacy (`emisor`, `receptor`, `consecutivoReceptor`). La respuesta tiene el mismo formato que las demás emisiones; `clave` es la del comprobante recibido y `consecutivo` el de la confirmación.

Hacienda identifica la confirmación como `{clave}-{consecutivo}`. Con esa forma se consulta su estado (ver [[Consulta de estado]]) y se pregunta si ya la tiene antes de reenviarla con la misma `Idempotency-Key`.

> [!NOTE]
> El XSD oficial de `MensajeReceptor` todavía exige que `NumeroCedulaReceptor` sea numérico (`\d{9,12}`). Una empresa con cédula jurídica alfanumérica no puede confirmar comprobantes hasta que Hacienda publique el XSD corregido.

## Comprobantes emitidos

| Endpoint | Qué hace |
|---|---|
| `GET /api/v1/documents` | Lista paginada, del más nuevo al más viejo. Filtros: `?environment=stag\|prod`, `?tipo=FE`, `?per_page=25`. |
| `GET /api/v1/documents/{id}` | Los campos del listado (`id`, `clave`, `consecutivo`, `tipo_documento`, `estado`, `recepcion_status`, `mensaje_error`, `environment`, `fecha_creacion`) más `xml_enviado_base64` (el XML firmado que se envió) y `respuesta_mh_base64` (el `MensajeHacienda`, cuando ya se consultó). Esos dos XML son el respaldo fiscal: guárdelos. |
| `GET /api/v1/documents/{id}/status` | Consulta a Hacienda y actualiza `estado`. Ver [[Consulta de estado]]. |
