# API Hacienda — Facturación Electrónica de Costa Rica

API para emitir comprobantes electrónicos ante el Ministerio de Hacienda de Costa Rica en el formato **v4.4**. Es una migración a **Laravel 12** del [API_Hacienda de CRLibre](https://github.com/CRLibre/API_Hacienda), **compatible con los clientes del API original**.

Esta wiki describe **cómo funciona el código actual**: qué expone, qué espera recibir y cómo se instala. Todo lo que dice está verificado contra el código de la rama `v4.4`.

## Dos formas de usar el API

| | **API REST v1** (recomendada) | **Capa legacy** (compatibilidad) |
|---|---|---|
| URL | `/api/v1/...` | `/api.php?w=<módulo>&r=<acción>` |
| Autenticación | Token Bearer (Laravel Sanctum) | `sessionKey` del API original, o ninguna |
| Emisión | **Una sola llamada**: clave → XML → firma → envío | Una llamada por paso (clave, genXML, firmar, token, send) |
| Para quién | Integraciones nuevas | Clientes que ya usaban el API de CRLibre |

## Empiece aquí

1. **[[Instalación]]**: levantar el API con Docker o en local.
2. **[[Configuración]]**: variables de entorno.
3. **[[Autenticación]]**: registrar la cuenta y obtener el token.
4. **[[Recursos de la empresa]]**: datos del emisor, credenciales ATV y certificado `.p12`.
5. **[[Emisión de comprobantes]]**: emitir la primera factura.

## Referencia

- **[[Referencia de parámetros]]**: todos los campos del documento y la estructura JSON de las líneas, impuestos, medios de pago y referencias.
- **[[Impuestos y tarifas]]**: códigos de tarifa del IVA y la regla de la tarifa 0.
- **[[Consulta de estado]]**: preguntarle a Hacienda por un comprobante.
- **[[API legacy]]**: módulos y acciones de `/api.php`.
- **[[Solución de problemas]]**: rechazos frecuentes de Hacienda y su causa.
- **[[Limitaciones conocidas]]**: lo que todavía no funciona o no hace lo que parece.

## Para quien desarrolla

- **[[Diagramas]]**: arquitectura y proceso de facturación, en SVG.
- **[[Arquitectura]]**: cómo está organizado el código.
- **[[Pruebas]]**: suite de tests, paridad golden-master y validación contra los XSD.
- **[[Migración desde el API legacy]]**: pasar los datos de una instalación vieja.
- **[[Despliegue en producción]]**: lista de verificación.
- **[[Contribuir]]**.

## Documentación interactiva

Cada instalación sirve la especificación OpenAPI generada automáticamente desde el código en **`/docs/api`** (JSON en `/docs/api.json`), salvo que se haya desactivado con `SCRAMBLE_ENABLED=false`.

## Licencia

[AGPL v3](https://github.com/BoltbitCR/API_Hacienda_Laravel/blob/v4.4/LICENSE). Si usted modifica el API y lo ofrece como servicio, debe publicar el código fuente de esas modificaciones.
