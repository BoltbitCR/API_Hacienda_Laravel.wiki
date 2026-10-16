El `docker-compose.yml` del repositorio es **para desarrollo**: usa `php artisan serve` y credenciales de prueba. En producción, use un servidor web con PHP-FPM (o equivalente) con la **raíz web en `public/`**.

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

- [ ] `storage/` en almacenamiento **persistente y respaldado**. Ahí viven los certificados `.p12` de las empresas, en `storage/app/legacy-files/`.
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
