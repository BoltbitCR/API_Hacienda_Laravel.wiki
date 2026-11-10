Para ver el motivo exacto de un rechazo, decodifique el `respuesta-xml` de la consulta de estado. Ver [Consulta de estado](Consulta-de-estado#cómo-leer-un-rechazo).

## Rechazos de Hacienda

| Error | Causa | Solución |
|---|---|---|
| **-45** «el campo de Tarifa es obligatorio para el Codigo de Impuesto 01» y **-505** «para el código de tarifa '10' la tarifa debe ser 0», juntos | La línea tiene tarifa 0 y el XML salió **sin** el nodo `<Tarifa>`. Las versiones anteriores del generador omitían el 0. | Actualice el API a la versión vigente de `v4.4` y vuelva a emitir. |
| La tarifa de la línea no coincide con el CABYS | Hacienda compara la tarifa con la que el catálogo CABYS asigna a ese código. | Use la tarifa del CABYS. Ver [[Impuestos y tarifas]]. |
| **-60** «El contribuyente que firma la factura electrónica no es el receptor» | Una `FEC` con la empresa como emisor. En la FEC quien firma es el **receptor**. Las versiones del API anteriores a esta corrección armaban la FEC con los papeles al revés. | Actualice el API y mande al proveedor en `emisor_*`, sin `receptor_*`. Ver [Factura electrónica de compra](Emisión-de-comprobantes#factura-electrónica-de-compra-fec). |
| **-37** en una `FEC`: emisor no inscrito o su dirección no coincide | En la FEC el emisor es el **proveedor**: si es nacional tiene que estar inscrito y su ubicación tiene que ser la inscrita. | Use los datos inscritos del proveedor. Si no está inscrito, vea los tipos `05` y `06` en [Factura electrónica de compra](Emisión-de-comprobantes#factura-electrónica-de-compra-fec). |
| **-502** «Al utilizar el código 06 … debe estar seleccionado el código 13» | `FEC` a un no contribuyente (`06`) con otra condición de venta. | `condicion_venta` `13` «Ventas Bienes Usados No Contribuyentes». |
| **-37**, dirección del emisor | La ubicación del XML no coincide con la que está inscrita en Hacienda. | Corrija la dirección en el portal ATV o en `PUT /company` para que sean iguales. |
| Falta la ubicación del emisor | Faltan provincia, cantón, distrito u otras señas, o **los catálogos geográficos están vacíos** y nunca se pudo guardar la ubicación. | `GET /api/v1/geo/provinces` tiene que listar 7 provincias. Si responde `[]`, corra el `CatalogSeeder`. Ver [[Instalación]]. |
| **-110 / -111**, resumen | Un servicio quedó sumado en un total de mercancías, o al revés. | Clasifique cada línea por el primer dígito del CABYS: 0–4 bienes, 5–9 servicios. |
| La fecha de la clave no coincide con `FechaEmision` | La clave se arma con la hora de Costa Rica del servidor. Si usted manda `fecha_emision` en UTC, cerca de la medianoche las fechas caen en días distintos. | Mande `fecha_emision` en hora de Costa Rica (`-06:00`) y no cambie `APP_TIMEZONE`. |
| El XML no valida: `Identificacion/Tipo` | Mandó el tipo de cédula como texto por la capa legacy (`fisico`, `juridico`), o un valor que no es `01`–`06`. La API REST convierte los nombres heredados; `genXML` legacy no. | Use el código numérico: `01`–`06` (`GET /catalogs/id-types`). |
| El XML no valida: `Receptor/Nombre` | Un `TE` sin cliente salió con un `<Receptor>` vacío. | Mande `omitir_receptor: "true"`. |
| El XML no valida: falta `BaseImponible` o `Impuesto` | Una línea exenta salió sin impuesto. | En v4.4 **todas** las líneas llevan `baseImponible` e `impuesto`. |

## Errores del API

| Síntoma | Causa | Solución |
|---|---|---|
| `422` «La empresa no tiene credenciales para el ambiente 'prod'» | No hay credenciales ATV para ese ambiente. | `PUT /company/credentials` con `environment: prod`. |
| `422` «No se encontró el certificado .p12 de la empresa» | La credencial no tiene un `.p12` asociado, o el archivo ya no está en el disco. | Vuelva a subirlo con `POST /company/certificate`. En producción, `storage/` tiene que ser persistente. |
| `422` «Error firmando el comprobante» | PIN incorrecto, o el archivo no es un `.p12` válido. | Revise el PIN. |
| `422` «No se pudo obtener el token de Hacienda» | El usuario o la contraseña ATV no son correctos, o son de otro ambiente. | Las credenciales de pruebas y de producción son **distintas**. |
| Se perdieron las credenciales guardadas | Cambió la `APP_KEY`. | Vuelva a registrar las credenciales y no cambie la `APP_KEY`. |
| `envio.Status: 400` en la respuesta de emisión | Hacienda rechazó el comprobante en la recepción. | El motivo viene en el header `X-Error-Cause`, dentro de `envio.text`. |
| El estado se queda en `procesando` | Normal: Hacienda todavía no lo resuelve. El sandbox tarda más. | Vuelva a consultar más tarde. |
| `database.sqlite does not exist` en Docker | `php artisan serve` no hereda las variables del contenedor. | Ponga `DB_CONNECTION` y las demás `DB_*` en el `.env`. Ver [[Instalación]]. |
| Los selects de provincia salen vacíos | Se migró sin sembrar los catálogos. | `php artisan db:seed --class=CatalogSeeder --force` |

## Validar el XML contra los esquemas oficiales

Antes de culpar a Hacienda, valide el XML. Use el campo `xml` de la respuesta, que es la versión sin firmar:

```php
$dom = new DOMDocument;
$dom->loadXML(base64_decode($respuesta['xml']));
libxml_use_internal_errors(true);
$ok = $dom->schemaValidate('legacy/www/xsd/FacturaElectronica_V4.4-noSign.xsd');
foreach (libxml_get_errors() as $e) echo trim($e->message), " (línea {$e->line})\n";
```

Use los XSD de **`legacy/www/xsd/`**, que funcionan tal cual: ahí está la versión sin firma para validar antes de firmar (`FacturaElectronica_V4.4-noSign.xsd`) y la versión firmada de cada tipo (`TiqueteElectronico_V4.4.xsd`, `NotaCreditoElectronica_V4.4.xsd`…).

Los de `resources/xsd/v4.4/` importan `../../xmldsig-core-schema.xsd`, que desde ahí apunta a `resources/` y no a `resources/xsd/`, donde está el archivo. Por eso `schemaValidate` no carga la firma. Ver [[Limitaciones conocidas]].
