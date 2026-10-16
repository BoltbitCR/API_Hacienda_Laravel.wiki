```bash
./vendor/bin/pest            # suite completa
./vendor/bin/pest --ci       # lo mismo que corre GitHub Actions
./vendor/bin/pest --filter='tarifa 0'
```

Los tests usan SQLite en memoria (`phpunit.xml`), así que no hace falta una base de datos. Necesitan PHP 8.4 o superior.

## Suites

| Suite | Carpeta | Qué cubre |
|---|---|---|
| Unit | `tests/Unit` | Firma XAdES. |
| Feature | `tests/Feature` | API REST de punta a punta con Hacienda simulada (`Http::fake`): autenticación, CRUD, emisión y consulta por clave. También los clientes de Hacienda, el cifrado legacy y el envío de correo. |
| Parity | `tests/Parity` | **Paridad golden-master**: el API debe responder igual que el original. |

## Paridad golden-master

`tests/Fixtures/golden/` tiene pares petición/respuesta **capturados del API original en ejecución**. `LegacyParityTest` repite cada petición contra `/api.php` y compara con lo que respondió el original. El nivel de exigencia lo fija el campo `compare` de cada fixture:

| `compare` | Qué compara |
|---|---|
| `exact` | Status y cuerpo, byte a byte. |
| `json-exact` | Status y JSON con el mismo contenido. |
| `signature` | Status y forma. Del XML firmado se revisa la estructura y la firma. |
| `shape` | Status y claves del JSON. Para respuestas con valores aleatorios (sesiones, códigos). |
| `status-only` | Solo el código HTTP. |

Para regenerar los fixtures hay que levantar el original con Docker. Los pasos están en [`legacy/golden/README.md`](https://github.com/BoltbitCR/API_Hacienda_Laravel/blob/v4.4/legacy/golden/README.md).

### Tests contra el sandbox de Hacienda

Algunos fixtures necesitan red hacia el sandbox de Hacienda. Normalmente se saltan, y solo corren así:

```bash
HACIENDA_LIVE_TESTS=1 ./vendor/bin/pest tests/Parity
```

## Validar contra los XSD en los tests

Cuando un cambio toca el generador de XML, el test debe validar el XML resultante contra el XSD oficial, no solo buscar texto. `DocumentEmissionTest` tiene el patrón:

```php
$dom = new DOMDocument;
$dom->loadXML(base64_decode($response->json('xml')));
libxml_use_internal_errors(true);
$valid = $dom->schemaValidate(base_path('legacy/www/xsd/FacturaElectronica_V4.4-noSign.xsd'));
```

Además, **confirme que el test nuevo falla sin el cambio**, para saber que de verdad cubre el bug.

## Integración continua

`.github/workflows/tests.yml` corre la suite con PHP **8.4 y 8.5** en cada push a `v4.4`, `dev` y `master`, y en cada pull request hacia esas ramas. No se prueba en 8.2 ni 8.3 porque el `composer.lock` no instala ahí.
