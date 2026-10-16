Diagramas en **SVG** (vectoriales, no se pixelan al hacer zoom). Haga clic en una imagen para abrirla a tamaño completo. Si su visor no muestra SVG, cada diagrama tiene su versión PNG.

## Arquitectura y stack

[![Diagrama de arquitectura del API Hacienda](diagramas/arquitectura.svg)](diagramas/arquitectura.svg)

Qué muestra:

- **Clientes:** integraciones nuevas por la [[API REST v1|Emisión de comprobantes]] y clientes del API original por la [[capa legacy|API legacy]].
- **Contenedor `app`** (PHP 8.4 + Laravel 12): las tres entradas (`/api/v1`, `/api.php`, `/docs/api`) comparten los mismos servicios de dominio, así que el XML sale idéntico por cualquiera de las dos vías.
- **Servicios de apoyo en Docker Compose:** MariaDB, `composer` para `vendor/` y el almacenamiento de los certificados `.p12`.
- **Ministerio de Hacienda:** el IDP que entrega el token y la API de Recepción, que recibe los comprobantes y responde la consulta de estado.
- **Integración continua** en GitHub Actions. El detalle está en [[Arquitectura]].

<sub>[Versión PNG](diagramas/arquitectura.png)</sub>

## Proceso de facturación electrónica

[![Flujo de emisión de un comprobante](diagramas/flujo-facturacion.svg)](diagramas/flujo-facturacion.svg)

Qué muestra:

- **⓪ Configuración inicial,** una vez por empresa y ambiente: cuenta, datos del emisor, credenciales ATV y certificado. Ver [[Recursos de la empresa]].
- **① a ⑩ Emisión** con `POST /api/v1/documents`: validación, consecutivo, clave, XML v4.4, firma XAdES-EPES, token, envío y registro. Ver [[Emisión de comprobantes]].
- **⑪ y ⑫ Consulta de estado,** mientras Hacienda valida en segundo plano. Ver [[Consulta de estado]].
- **Referencia:** la anatomía de la clave de 50 dígitos, los tipos de comprobante, la firma y los rechazos más comunes. Ver [[Solución de problemas]].

<sub>[Versión PNG](diagramas/flujo-facturacion.png)</sub>

## Editar los diagramas

Se hicieron en [Excalidraw](https://excalidraw.com). Para cambiarlos, exporte de nuevo en SVG y PNG con el mismo nombre y reemplace los archivos de la carpeta `diagramas/` de esta wiki. Si cambia el flujo de emisión o la arquitectura, actualice también el diagrama.
