## Flujo

1. Cree una rama desde `v4.4`: `fix/...`, `feat/...`, `docs/...`.
2. Haga el cambio **con su test**. Si toca el generador de XML, el test valida contra el XSD. Ver [[Pruebas]].
3. `./vendor/bin/pest`: la suite completa tiene que pasar.
4. Abra un pull request hacia `v4.4`. GitHub Actions corre la suite con PHP 8.4 y 8.5.

## Convenciones

- **Commits en español** con [Conventional Commits](https://www.conventionalcommits.org/es/): `fix(xml): ...`, `feat(api): ...`, `docs: ...`.
- El código nuevo sigue las convenciones de Laravel. `genxml_functions.php` y `app/Legacy/` son la excepción: **se tocan lo mínimo**, porque son contrato con los clientes del API original.
- **No edite a mano** `app/Legacy/Modules/data/*.php`: son tablas extraídas automáticamente del original.
- Un cambio que altere una respuesta de `/api.php` rompe la paridad. Si es intencional, explíquelo en el PR y actualice el fixture.

## Reportar un rechazo de Hacienda

Abra un issue con:

- El tipo de comprobante y el ambiente.
- El código y el texto del error, tal como vienen en el `DetalleMensaje` del `respuesta-xml`.
- El XML **sin firmar** (campo `xml` de la respuesta), sin datos personales.
- Si puede, el resultado de validarlo contra el XSD. Ver [[Solución de problemas]].

## Esta wiki

Si cambia el comportamiento del API, actualice la página que lo describe en el mismo PR, o abra un issue para hacerlo. Si corrige algo de [[Limitaciones conocidas]], sáquelo de esa página.

## Origen del proyecto

Esta es una migración del [API_Hacienda de CRLibre](https://github.com/CRLibre/API_Hacienda), proyecto de la comunidad [CRLibre](https://crlibre.org). La documentación general sobre la factura electrónica en Costa Rica está en [fe-hacienda-cr-docs](https://github.com/CRLibre/fe-hacienda-cr-docs).
