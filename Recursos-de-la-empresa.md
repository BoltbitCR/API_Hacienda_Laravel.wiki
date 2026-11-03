Antes de emitir, la empresa necesita tres cosas:

1. **Datos del emisor**: cédula, nombre, ubicación y correo.
2. **Credenciales ATV** del ambiente: el usuario y la contraseña que genera el portal ATV de Hacienda para el API.
3. **Certificado `.p12`** (la llave criptográfica de ATV) y su PIN.

Todas las rutas de esta página, salvo los catálogos, requieren token. Ver [[Autenticación]].

## Empresa

### `GET /api/v1/company`

Devuelve los datos de la empresa del token.

### `PUT /api/v1/company`

Todos los campos son opcionales; solo se cambian los que se envían.

| Campo | Notas |
|---|---|
| `nombre` | Nombre o razón social del emisor. |
| `nombre_comercial` | |
| `tipo_cedula` | **Código numérico del esquema v4.4**: `01` física, `02` jurídica, `03` DIMEX, `04` NITE (el esquema admite de `01` a `06`). Va tal cual en la clave y en `Emisor/Identificacion/Tipo`. |
| `cedula` | Dígitos; una cédula jurídica puede ser alfanumérica (`3101A00001`, con o sin guiones). |
| `proveedor_sistemas` | Cédula del **proveedor del sistema de facturación**, para el nodo `ProveedorSistemas`. Vacío = desarrollo propio: se usa la cédula de la empresa. |
| `email` | Correo del emisor. Tiene que ser válido, o el generador omite `CorreoElectronico`. |
| `tel_cod_pais`, `tel_numero` | Por ejemplo `506` y `22001100`. |
| `fax_cod_pais`, `fax_numero` | |
| `id_provincia`, `id_canton`, `id_distrito`, `id_barrio` | Códigos del catálogo geográfico. |
| `sennas` | Otras señas. |
| `tipo_cambio` | Default `1`. |
| `env` | Ambiente por defecto al emitir: `api-stag` o `api-prod`. |
| `situacion` | `normal`, `contingencia` o `sininternet`. Va en la clave, salvo que la emisión mande su propia `situacion`. |

> [!NOTE]
> La **ubicación del emisor** sale en el XML solo si están provincia, cantón, distrito y otras señas. El API normaliza los códigos al ancho que pide el esquema (provincia de 1 dígito, cantón y distrito de 2). En v4.4 el **barrio es texto**, así que el API pone el *nombre* del barrio según el catálogo, y lo omite si tiene menos de 5 caracteres. **La dirección tiene que coincidir con la inscrita en Hacienda.** Si no coincide, el comprobante se rechaza.

## Credenciales ATV

### `GET /api/v1/company/credentials`

Lista las credenciales por ambiente. Nunca devuelve la contraseña ni el PIN:

```json
[{ "environment": "stag", "username": "cpf-01-0123-0456@stag.comprobanteselectronicos.go.cr", "p12_download_code": "a1b2c3", "has_pin": true }]
```

### `PUT /api/v1/company/credentials`

| Campo | Requerido | Notas |
|---|---|---|
| `environment` | sí | `stag` o `prod` |
| `username` | sí | Usuario ATV del API. |
| `password` | sí | Contraseña ATV del API. |
| `p12_download_code` | no | Código de un certificado ya subido. |
| `pin` | no | PIN del certificado. |

Crea o reemplaza la credencial del ambiente y responde `201`. La contraseña y el PIN se guardan **cifrados** con la `APP_KEY`.

> [!CAUTION]
> Este endpoint reemplaza la credencial completa. Si no envía `p12_download_code` y `pin`, **se borran** los que estaban guardados. Para actualizar solo el certificado, use `POST /company/certificate`.

> [!WARNING]
> Como el cifrado usa la `APP_KEY`, **si cambia la `APP_KEY` se pierden todas las credenciales guardadas.**

