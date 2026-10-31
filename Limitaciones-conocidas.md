Lo que hoy no funciona o no hace lo que parece. Está verificado contra el código de `v4.4`, y cada punto enlaza a su issue. Si corrige alguno, sáquelo de esta página.

## Emisión (API REST)

- **La validación REST es parcial.** Exige `tipo`, `condicion_venta`, `detalles`, los tres totales principales, `informacion_referencia` en NC/ND/REP y los campos propios del MR. Si falta otro dato obligatorio del comprobante, el XML sale incompleto y el rechazo llega de Hacienda, salvo que valide antes con `POST /documents/validate` o active `HACIENDA_XSD_BEFORE_SEND`. Ver [[Emisión de comprobantes]].
- **`totalDesgloseImpuesto` tiene que ir como string JSON.** A diferencia de `detalles` y `medios_pago`, el API no lo convierte.
- **El API no recibe el `callbackUrl` de Hacienda.** Puede mandar `callback_url` al emitir, pero el aviso llega a su sistema; el módulo legacy `w=callback` solo anota en el log.
- **Los receptores y productos guardados no se usan al emitir.** Son registros de consulta.
- **Consecutivo consumido tras un rechazo de Hacienda.** Si la recepción responde `400` o el comprobante sale rechazado, el número ya se usó. El API permite reintentar con el mismo `consecutivo` cuando Hacienda **no** lo recibió; si lo recibió, responde `409`.
- **Mensaje receptor con cédula alfanumérica.** El XSD oficial de `MensajeReceptor` exige `NumeroCedulaReceptor` numérico (`\d{9,12}`): una empresa receptora con cédula jurídica alfanumérica no puede confirmar comprobantes hasta que Hacienda publique el XSD corregido.
- **`GET /hacienda/comprobantes` con cédula alfanumérica.** El filtro `emisor` se arma solo con dígitos; con una cédula con letras no está verificado qué espera Hacienda.

## Esquema v4.4

- Los XSD de `resources/xsd/v4.4/` son los de la revisión de los Anexos con bitácora al 22/04/2026 (clave alfanumérica, códigos de referencia 13–17, `TipoDocIR` 19/20). La `xs:annotation` de `InformacionReferencia/Codigo` del XSD oficial sigue listando solo `01, 02, 04, 05, 99`: es texto de Hacienda, el catálogo real está en la enumeración.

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
- Las acciones de facturación son abiertas. `/api.php` está apagado por defecto (`LEGACY_API_ENABLED=false`); si lo enciende, protéjalo.
- `filesGetUrl` devuelve la ruta física del archivo; si el archivo está cifrado en reposo (certificados subidos desde esta versión), esa ruta contiene el cifrado. Use `files_view_file`, que lo descifra.
- Faltan fixtures de paridad para la mayoría de las rutas de `facturador`, `geoloc` y `sendMail`.

## Catálogos

- `GET /catalogs/id-types` devuelve los nombres heredados del original (`fisico`, `juridico`…), no los códigos `01`–`06` que pide el XML. ([#27](https://github.com/BoltbitCR/API_Hacienda_Laravel/issues/27))
