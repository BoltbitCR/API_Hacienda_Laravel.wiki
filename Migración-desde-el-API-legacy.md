Si ya tiene una instalación del API original de CRLibre, estos comandos pasan sus datos al esquema nuevo. No hace falta registrar todo de nuevo.

## Antes de empezar

1. Respalde la base de datos legacy.
2. En el `.env` nuevo, configure la conexión a la base vieja (`LEGACY_DB_*`) y **`LEGACY_CRYPTO_KEY`** con el `cryptoKey` del `.env` viejo. Sin esa clave no se pueden descifrar las credenciales ATV guardadas. Ver [[Configuración]].
3. Corra `php artisan migrate --seed` en la base nueva.
4. Si sus clientes van a seguir llamando a `/api.php`, active **`LEGACY_API_ENABLED=true`**: viene apagado. Ver [[API legacy]].

## Migrar

```bash
php artisan legacy:migrate-data --dry-run      # solo muestra lo que haría
php artisan legacy:migrate-data                # migra todo
php artisan legacy:migrate-data --company=12   # solo una empresa (idUser del legacy)
```

| Opción | Default | Uso |
|---|---|---|
| `--legacy-connection` | `legacy` | Conexión de origen. |
| `--company` | (todas) | Migrar una sola empresa. |
| `--chunk` | `500` | Tamaño de lote. |
| `--dry-run` | | No escribe nada. |

Qué se migra:

- **Usuarios.** Las contraseñas MD5 siguen sirviendo y se pasan a bcrypt en el primer login.
- **Sesiones legacy** vigentes.
- **Registros de archivos** (`files` → `stored_files`).
- **Por cada empresa** (se buscan las tablas `<id>_master_*` del original): configuración, credenciales ATV (se descifran con `LEGACY_CRYPTO_KEY` y se vuelven a cifrar con la `APP_KEY`), sub-usuarios, sucursales, terminales, consecutivos, receptores y comprobantes. **El inventario (productos) no se migra.**

> [!IMPORTANT]
> **El comando migra los registros, no los archivos.** Copie a mano los certificados y XML de `api/files/` del servidor viejo a `storage/app/legacy-files/` del nuevo, respetando la estructura `<idUser>/<tipo>/<archivo>`.

## Verificar

```bash
php artisan legacy:verify-migration
```

Compara la cantidad de registros entre el origen y el destino, e intenta descifrar cada credencial migrada. Termina con `Verificación OK.` o con la lista de diferencias.

## Después de migrar

Los clientes pueden seguir usando `/api.php` sin cambios. Ver [[API legacy]]. Cuando puedan, conviene pasarlos a la [[API REST v1|Emisión de comprobantes]].
