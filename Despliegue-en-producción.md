El `docker-compose.yml` del repositorio es **para desarrollo**: usa `php artisan serve` y credenciales de prueba. Para producción hay dos caminos: la **imagen Docker** del repositorio o un servidor web con PHP-FPM con la **raíz web en `public/`**.

## Con Docker (recomendado)

El repositorio trae `Dockerfile` (FrankenPHP, PHP ≥ 8.4.27, usuario sin privilegios), `docker-compose.prod.yml` (app en `127.0.0.1:8888` con healthcheck, MariaDB sin puerto publicado, volúmenes `app-storage` y `mysql-data`) y `.env.production.example`.

```bash
cp .env.production.example .env      # complete APP_KEY, contraseñas de la base, etc.
docker compose pull                  # con API_IMAGE definido; si no, docker compose build
docker compose up -d
docker compose exec app php artisan migrate --force
docker compose exec app php artisan db:seed --class=CatalogSeeder --force
```

Cada push a `v4.4` y cada tag `vX.Y.Z` publica la imagen en GHCR (`.github/workflows/docker-publish.yml`): `ghcr.io/boltbitcr/api_hacienda_laravel:v4.4`, `:sha-<7>` y `:X.Y.Z`. Fije `API_IMAGE` en el `.env` a una etiqueta `sha-` o a un digest para que `docker compose pull` traiga exactamente esa versión; sin `API_IMAGE`, `docker compose build` construye localmente. Las migraciones no corren solas: lánzelas después de cada actualización.

Variables recomendadas en una instalación privada (un solo emisor, red interna): `LEGACY_API_ENABLED=false`, `SCRAMBLE_ENABLED=false`, `CORS_ALLOWED_ORIGINS=` (vacío), `AUTH_REGISTRATION_ENABLED=false` tras crear la cuenta, `SANCTUM_EXPIRATION=1440`, `HACIENDA_XSD_BEFORE_SEND=true`, `TELEMETRY_ENABLED=false`, `CACHE_STORE=file`. Respalde la `APP_KEY` y el volumen `app-storage` (certificados cifrados y XML).

## Sin Docker

## Lista de verificación

### Entorno

- [ ] PHP 8.4 o superior, con `mbstring`, `xml`, `dom`, `curl`, `gd`, `openssl` y `pdo_mysql`.
- [ ] `APP_ENV=production`, `APP_DEBUG=false`.
- [ ] `APP_KEY` generada **una sola vez** y respaldada. Si se pierde o cambia, **se pierden todas las credenciales ATV guardadas**, porque van cifradas con ella.
- [ ] `APP_TIMEZONE` sin tocar (`America/Costa_Rica`).
- [ ] MySQL o MariaDB con un usuario propio y una contraseña fuerte. No use las credenciales del compose.

### Base de datos

- [ ] `php artisan migrate --force`
- [ ] `php artisan db:seed --class=CatalogSeeder --force`
- [ ] Revisión rápida: `GET /api/v1/geo/provinces` tiene que devolver 7 provincias.

> [!WARNING]
> Si alguna vez recrea la base de datos, **vuelva a correr el `CatalogSeeder`**. Las migraciones solas dejan el API funcionando pero inútil para facturar, y no muestran ningún error. Ver [[Instalación]].

### Seguridad

- [ ] `SCRAMBLE_ENABLED=false`: no publique la documentación interactiva.
- [ ] `CORS_ALLOWED_ORIGINS` con los orígenes reales, no `*`.
- [ ] `HACIENDA_VERIFY_SSL=true`.
- [ ] **`/api.php` protegido o bloqueado.** Sus acciones de facturación no piden autenticación. Si no tiene clientes legacy, bloquee la ruta en el servidor web. Ver [[API legacy]].
- [ ] El puerto de la base de datos no está expuesto a internet.

### Archivos

- [ ] `storage/` en almacenamiento **persistente y respaldado**. Ahí viven los certificados `.p12` de las empresas (cifrados con la `APP_KEY`), en `storage/app/legacy-files/`.
- [ ] El usuario del servidor web puede escribir en `storage/` y `bootstrap/cache/`.

### Optimización

```bash
composer install --no-dev --optimize-autoloader
php artisan config:cache
php artisan route:cache
```

Después de cambiar el `.env`, vuelva a correr `php artisan config:cache`.

## Actualizar

```bash
git pull --ff-only
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache && php artisan route:cache
```

Después reinicie PHP-FPM (o el proceso que sirva la app) para que no quede código viejo en el OPcache.

Para comprobar que la versión desplegada es la esperada, busque en el servidor algo propio del cambio. Por ejemplo, después del arreglo de la tarifa 0, esto debe dar `0`:

```bash
grep -cF '_ne74($i->tarifa)' app/Services/Xml/Legacy/genxml_functions.php
```

## Ambiente de pruebas de Hacienda

Para emitir en el sandbox, cada empresa necesita credenciales ATV **de pruebas** y su llave criptográfica de pruebas. Son distintas de las de producción y se generan aparte en el portal ATV. Los comprobantes del sandbox no tienen validez fiscal.
