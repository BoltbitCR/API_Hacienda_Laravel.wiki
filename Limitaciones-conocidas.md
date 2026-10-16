Lo que hoy no funciona o no hace lo que parece. Está verificado contra el código de `v4.4`, y cada punto enlaza a su issue. Si corrige alguno, sáquelo de esta página.

## Emisión (API REST)

- **`MR` (mensaje receptor) por REST no sirve.** El servicio de emisión reemplaza la `clave` por una generada, pero un MR tiene que llevar la clave **del comprobante recibido**. Además, el envío no manda `consecutivoReceptor`. Por ahora use la capa legacy: `genXML/gen_xml_mr` → `firmar` → `send/sendMensaje`. ([#24](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/24))
- **La respuesta `201` no confirma la recepción.** El comprobante queda guardado con estado `enviado` aunque Hacienda lo rechace en la recepción (`envio.Status` 400) o no se pueda conectar (`0`). Revise siempre `envio.Status`. ([#25](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/25))
- **La validación REST es mínima.** Solo exige `tipo`, `condicion_venta`, `detalles` y los tres totales principales. Si falta otro dato obligatorio del comprobante, el XML sale incompleto y el rechazo llega de Hacienda.
- **`fecha_emision` no es obligatoria en el validador**, pero sin ella el XML sale con `FechaEmision` vacía.
- **`totalDesgloseImpuesto` tiene que ir como string JSON.** A diferencia de `detalles` y `medios_pago`, el API no lo convierte.
- **No se guarda la respuesta de Hacienda.** La columna `documents.respuesta_mh_base64` siempre queda vacía. ([#25](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/25))
- **No hay `callbackUrl` en REST**, así que el estado se actualiza solo cuando alguien consulta `GET /documents/{id}/status`.
- **Cada emisión pide un token nuevo a Hacienda.** No se guardan en caché.
- **Los receptores y productos guardados no se usan al emitir.** Son registros de consulta.

## Esquema v4.4

- **`informacion_referencia.tipoDoc` acepta `01`–`18` y `99`.** Los Anexos v4.4 actualizados agregan los tipos `19` y `20`, que el generador todavía rechaza. ([#17](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/17))

## Validación XSD

- **Los XSD de `resources/xsd/v4.4/` no cargan completos.** Importan `../../xmldsig-core-schema.xsd`, pero el archivo está en `resources/xsd/`, un nivel más abajo. `XsdValidatorService` usa esa carpeta, así que su validación falla con cualquier XML, y con ella `w=check&r=checkxml`. ([#23](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/23)) Mientras tanto, valide con los de `legacy/www/xsd/`. Ver [Solución de problemas](Solución-de-problemas#validar-el-xml-contra-los-esquemas-oficiales).

## Configuración que no tiene efecto

Estas variables están en `config/hacienda.php` pero **ningún código las lee** ([#26](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/26)):

| Variable | Qué pasa |
|---|---|
| `HACIENDA_ENV` | El ambiente sale de cada petición (`environment`) o de la empresa (`env`). |
| `LEGACY_OPEN_ENDPOINTS` | Las acciones de facturación legacy son abiertas siempre. |
| `HACIENDA_POLICY_URL`, `HACIENDA_POLICY_DIGEST` | El firmador lee una clave de configuración que no existe (`hacienda.sign_policy_override`), así que siempre usa la política v4.4 que trae el paquete de firma. Esa es la correcta. |

## Capa legacy

- `w=callback` solo anota el aviso en el log y no actualiza ningún comprobante.
- `w=crlibreall` no hace nada: responde `null`, igual que el original.
- Las acciones de facturación son abiertas. No exponga `/api.php` sin protegerlo.
- Faltan fixtures de paridad para la mayoría de las rutas de `facturador`, `geoloc` y `sendMail`.

## Catálogos

- `GET /catalogs/id-types` devuelve los nombres heredados del original (`fisico`, `juridico`…), no los códigos `01`–`06` que pide el XML. ([#27](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/27))
