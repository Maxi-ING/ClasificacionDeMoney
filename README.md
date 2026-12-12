# Finanzas personales mensuales

Plantilla de hoja de cálculo para registrar ingresos y gastos en soles peruanos, comparar el presupuesto con el gasto real y dar seguimiento a las deudas. Una pestaña concentra el registro. Las otras dos muestran el análisis con gráficos vinculados a los datos.

[Descargar la plantilla (.xlsx)](./Finanzas_personales_mensuales.xlsx)

![Vista del análisis de gastos con un gráfico de presupuesto y una tabla por categoría](./vista-previa.png)

*Vista previa con datos ficticios. La plantilla se entrega en blanco.*

## Qué incluye

| Pestaña | Qué puedes hacer |
| --- | --- |
| **Plantilla mensual** | Registrar movimientos, definir tus límites por categoría y actualizar las deudas que debes pagar o cobrar. |
| **Análisis del mes** | Comparar ingresos y gastos del mes y ver los saldos pendientes por cobrar y por pagar. |
| **Análisis de gastos** | Comparar el límite con el gasto real por categoría y consultar el presupuesto disponible y la proporción del gasto total. |

La plantilla incluye menús desplegables para el tipo y la categoría de cada movimiento, notas de ayuda y avisos visuales para saldos negativos, límites superados y deudas vencidas con saldo pendiente.

## Cómo usarla

1. Abre el archivo en Excel. En Google Sheets, usa **Archivo → Importar** y sube el archivo `.xlsx`.
2. Escribe el mes y el año en **Plantilla mensual**, celda `C5`. Edita las celdas de fondo crema.
3. Registra cada movimiento con su fecha, tipo, descripción y monto positivo. Elige una categoría para cada gasto.
4. Completa los límites que quieras controlar. Puedes dejar un límite vacío o ingresar cero para fijar un presupuesto de **S/ 0**.
5. Agrega cada deuda en **Me deben** o **Yo debo**. Actualiza el saldo después de cada abono y escribe cero al liquidarla. Usa el tipo **Deuda** en el registro si quieres guardar una referencia adicional.

**Cambio de mes.** Haz una copia del archivo completo en blanco para que los gráficos queden vinculados al nuevo registro. Escribe el nuevo mes y traslada únicamente las deudas que aún tengan saldo pendiente.

## Cómo se calculan los resultados

| Indicador | Cálculo |
| --- | --- |
| **Saldo disponible** | Ingresos del mes menos gastos del mes. El registro de tipo **Deuda** se usa como referencia y queda fuera del cálculo. |
| **Deudas por cobrar y por pagar** | Suma de la columna **Saldo pendiente** de la tabla correspondiente. |
| **Gasto real por categoría** | Suma de los movimientos de tipo **Gasto** que tengan esa categoría. **Gasto sin categoría** muestra el monto de los gastos que faltan clasificar. |
| **Presupuesto disponible** | Límite mensual menos gasto real. La celda queda vacía hasta que se defina el límite. |
| **% del gasto** | Gasto de la categoría dividido entre todos los gastos del mes. Aparece `n.a.` cuando el total es cero. |

Los gráficos son objetos editables del archivo. Sus datos provienen de fórmulas y referencias a **Plantilla mensual**. El archivo usa funciones de hoja de cálculo y formato condicional.
