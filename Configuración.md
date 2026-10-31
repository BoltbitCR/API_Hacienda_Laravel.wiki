Toda la configuración va en el `.env`. Esta página lista solo las variables propias del API. Las estándar de Laravel (`APP_*`, `DB_*`, `MAIL_*`, `CACHE_*`…) funcionan como en cualquier proyecto Laravel 12.

## Hacienda

Se definen en `config/hacienda.php`.

| Variable | Default | Uso |
|---|---|---|
| `HACIENDA_VERIFY_SSL` | `true` | Verifica el certificado TLS de Hacienda. Ponerlo en `false` solo como escape temporal; el API original lo traía apagado. |
| `HACIENDA_TIMEOUT` | `60` | Segundos de espera en las llamadas a Hacienda. |
| `HACIENDA_XSD_BEFORE_SEND` | `false` | Con `true`, el XML firmado se valida contra el XSD oficial v4.4 antes de enviarlo; si no cumple, la emisión responde `422` y el intento queda en `error`. `POST /documents/validate` está disponible siempre. |
| `HACIENDA_STAG_RECEPTION` | `https://api-sandbox.comprobanteselectronicos.go.cr/recepcion/v1/recepcion/` | Recepción del ambiente de pruebas. |
| `HACIENDA_STAG_IDP` | `https://idp.comprobanteselectronicos.go.cr/auth/realms/rut-stag/protocol/openid-connect/token` | Token del ambiente de pruebas. |
| `HACIENDA_STAG_COMPROBANTES` | `https://api-sandbox.comprobanteselectronicos.go.cr/recepcion/v1/comprobantes` | Lista de comprobantes del emisor en pruebas ([[Consulta de estado]]). |
| `HACIENDA_PROD_RECEPTION` | `https://api.comprobanteselectronicos.go.cr/recepcion/v1/recepcion/` | Recepción de producción. |
| `HACIENDA_PROD_IDP` | `https://idp.comprobanteselectronicos.go.cr/auth/realms/rut/protocol/openid-connect/token` | Token de producción. |
| `HACIENDA_PROD_COMPROBANTES` | `https://api.comprobanteselectronicos.go.cr/recepcion/v1/comprobantes` | Lista de comprobantes del emisor en producción. |
| `HACIENDA_ENV` | `stag` | **Hoy no se lee.** Ver [[Limitaciones conocidas]]. El ambiente sale de cada petición o de la empresa. |
| `HACIENDA_POLICY_URL` / `HACIENDA_POLICY_DIGEST` | | **Hoy no se leen.** La política de firma v4.4 viene fija en el paquete de firma. |

### Los dos ambientes

| Ambiente | En la API REST | En la capa legacy (`client_id`) | En la BD (`env`) |
|---|---|---|---|
| Pruebas (sandbox) | `stag` | `api-stag` | `api-stag` |
| Producción | `prod` | `api-prod` | `api-prod` |

Cada empresa guarda credenciales ATV y certificado **por ambiente**, y lleva consecutivos separados en cada uno.

## API REST v1

| Variable | Default | Uso |
|---|---|---|
| `SCRAMBLE_ENABLED` | `true` | Publica la documentación OpenAPI en `/docs/api`. **Recomendado `false` en producción.** |
| `API_VERSION` | `0.0.1` (en el `.env.example`: `1.0.0`) | Versión que muestra la documentación OpenAPI. |
| `CORS_ALLOWED_ORIGINS` | `*` | Orígenes permitidos, separados por coma. En producción, los reales o vacío (ninguno). |
| `SANCTUM_EXPIRATION` | (vacío) | Minutos de vida de los tokens de la API. Vacío = no expiran. Recomendado `1440` en una instalación privada. |
| `AUTH_REGISTRATION_ENABLED` | `true` | Con `false`, `POST /api/v1/auth/register` responde `403`. Apáguelo una vez creadas las cuentas. |
| `CACHE_STORE` | `database` | El token de Hacienda se guarda en la caché mientras está vigente (≤ 4,5 min). Con `file` o `redis` no pasa por la tabla `cache`. |

## Telemetría

| Variable | Default | Uso |
|---|---|---|
| `TELEMETRY_ENABLED` | `true` | Una vez al día envía un UUID aleatorio de la instalación, `API_VERSION` y la versión de PHP a `TELEMETRY_URL`, para contar instalaciones activas. Ningún dato de emisores ni comprobantes. `php artisan telemetry:status` muestra el envío exacto. |

## Compatibilidad con el API legacy

| Variable | Default | Uso |
|---|---|---|
| `LEGACY_API_ENABLED` | `false` | Enciende el endpoint `/api.php`. Apagado responde 404. Ver [[API legacy]]. |
| `LEGACY_CRYPTO_KEY` | (vacío) | Clave AES-256-CBC del API original (`cryptoKey` del `.env` viejo). Solo hace falta para validar sesiones existentes del legacy y para `legacy:migrate-data`. |
| `LEGACY_SESSION_LIFETIME` | `3600` | Vida de las sesiones legacy, en segundos. `-1` reproduce un bug del original: la sesión nunca valida. |
| `LEGACY_VERSION_FILE` | `<raíz>/VERSION` | Archivo que lee `w=version`. |
| `LEGACY_OPEN_ENDPOINTS` | `true` | **Hoy no se lee.** Ver [[Limitaciones conocidas]]. |
| `LEGACY_DB_HOST` / `_PORT` / `_DATABASE` / `_USERNAME` / `_PASSWORD` | `127.0.0.1` / `4407` / `testdb` / `testuser` / `testpassword` | Base de datos del API viejo. La usan solo los comandos de [[Migración desde el API legacy]]. |

## Zona horaria

`APP_TIMEZONE` tiene como default `America/Costa_Rica`. **No la cambie.** La fecha de la clave se toma de `fecha_emision` convertida a esa zona (y, si no se manda, de la hora actual en esa zona), así que la clave y `FechaEmision` siempre coinciden. Ver [[Solución de problemas]].
