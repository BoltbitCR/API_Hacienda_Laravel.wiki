Requisitos: **PHP 8.4** o superior (el `composer.lock` no instala en 8.2 ni 8.3), Composer 2 y una base de datos MySQL/MariaDB. Para desarrollo también sirve SQLite.

Extensiones de PHP necesarias: `mbstring`, `xml`, `dom`, `curl`, `gd`, `openssl` y el driver de la base de datos (`pdo_mysql` o `sqlite3`).

## Opción A: Docker (desarrollo)

El `docker-compose.yml` levanta tres servicios:

| Servicio | Imagen | Qué hace |
|---|---|---|
| `deps` | `composer:2` | Corre `composer install` antes de arrancar la app. Si `vendor/` ya está al día, no hace nada. |
| `app` | `php:8.4-cli` | Sirve el API con `php artisan serve`, publicado en **`127.0.0.1:8888`**. |
| `mysql` | `mariadb:11` | Base de datos, publicada en `127.0.0.1:3307`. Usuario y clave: `hacienda` / `hacienda`. |

```bash
git clone https://github.com/BoltbitCR/API_Hacienda_Laravel.git
cd API_Hacienda_Laravel
cp .env.example .env
```

> [!IMPORTANT]
> **Ponga la conexión a la base de datos en el `.env`, no solo en el compose.** `php artisan serve` levanta un proceso hijo que no hereda las variables de entorno del contenedor. Si el `.env` se queda con `DB_CONNECTION=sqlite`, la app busca un `database.sqlite` que no existe.

```dotenv
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=api_hacienda
DB_USERNAME=hacienda
DB_PASSWORD=hacienda
```

```bash
docker compose up -d
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
```

El API queda en `http://127.0.0.1:8888`. Para comprobarlo:

```bash
curl -s http://127.0.0.1:8888/api/v1/geo/provinces
```

Debe listar las 7 provincias.

## Opción B: local, sin Docker

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite      # si usa SQLite (el default del .env.example)
php artisan migrate --seed
php artisan serve                   # http://localhost:8000
```

## Los catálogos son obligatorios

`php artisan migrate --seed` corre el `CatalogSeeder`, que llena seis catálogos: `codificacion_mh` (provincias, cantones, distritos y barrios), `tipo_cedula`, `tipo_impuestos`, `medio_pago`, `tipo_situacion` y `unidad_medida`.

> [!WARNING]
> **Si migra sin `--seed`, el API arranca sin error pero no sirve para facturar.** Los endpoints de catálogos responden `200 []`, y el emisor no puede guardar su ubicación. Sin `Ubicacion`, Hacienda rechaza el comprobante. Si le pasa, corra:
>
> ```bash
> php artisan db:seed --class=CatalogSeeder --force
> ```
>
> El seeder salta las tablas que ya tienen datos, así que se puede correr varias veces sin peligro.

## Siguiente paso

[[Configuración]] y después [[Autenticación]].
