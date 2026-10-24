Es una capa de compatibilidad con el [API_Hacienda de CRLibre](https://github.com/CRLibre/API_Hacienda). Los clientes que ya lo usaban **pueden apuntar a esta instalación sin cambiar su código**: reciben las mismas respuestas, con los mismos códigos HTTP y las mismas rarezas del original. Lo garantiza una suite de tests de paridad. Ver [[Pruebas]].

> Para integraciones nuevas use la [[API REST v1|Emisión de comprobantes]]: emite en una sola llamada, usa tokens y no depende de la IP.

## Activarlo

Viene **apagado**: mientras no se active, `/api.php` responde **404** a cualquier petición. Para usarlo, agregue al `.env`:

```dotenv
LEGACY_API_ENABLED=true
```

y reinicie la aplicación (en Docker, el contenedor: el arranque vuelve a cachear la configuración). La API REST v1 funciona igual con el interruptor encendido o apagado. Ver [[Configuración]].

## Formato de las peticiones

```
GET|POST /api.php?w=<módulo>&r=<acción>&<parámetros>
```

Los parámetros pueden ir de tres maneras, y se buscan en este orden:

1. **Query string**, si trae `w`.
2. **Formulario** (`application/x-www-form-urlencoded` o `multipart/form-data`), si trae `w`.
3. **Cuerpo JSON crudo** con `w` y `r` adentro.

Si el cuerpo no es JSON válido, la respuesta es el texto plano `La informacion json enviada contiene errores.`

Un parámetro que solo tiene espacios cuenta como ausente.

## Formato de las respuestas

```json
{ "status": "ok", "resp": { "...": "..." } }
{ "status": "error", "resp": "ERROR: Falta el parametro requerido: clave" }
```

Con `replyType` distinto de `json`, la respuesta sale cruda, sin ese envoltorio.

### Comportamientos del original que se mantienen

Son parte del contrato y no se van a "corregir":

| Situación | Respuesta |
|---|---|
| Falta un parámetro requerido | **HTTP 200** con `status: error`. |
| `w` no existe | `"Module not found"` con `status: ok`. |
| `r` no existe | `"Function not found"` con `status: ok`. |
| Sesión inválida en una acción protegida | HTTP **403** `Acceso denegado`. |
| `firmar` con un PIN incorrecto | HTTP 200 con el **cuerpo vacío**. |
| Login | Cierra todas las sesiones anteriores del usuario. |

| Código | HTTP | Texto |
|---|---|---|
| `-300` | 400 | Usuario no válido |
| `-301` | 401 | Información de acceso incorrecta |
| `-302` | 440 | Sesión no válida o expirada |
| `-303` | 403 | Acceso denegado |
| `-304` | 409 | El usuario ya existe |

## Acceso

| Nivel | Qué pide |
|---|---|
| abierto | Nada. |
| usuario | `iam` (nombre de usuario) + `sessionKey` de `users_log_me_in`, **desde la misma IP** del login. |
| empresa | `idMasterUser` + `sessionKey` de `companny_users_logMeIn`, desde la misma IP. |
| cerrado | Nadie: la acción existe solo por compatibilidad. |

> [!WARNING]
> Las acciones de facturación (`clave`, `genXML`, `firmarXML`, `token`, `send`, `consultar`…) son **abiertas**, como en el original. **No exponga `/api.php` a internet sin protegerlo**, por ejemplo con un proxy que restrinja por IP o pida autenticación.

## Flujo de emisión paso a paso

```
1. w=clave       &r=clave         → clave y consecutivo
2. w=genXML      &r=gen_xml_fe    → XML sin firmar (base64)
3. w=fileUploader&r=subir_certif  → sube el .p12, devuelve downloadCode   (una sola vez)
4. w=firmarXML   &r=firmar        → p12Url=<downloadCode>, pinP12, inXml=<base64>
5. w=token       &r=gettoken      → access_token de Hacienda
6. w=send        &r=json          → envío a recepción
7. w=consultar   &r=consultarCom  → estado
```

## Módulos y acciones

`*` = requerido.

### Facturación

| `w` | `r` | Acceso | Parámetros |
|---|---|---|---|
| `clave` | `clave` | abierto | `tipoDocumento*` (`FE`, `ND`, `NC`, `TE`, `CCE`, `CPCE`, `RCE`, `FEC`, `FEE`), `tipoCedula*`, `cedula*`, `codigoPais`, `consecutivo*`, `situacion*` (`normal`/`contingencia`/`sininternet`), `terminal`, `sucursal`, `codigoSeguridad*` |
| `genXML` | `gen_xml_fe`, `gen_xml_te`, `gen_xml_nc`, `gen_xml_nd`, `gen_xml_fec`, `gen_xml_fee`, `gen_xml_mr` | abierto | Ver [[Referencia de parámetros]]. |
| `firmarXML` | `firmar` | abierto | `p12Url*` (el **downloadCode** del certificado), `pinP12*`, `inXml` (XML en base64) |
| `token` | `gettoken` | abierto | `grant_type*` (`password`), `client_id*` (`api-stag`/`api-prod`), `username*`, `password*`, `client_secret` |
| `token` | `refresh` | abierto | `grant_type*` (`refresh_token`), `client_id*`, `refresh_token*`, `client_secret` |
| `send` | `json` | abierto | `token*`, `clave*`, `fecha*`, `emi_tipoIdentificacion*`, `emi_numeroIdentificacion*`, `comprobanteXml*`, `client_id*`, `recp_tipoIdentificacion`, `recp_numeroIdentificacion`, `callbackUrl` |
| `send` | `sendTE` | abierto | Igual que `json`, sin receptor. |
| `send` | `sendMensaje` | abierto | Igual que `json` + `recp_*` obligatorios + `consecutivoReceptor*` |
| `consultar` | `consultarCom` | abierto | `clave*`, `token*`, `client_id*` |
| `callback` | `callback` | abierto | Recibe el aviso de Hacienda y **solo lo anota en el log**. |
| `makeJson` | `makeJson` | abierto | Arma el JSON de recepción sin enviarlo. |
| `check` | `checkxml` | abierto | `tipoDocumento*` |
| `crlibreall` | `FE`, `NC`, `ND`, `gen_xml_nc` | abierto | Rutas "todo en uno" del original. **No hacen nada**: validan los parámetros y responden `null`, igual que el original, que nunca las implementó. Use la API REST. |

### Usuarios y archivos

| `w` | `r` | Acceso | Parámetros |
|---|---|---|---|
| `users` | `users_register` | abierto | `fullName*`, `userName*`, `email*`, `about*`, `country*`, `pwd*` |
| `users` | `users_log_me_in` | abierto | `iam` (usuario o correo), `pwd*` → `sessionKey` |
| `users` | `users_log_me_out`, `users_get_my_details`, `users_update_profile`, `users_confirm_session_vilidity` | usuario | |
| `users` | `users_recover_pwd` | abierto | `userName*` |
| `users` | `login_auto` | abierto | `idUser*`, `token*` |
| `fileUploader` | `subir_certif`, `subir_xml` | usuario | Archivo en `multipart`. |
| `files` | `filesGetUrl` | abierto | `downloadCode*` |
| `XmlToBase64` | `encode` | abierto | `downloadCode*` |
| `sendMail` | `sendmail` | abierto | `xmlEnvia*`, `facturaPDF*`, `xmlHacienda*`, `clave*` |
| `crypto` | `makeKey` | abierto | |

### Facturador (empresa, sucursales, catálogos)

| `r` | Acceso | Parámetros |
|---|---|---|
| `info` | abierto | |
| `companny_users_logMeIn` | abierto | `idMasterUser*`, `userName*`, `pwd*` |
| `get_all_privinces`, `get_type_of_id` | abierto | |
| `get_cantons` · `get_district` · `get_neighborhood` | abierto | `idProvince*` · `+ idCanton*` · `+ idDistrito*` |
| `getSucursales`, `getTerminales`, `get_companny_information_admin`, `getCompannyLocationInformation` | usuario | |
| `get_active_receiver`, `get_receiver_by_id`, `get_vouchers`, `getProductByCode`, `get_inventory`, `company_get_env`, `get_companny_information`, `companny_users_getMyDetails`, `companny_getMyConsecutive`, `get_tipo_impuesto`, `getUnid`, `users_log_me_out` | empresa | `idMasterUser*` y los propios de cada acción |

Con `w=facturador`. Los nombres con errores de ortografía (`privinces`, `companny`, `vilidity`) son los del original y se mantienen por compatibilidad.

### Otros

`w=version&r=version` (versión), `w=geoloc&r=geoloc_get_by_ip` (`ip*`), `w=ejemplo` (rutas de ejemplo) y `w=makeQR`.
