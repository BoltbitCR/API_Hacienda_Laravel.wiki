> Versión visual: [[Diagramas]].

```
                 ┌──────────────────────────┐      ┌──────────────────────────┐
  Clientes  ───► │  API REST v1  /api/v1/*  │      │  Legacy  /api.php?w=&r=  │ ◄─── Clientes del
  nuevos         │  routes/api.php          │      │  routes/legacy.php       │      API original
                 │  Http/Controllers/Api/V1 │      │  app/Legacy/*            │
                 └────────────┬─────────────┘      └────────────┬─────────────┘
                              │                                 │
                              ▼                                 ▼
                 ┌──────────────────────────────────────────────────────────────┐
                 │                         app/Services                         │
                 │  Emission  Clave  Xml/Legacy  Signature  Hacienda  Xsd  Files │
                 └──────────────────────────────────────────────────────────────┘
                              │                                 │
                              ▼                                 ▼
                     Base de datos (Eloquent)        Hacienda: IDP (token) + recepción
```

**Las dos entradas usan los mismos servicios.** Con los mismos datos, el XML que sale de la API REST es idéntico byte a byte al que sale de la capa legacy.

## Carpetas

| Ruta | Qué contiene |
|---|---|
| `app/Http/Controllers/Api/V1/` | Controladores REST: `Auth`, `Company`, `Credential`, `Branch`, `Receiver`, `Product`, `Document`, `Geo`. |
| `app/Http/Requests/Api/V1/` | Validación de las peticiones REST. `EmitDocumentRequest` arma los parámetros del generador. |
| `app/Http/Support/ActingCompany.php` | Deduce la empresa a partir del usuario del token (master o sub-usuario). |
| `app/Legacy/` | Réplica del framework del API original: `LegacyDispatcher` (resuelve `w`/`r`), `LegacyParams` (lee query, formulario o JSON), `LegacyResponse` (envoltorio `{status, resp}` y códigos de error), `LegacyRoute` (niveles de acceso). |
| `app/Legacy/Modules/` | Un módulo por cada `w`. Se registran en `LegacyServiceProvider::MODULES`. |
| `app/Legacy/Modules/data/` | Tablas de parámetros de `genXML`, `crlibreall` y `facturador`, **extraídas automáticamente del original. No se editan a mano.** |
| `app/Services/Emission/DocumentEmissionService.php` | Orquesta la emisión: consecutivo → clave → XML → firma → token → envío → registro en la BD. |
| `app/Services/Clave/ClaveService.php` | Arma la clave de 50 dígitos y el consecutivo de 20. |
| `app/Services/Xml/Legacy/genxml_functions.php` | **Los generadores de XML v4.4** (`genXMLFe`, `genXMLTE`, `genXMLNC`, `genXMLND`, `genXMLFec`, `genXMLFee`, `genXMLMr`), traídos casi sin cambios del original. |
| `app/Services/Xml/Legacy/runtime.php` | Funciones de apoyo de los generadores (`params_get`, `_ne74`, `_eq74`…), que reproducen cómo comparaba valores PHP 7.4. |
| `app/Services/Signature/XadesSignerService.php` | Firma XAdES-EPES (RSA-SHA256) con el `.p12`. |
| `app/Services/Hacienda/` | `TokenService` (IDP), `ReceptionClient` (envío), `StatusClient` (consulta) y `HaciendaEnvironment` (URLs y SSL de cada ambiente). |
| `app/Services/Xsd/XsdValidatorService.php` | Validación contra los XSD. Ver [[Limitaciones conocidas]]. |
| `app/Services/Files/FileStorageService.php` | Guarda los archivos subidos en `storage/app/legacy-files/<usuario>/<tipo>/` y los busca por `downloadCode`. |
| `packages/crlibre/xades-xmlseclibs/` | Fork de xmlseclibs con XAdES-EPES, como paquete interno de Composer. Trae la política de firma v4.4. |
| `config/hacienda.php` | Endpoints de Hacienda y parámetros de compatibilidad. Ver [[Configuración]]. |
| `legacy/` | El código PHP original, guardado **para siempre** como referencia y golden master. La app no lo usa. |

## Modelo de datos

| Tabla | Para qué |
|---|---|
| `users` | Cuentas master. |
| `companies` | Empresas emisoras. Por convención de la migración, `companies.id` es igual al `users.id` del dueño. |
| `hacienda_credentials` | Usuario y contraseña ATV, `.p12` y PIN, **uno por empresa y ambiente**. La contraseña y el PIN van cifrados. |
| `company_users`, `company_user_sessions`, `company_roles`, `company_permissions` | Sub-usuarios y sus sesiones legacy. |
| `consecutives` | Contador por empresa × ambiente × tipo de comprobante. |
| `documents` | Comprobantes emitidos: clave, consecutivo, tipo, estado, XML firmado y ambiente. |
| `branches`, `terminals`, `receivers`, `products` | Sucursales, terminales, clientes e inventario. |
| `stored_files` | Archivos subidos (certificados, XML) con su `download_code`. |
| `legacy_sessions`, `activity_logs` | Sesiones y bitácora del esquema legacy. |
| `codificacion_mh`, `tipo_cedula`, `tipo_impuestos`, `medio_pago`, `tipo_situacion`, `unidad_medida` | Catálogos que llena el `CatalogSeeder`. |
| `personal_access_tokens` | Tokens de Sanctum. |

## Por qué el generador conserva el código viejo

Los generadores de XML se copiaron casi tal cual del original para que el XML de los clientes legacy no cambie ni un byte. Por eso `genxml_functions.php` no sigue el estilo del resto del proyecto, y sus comparaciones usan `_ne74()`/`_eq74()`, que reproducen la semántica de PHP 7.4.

**Cuidado con esa semántica:** `_ne74(0)` es `false`, o sea, trata el 0 como "vacío". Antes de usarla para decidir si un nodo se escribe, confirme que el 0 no es un valor válido para ese campo. Así nació el rechazo -45/-505 de las líneas con tarifa 0. Ver [[Impuestos y tarifas]].
