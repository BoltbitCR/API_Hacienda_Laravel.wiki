La API REST usa **tokens de Laravel Sanctum**. Cada petición autenticada lleva este header:

```
Authorization: Bearer <token>
Accept: application/json
```

## Cuentas y empresas

- La **cuenta master** es el dueño. Al registrarse se crea una **empresa** (el emisor) asociada a esa cuenta.
- Los **sub-usuarios** pertenecen a una empresa y entran con el id de esa empresa.

Las dos clases de usuario actúan siempre sobre **su** empresa. Ningún endpoint recibe el id de la empresa: se deduce del token.

| Tipo de token | Ability | Se obtiene con |
|---|---|---|
| Master | `master` | `POST /api/v1/auth/register` o `POST /api/v1/auth/login` |
| Sub-usuario | `company` | `POST /api/v1/auth/company/login` |

## Registro

`POST /api/v1/auth/register`

> Se puede apagar con `AUTH_REGISTRATION_ENABLED=false` (responde `403`). Recomendado en una instalación privada, una vez creada la cuenta.

```json
{
  "full_name": "Ana Rodríguez",
  "username": "arodriguez",
  "email": "ana@ejemplo.cr",
  "password": "una-clave-segura",
  "company_name": "Comercial Ejemplo S.A.",
  "device_name": "mi-sistema"
}
```

| Campo | Requerido | Notas |
|---|---|---|
| `full_name` | sí | máx. 255 |
| `username` | sí | único, máx. 100 |
| `email` | sí | único, máx. 100 |
| `password` | sí | mín. 8 |
| `company_name` | no | Nombre de la empresa. Sin él se usa `full_name`. |
| `device_name` | no | Nombre del token (default `api`). |

Respuesta `201`. El registro ya deja la sesión iniciada:

```json
{
  "token": "1|AbCd...",
  "token_type": "Bearer",
  "principal": "master",
  "user": { "id": 1, "user_name": "arodriguez", "email": "ana@ejemplo.cr", "company_id": 1 }
}
```

## Login

`POST /api/v1/auth/login`: `username` (sirve el usuario o el correo), `password` y, opcional, `device_name`. Devuelve lo mismo que el registro, con status `200`.

`POST /api/v1/auth/company/login`: `company_id`, `username`, `password` y, opcional, `device_name`. Devuelve `"principal": "company"`.

Con credenciales incorrectas responde `422` con `{"errors": {"username": ["Credenciales inválidas."]}}`.

Las contraseñas que vienen del API original (MD5) siguen sirviendo. Al primer login correcto se vuelven a guardar con bcrypt, sin que el usuario tenga que hacer nada.

## Otros endpoints

| Endpoint | Qué hace |
|---|---|
| `GET /api/v1/auth/me` | Devuelve `principal`, `id`, `user_name`, `email`, `company_id` y `abilities` del token. |
| `POST /api/v1/auth/logout` | Revoca el token actual. |

Los tokens no expiran salvo que se configure `SANCTUM_EXPIRATION` (minutos). Ver [[Configuración]].

## Límites de peticiones

| Rutas | Límite |
|---|---|
| `auth/register`, `auth/login`, `auth/company/login` | 10 por minuto |
| `POST documents`, `POST documents/validate`, `GET hacienda/status` | 60 por minuto |
| `GET hacienda/comprobantes` | 10 por minuto |

Al pasarse, el API responde `429 Too Many Requests`.

## Endpoints públicos

Los catálogos no piden token. Ver [Recursos de la empresa](Recursos-de-la-empresa#catálogos).

## Capa legacy

`/api.php` mantiene el esquema de sesiones del API original (`iam` + `sessionKey`, ligada a la IP). Ver [[API legacy]].