### `POST /api/v1/company/certificate`

Formulario `multipart/form-data`:

| Campo | Requerido | Notas |
|---|---|---|
| `environment` | sí | `stag` o `prod` |
| `certificate` | sí | Archivo `.p12` o `.pfx`, de máx. 2 MB. |
| `pin` | no | PIN del certificado. |

Guarda el archivo y lo asocia a la credencial del ambiente; si la credencial no existe, la crea. Responde `201` con el mismo formato que `GET credentials`.

```bash
curl -X POST https://su-servidor/api/v1/company/certificate \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" \
  -F environment=stag -F pin=1234 -F certificate=@llave.p12
```

Los certificados se guardan en `storage/app/legacy-files/<usuario>/hacienda/`, **cifrados con la `APP_KEY`** (los subidos antes de esta versión siguen en claro y funcionan igual). **En producción, ese directorio tiene que estar en almacenamiento persistente**, y la `APP_KEY` respaldada: sin ella no se pueden leer ni el certificado ni el PIN.

## Sucursales y terminales

| Endpoint | Cuerpo |
|---|---|
| `GET /api/v1/branches` | |
| `POST /api/v1/branches` | `nombre_sucursal`, `sucursal` (código, ej. `001`) |
| `GET /api/v1/terminals` | |
| `POST /api/v1/terminals` | `nombre_terminal`, `terminal` (ej. `00001`), `branch_id` |

Son registros de referencia. Al emitir, la sucursal y la terminal se mandan como parámetros `sucursal` y `terminal`; el default es `001` / `00001`.

## Receptores (clientes)

`GET`, `POST /api/v1/receivers` · `GET`, `PUT`, `DELETE /api/v1/receivers/{id}`

| Campo | Requerido |
|---|---|
| `nombre_cliente` | sí (máx. 100) |
| `numero_cedula` | sí |
| `tipo_cedula` | sí |
| `telefono`, `nombre_comercial`, `correo_principal`, `copias_correo`, `numero_fax` | no |
| `id_provincia`, `id_canton`, `id_distrito`, `id_barrio`, `otras_senas` | no |

`DELETE` no borra el registro: lo desactiva.

> Al emitir, el API **no** lee los receptores guardados. Los datos del receptor se mandan en cada comprobante.

## Productos (inventario)

`GET`, `POST /api/v1/products` · `PUT`, `DELETE /api/v1/products/{id}`

| Campo | Requerido |
|---|---|
| `sucursal`, `nombre`, `unidad_medida`, `precio_venta`, `codigo_barras` | sí |
| `descripcion`, `id_impuesto`, `cantidad_impuesto`, `disponible` | no |

## Catálogos

Son públicos y no piden token.

| Endpoint | Devuelve |
|---|---|
| `GET /api/v1/geo/provinces` | Provincias. |
| `GET /api/v1/geo/provinces/{p}/cantons` | Cantones de la provincia. |
| `GET /api/v1/geo/provinces/{p}/cantons/{c}/districts` | Distritos. |
| `GET /api/v1/geo/provinces/{p}/cantons/{c}/districts/{d}/neighborhoods` | Barrios. |
| `GET /api/v1/catalogs/tax-types` | Tipos de impuesto. |
| `GET /api/v1/catalogs/measure-units` | Unidades de medida. |
| `GET /api/v1/catalogs/id-types` | Tipos de identificación del XML v4.4: `[{"codigo": "01", "descripcion": "Cédula Física"}, …]` del `01` al `06` (Física, Jurídica, DIMEX, NITE, Extranjero No Domiciliado, No Contribuyente). Ese `codigo` es el que va en `tipo_cedula` y `receptor_tipo_identif`. La capa legacy (`facturador/get_type_of_id`) sigue devolviendo los nombres del original. |

Si responden `[]`, faltó sembrar los catálogos. Ver [[Instalación]].
