## Códigos de tarifa del IVA (`codigoTarifa`)

| Código | Tarifa | Descripción |
|---|---|---|
| `01` | 0 % | Tarifa 0 % (art. 32, num. 1, RLIVA) |
| `02` | 1 % | Tarifa reducida 1 % |
| `03` | 2 % | Tarifa reducida 2 % |
| `04` | 4 % | Tarifa reducida 4 % |
| `05` | 0 % | Transitorio 0 % (solo notas de crédito y débito) |
| `06` | 4 % | Transitorio 4 % (solo notas de crédito y débito) |
| `07` | 8 % | Transitorio 8 % (solo notas de crédito y débito) |
| `08` | 13 % | Tarifa general 13 % |
| `09` | 0,5 % | Tarifa reducida 0,5 % |
| `10` | 0 % | Tarifa exenta (Ley 9635, art. 8) |
| `11` | 0 % | Tarifa 0 % sin derecho a crédito |

Fuente: nota 8.1 de los Anexos y Estructuras v4.4. Si Hacienda la actualiza, manda la versión vigente.

## Reglas que Hacienda revisa

**1. `Tarifa` va siempre, aunque valga 0.** En v4.4 el impuesto `01` (IVA) exige el nodo `Tarifa`. Si el comprobante lo trae sin `Tarifa`, Hacienda lo rechaza con estos dos mensajes a la vez:

```
-45  En la línea (1) el campo de Tarifa es obligatorio para el Codigo de Impuesto 01
-505 En la línea (1), para el código de tarifa '10' la tarifa debe ser 0
```

Desde la versión actual de `v4.4`, el generador escribe `<Tarifa>0</Tarifa>` cuando recibe `"tarifa": 0`. Antes lo omitía, porque trataba el 0 como un valor vacío. **Si ve estos dos errores juntos, actualice el API.**

**2. La tarifa tiene que coincidir con la del CABYS.** Hacienda cruza la tarifa de cada línea con la que el catálogo CABYS le asigna al código. Si el CABYS dice 1 % y la línea dice 13 %, se rechaza.

**3. El código de tarifa tiene que coincidir con la tarifa.** Por ejemplo, `codigoTarifa` `08` con `tarifa` 13, o `10` con `tarifa` 0.

**4. `BaseImponible` e `Impuesto` van en todas las líneas**, también en las exentas. Ahí van con tarifa 0 y su código.

## Una tarifa de 0 % no es siempre lo mismo

Hay tres códigos con tarifa 0 %, y **cada uno va a un total distinto del resumen**:

| Código | Total del resumen |
|---|---|
| `10` (exenta) | `total_serv_exentos` / `total_merc_exenta` → `total_exento` |
| `01` (0 % RLIVA) | `total_serv_no_sujeto` / `total_merc_no_sujeta` → `total_no_sujeto` |
| `11` (0 % sin crédito) | `total_serv_no_sujeto` / `total_merc_no_sujeta` → `total_no_sujeto` |

Si una línea con código `10` se suma en el total no sujeto, o al revés, el resumen no cuadra y Hacienda rechaza. Confirme en los Anexos vigentes a qué total va cada código.

## Servicio o mercancía

Los totales del resumen van separados en servicios (`total_serv_*`) y mercancías (`total_merc_*`). Hacienda deduce la clase de cada línea del **primer dígito del CABYS**: del `0` al `4` son bienes y del `5` al `9` son servicios. Si suma un servicio en un total de mercancías, o al revés, el comprobante se rechaza.

## El resumen tiene que cuadrar con las líneas

- `total_gravados` = `total_serv_gravados` + `total_merc_gravada` (y lo mismo para exento, exonerado y no sujeto).
- `total_ventas` = gravado + exento + exonerado + no sujeto.
- `total_ventas_neta` = `total_ventas` − `total_descuentos`.
- `totalDesgloseImpuesto` lleva una entrada por cada combinación de impuesto y código de tarifa que aparece en las líneas, **también las de 0**.
- `total_comprobante` = `total_ventas_neta` + `total_impuestos` + `totalOtrosCargos` − `totalIVADevuelto`.

El API **no recalcula nada**: escribe en el XML los montos que usted manda. Si no cuadran, Hacienda rechaza el comprobante.

## Exoneraciones

`tarifaExoneracion` son **puntos de tarifa**, no un porcentaje del impuesto. Por ejemplo, una exoneración de 13 puntos sobre una línea al 13 % la deja en 0. `monto` es el impuesto **bruto**, e `impuestoNeto` = `monto` − `montoExoneracion`. El formato está en [Referencia de parámetros](Referencia-de-parámetros#impuestoexoneracion).
