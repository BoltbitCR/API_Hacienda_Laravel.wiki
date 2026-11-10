Los nombres de los campos son **los mismos del generador del API original**: así una integración vieja puede pasar a la API REST sin renombrar nada. Esta página sirve para las dos vías, `POST /api/v1/documents` y `genXML` de la [[capa legacy|API legacy]].

## Campos que pone el API REST

En `POST /api/v1/documents` **no hace falta mandar** estos campos, porque el API los calcula o los toma de la empresa:

| Parámetro | De dónde sale |
|---|---|
| `clave`, `consecutivo` | Se generan. Ver [Emisión de comprobantes](Emisión-de-comprobantes#consecutivos). |
| `proveedor_sistemas` | `proveedor_sistemas` de la empresa; si está vacío, su cédula. |
| `emisor_nombre`, `emisor_nombre_comercial`, `emisor_tipo_identif`, `emisor_num_identif` | La empresa. |
| `emisor_provincia`, `emisor_canton`, `emisor_distrito`, `emisor_barrio`, `emisor_otras_senas` | La empresa. Los códigos se normalizan y el barrio se pasa a su nombre. |
| `emisor_cod_pais_tel`, `emisor_tel`, `emisor_email` | La empresa. |
| `cod_moneda`, `tipo_cambio` | `CRC` y el `tipo_cambio` de la empresa. |

En la **FEC** la empresa va como **receptor** (`receptor_*`) y el `emisor_*` es el proveedor, que manda usted: ver [Factura electrónica de compra](Emisión-de-comprobantes#factura-electrónica-de-compra-fec). Ahí el receptor no se puede reemplazar.

Si manda alguno de estos, **el suyo reemplaza el calculado**, salvo `consecutivo` (si lo manda, se usa el suyo) y `clave`, que siempre se calcula (en el `MR` la `clave` es la del comprobante recibido y sí se manda). Eso sirve, por ejemplo, para facturar en dólares con `cod_moneda=USD` y `tipo_cambio`.

En la capa legacy (`w=genXML`) hay que mandar todos.

## Parámetros por tipo de comprobante

`sí` = requerido · `opc.` = opcional · `—` = ese tipo no lo usa.

> La columna «requerido» es la que **valida la capa legacy**: si falta uno, responde `Falta el parametro requerido: X`. La API REST valida `tipo`, `condicion_venta`, `detalles`, `total_ventas`, `total_ventas_neta`, `total_comprobante`, `informacion_referencia` (en NC, ND, REP y FEC) y los campos del `MR`. Si falta otro requerido, el XML sale incompleto y Hacienda lo rechaza.

| Parámetro | FE | TE | NC | ND | FEC | FEE |
|---|---|---|---|---|---|---|
| `codigo_actividad_emisor` | **sí** | **sí** | **sí** | **sí** | opc. | **sí** | 
| `codigo_actividad_receptor` | opc. | — | opc. | opc. | **sí** | — | 
| `fecha_emision` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `receptor_nombre` | **sí** | opc. | opc. | opc. | la empresa | opc. |
| `receptor_tipo_identif` | **sí** | opc. | opc. | opc. | la empresa | **sí** |
| `receptor_num_identif` | **sí** | opc. | opc. | opc. | la empresa | **sí** |
| `receptor_nombre_comercial` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `receptor_provincia` | opc. | opc. | opc. | opc. | opc. | — | 
| `receptor_canton` | opc. | opc. | opc. | opc. | opc. | — | 
| `receptor_distrito` | opc. | opc. | opc. | opc. | opc. | — | 
| `receptor_barrio` | opc. | opc. | opc. | opc. | opc. | — | 
| `receptor_otras_senas` | opc. | opc. | opc. | opc. | opc. | — | 
| `receptor_otras_senas_extranjero` | opc. | opc. | opc. | opc. | — | opc. | 
| `receptor_cod_pais_tel` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `receptor_tel` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `receptor_email` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `registrofiscal8707` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `condicion_venta` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `condicion_venta_otros` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `plazo_credito` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `medios_pago` | **sí** | **sí** | **sí** | **sí** | **sí** | opc. | 
| `total_serv_gravados` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_serv_exentos` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_serv_exonerados` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_serv_no_sujeto` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_merc_gravada` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_merc_exenta` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_merc_exonerada` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_merc_no_sujeta` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_gravados` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_exento` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_exonerado` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_no_sujeto` | opc. | opc. | opc. | opc. | opc. | — | 
| `total_ventas` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `total_descuentos` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_ventas_neta` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `totalDesgloseImpuesto` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_impuestos` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_impuestos_asumidos_fabrica` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `totalIVADevuelto` | opc. | opc. | opc. | opc. | — | — | 
| `totalOtrosCargos` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `total_comprobante` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `otros` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `detalles` | **sí** | **sí** | **sí** | **sí** | **sí** | **sí** | 
| `informacion_referencia` | opc. | opc. | **sí** | **sí** | **sí** | opc. | 
| `otrosCargos` | opc. | opc. | opc. | opc. | opc. | opc. | 
| `omitir_receptor` | — | opc. | opc. | opc. | — | — | 
| `otrosType` | — | opc. | opc. | opc. | opc. | — | 
| `emisor_nombre`, `emisor_tipo_identif`, `emisor_num_identif` | la empresa | la empresa | la empresa | la empresa | **sí** (el proveedor) | la empresa |
| `emisor_provincia`, `emisor_canton`, `emisor_distrito`, `emisor_otras_senas` | la empresa | la empresa | la empresa | la empresa | **sí**, salvo tipo `05`/`06` | la empresa |
| `emisor_otras_senas_extranjero` | — | — | — | — | opc. | — |

### Qué es cada uno

| Parámetro | Descripción |
|---|---|
| `codigo_actividad_emisor` | Código de actividad económica del emisor, inscrito en Hacienda. Se completa con ceros a la izquierda hasta 6 caracteres. |
| `codigo_actividad_receptor` | Actividad del receptor. En `FEC` es obligatoria: es la de la empresa, que ahí es el receptor. |
| `fecha_emision` | ISO 8601 con zona horaria (`2026-10-15T10:30:00-06:00`). |
| `receptor_*` | Datos del receptor. `receptor_tipo_identif` usa los mismos códigos numéricos del emisor. La ubicación sale solo si vienen provincia, cantón, distrito y otras señas. |
| `receptor_otras_senas_extranjero` | Dirección de un receptor extranjero, máx. 300 caracteres. |
| `omitir_receptor` | `"true"` omite el nodo `Receptor` completo. Úselo en un `TE` sin cliente identificado: si manda el nodo con datos vacíos, el XML no valida. |
| `registrofiscal8707` | Registro fiscal de la Ley 8707 (bebidas alcohólicas). |
| `condicion_venta` | `01` contado, `02` crédito, etc. (Anexos v4.4). |
| `condicion_venta_otros` | Descripción cuando `condicion_venta` es `99`. |
| `plazo_credito` | Días de crédito, cuando la venta es a crédito. |
| `medios_pago` | Arreglo JSON, **máx. 4** (los demás se descartan). Ver abajo. |
| `total_serv_*`, `total_merc_*` | Totales del resumen, separados en servicios y mercancías y en gravado, exento, exonerado y no sujeto. Ver [[Impuestos y tarifas]]. |
| `total_gravados`, `total_exento`, `total_exonerado`, `total_no_sujeto` | Sumas de servicios más mercancías de cada grupo. |
| `total_ventas`, `total_descuentos`, `total_ventas_neta` | Venta bruta, descuentos y venta neta. |
| `totalDesgloseImpuesto` | **String JSON** con el desglose del impuesto por código y tarifa. Ver abajo. |
| `total_impuestos`, `total_impuestos_asumidos_fabrica`, `totalIVADevuelto` | Totales de impuesto. |
| `totalOtrosCargos`, `otrosCargos` | Otros cargos (máx. 15). Ver abajo. |
| `total_comprobante` | Total final. |
| `informacion_referencia` | Arreglo JSON de documentos referenciados. Obligatorio en `NC`, `ND` y `FEC`. |
| `otros` | Objeto JSON con `otroTexto` y `otroContenido`. |

## `detalles`: líneas del comprobante

Arreglo JSON, una entrada por línea. **Cuatro campos son obligatorios en cada línea**: `codigoCABYS`, `subTotal`, `impuestoAsumidoEmisorFabrica` e `impuestoNeto`. Si falta uno, el generador corta con `Se requiere el campo X en el detalle #N`.

```json
{
  "codigoCABYS": "8399000000000",
  "codigoComercial": [{ "tipo": "01", "codigo": "A123" }],
  "cantidad": 2,
  "unidadMedida": "Unid",
  "unidadMedidaComercial": "Caja",
  "tipoTransaccion": "01",
  "detalle": "Descripción del bien o servicio (máx. 200)",
  "precioUnitario": 150.00,
  "montoTotal": 300.00,
  "descuento": [{ "montoDescuento": 20.00, "codigoDescuento": "99", "codigoDescuentoOTRO": "PROMO", "naturalezaDescuento": "Promoción" }],
  "subTotal": 280.00,
  "IVACobradoFabrica": 0,
  "baseImponible": 280.00,
  "impuesto": [{ "codigo": "01", "codigoTarifa": "08", "tarifa": 13, "monto": 36.40 }],
  "impuestoAsumidoEmisorFabrica": 0,
  "impuestoNeto": 36.40,
  "montoTotalLinea": 316.40
}
```

| Campo | Notas |
|---|---|
| `codigoCABYS` | Código CABYS de 13 dígitos. **La tarifa del impuesto tiene que ser la que el catálogo CABYS le asigna.** |
| `codigoComercial` | Hasta 5 códigos propios (`tipo` + `codigo`). |
| `unidadMedida` | Unidad del catálogo de Hacienda (`Unid`, `Sp`, `Kg`, …). Ver `GET catalogs/measure-units`. |
| `descuento` | Arreglo de descuentos de la línea. |
| `baseImponible` | Base sobre la que se calcula el impuesto. **Va siempre en v4.4**, también en líneas exentas. |
| `impuesto` | Arreglo de impuestos. **Va siempre en v4.4.** Ver la tabla siguiente. |
| `impuestoNeto` | Impuesto menos lo exonerado. En la `FEE` no se escribe: la `LineaDetalle` del XSD 4.4 de exportación pasa de `Impuesto` a `MontoTotalLinea`, sin `ImpuestoNeto` (ni `BaseImponible` ni `ImpuestoAsumidoEmisorFabrica`). Si los manda, se ignoran. |
| `numeroVINoSerie`, `registroMedicamento`, `formaFarmaceutica` | Para vehículos y medicamentos. |
| `detalleSurtido` | Componentes de un surtido (combo). Las líneas usan los mismos campos con el sufijo `Surtido`. |

### `impuesto[]`

| Campo | Notas |
|---|---|
| `codigo` | Tipo de impuesto: `01` IVA, `02` selectivo de consumo, …, `99` otros. Ver `GET catalogs/tax-types`. |
| `codigoImpuestoOtro` | Descripción cuando `codigo` es `99`. |
| `codigoTarifa` | Código de tarifa del IVA (`01`–`11`). Ver [[Impuestos y tarifas]]. |
| `tarifa` | Porcentaje. **Mándelo siempre, también cuando vale 0.** |
| `factorIVA` | Factor de cálculo del IVA, cuando aplica. |
| `monto` | Impuesto **bruto** de la línea. Lo exonerado se resta aparte, en `impuestoNeto`. |
| `datosImpuestoEspecifico` | Para los impuestos `03`–`06`: `cantidadUnidadMedida`, `porcentaje`, `proporcion`, `volumenUnidadConsumo`, `impuestoUnidad`. |
| `exoneracion` | Ver abajo. |

### `impuesto[].exoneracion`

```json
{
  "tipoDocumento": "01",
  "tipoDocumentoOtro": "",
  "numeroDocumento": "AL-00012345-25",
  "numeroArticulo": "1",
  "numeroInciso": "1",
  "nombreInstitucion": "01",
  "nombreInstitucionOtros": "",
  "fechaEmision": "2026-01-15T00:00:00-06:00",
  "tarifaExoneracion": 13,
  "montoExoneracion": 36.40
}
```

`tarifaExoneracion` son **puntos de tarifa** exonerados, no un porcentaje del impuesto. Por ejemplo, 13 exonera todo el IVA al 13 %.

## `medios_pago`

```json
[{ "tipoMedioPago": "01", "totalMedioPago": 1000.00 },
 { "tipoMedioPago": "99", "medioPagoOtros": "Canje", "totalMedioPago": 500.00 }]
```

`tipoMedioPago` (nota 6 de los Anexos 4.4): `01` efectivo, `02` tarjeta, `03` cheque, `04` transferencia o depósito bancario, `05` recaudado por terceros, `06` SINPE Móvil, `07` plataforma digital, `99` otros (en ese caso lleva `medioPagoOtros`). El catálogo completo está en los Anexos v4.4. `totalMedioPago` va con hasta 5 decimales, como `total_comprobante`. Con dos o más medios, la suma tiene que coincidir con `total_comprobante` o Hacienda rechaza el comprobante.

## `totalDesgloseImpuesto`

Una entrada por cada combinación de impuesto y tarifa que aparezca en las líneas. **Se manda como string JSON.**

```json
"[{\"Codigo\":\"01\",\"CodigoTarifaIVA\":\"08\",\"TotalMontoImpuesto\":1300.00},{\"Codigo\":\"01\",\"CodigoTarifaIVA\":\"10\",\"TotalMontoImpuesto\":0}]"
```

## `informacion_referencia`

```json
[{
  "tipoDoc": "01",
  "numero": "50601012600310112345600100001010000000001100000000",
  "fechaEmision": "2026-01-01T10:00:00-06:00",
  "codigo": "01",
  "razon": "Anula documento de referencia"
}]
```

| Campo | Notas |
|---|---|
| `tipoDoc` | Tipo del documento referenciado (nota 10). Se aceptan `01`–`20` y `99`; cualquier otro valor da error. `19` factura de exportación, `20` recibo electrónico de pago. Con `99` va `tipoDocOtro`. |
| `numero` | Clave (50 dígitos) o número del documento referenciado. |
| `fechaEmision` | Fecha del documento referenciado. **Obligatoria**: sin ella, la referencia se omite sin aviso. |
| `codigo` | Código de referencia (nota 9): `01` anula, `02` corrige monto, `04`–`12`, `13` anula por error material, `14` corrige monto por error material, `15` sustituye por error material, `16` sustituye comprobante rechazado, `17` pago (solo REP), `99` otros (con `codigoOtro`). |
| `razon` | Texto libre. |

## `otrosCargos`

```json
[{ "tipoDocumentoOC": "06", "detalle": "Servicio 10 %", "porcentajeOC": 10, "montoCargo": 1000.00 }]
```

Otros campos: `tipoDocumentoOTROS` (con tipo `99`) y `tipoIdentidadTercero`, `numeroIdentidadTercero` y `nombreTercero` (cargos cobrados a nombre de un tercero). Se aceptan como máximo 15.

## `otros`

```json
{
  "otroTexto": [{ "codigo": "OBS", "texto": "Observación libre" }],
  "otroContenido": [{ "codigo": "CONT1", "contenidoEstructurado": { "Contacto": { "Correo": "a@b.cr" } } }]
}
```

## Mensaje receptor (`MR`)

Por la API REST: ver [Mensaje receptor](Emisión-de-comprobantes#mensaje-receptor-mr). Por la capa legacy (`w=genXML&r=gen_xml_mr`): `clave` (del comprobante **recibido**), `numero_cedula_emisor`, `fecha_emision_doc`, `mensaje` (`1` aceptado, `2` aceptado parcial, `3` rechazado), `detalle_mensaje`, `monto_total_impuesto`, `codigo_actividad`, `condicion_impuesto`, `monto_total_impuesto_acreditar`, `monto_total_gasto_aplicable`, `total_factura`, `numero_cedula_receptor` y `numero_consecutivo_receptor`.

> Los catálogos oficiales completos (condiciones de venta, medios de pago, códigos de referencia, tipos de documento de exoneración, etc.) están en los **Anexos y Estructuras v4.4** del Ministerio de Hacienda. Esta wiki no los copia, porque Hacienda los actualiza.
