# Alcance del producto — Financia AI

## Problema que resuelve

Muchos emprendedores llevan ventas, gastos, cobros, pagos e inventario en hojas dispersas o registros manuales. La aplicación busca centralizar esa gestión y convertir los datos registrados en informes comprensibles.

## Usuarios objetivo

- Emprendedores individuales.
- Microempresas y pequeños comercios.
- Prestadores de servicios.
- Negocios que necesitan control administrativo sencillo sin requerir inicialmente un sistema contable tributario.

## Módulos funcionales

| # | Módulo | Funciones previstas |
|---|---|---|
| 1 | Ingresos y ventas | Registrar ventas, fecha, concepto, cliente, importe, método y estado de pago. |
| 2 | Gastos | Registrar egresos, categorías, fechas, importes y comprobantes adjuntos. |
| 3 | Cuentas por cobrar | Registrar deudas de clientes, vencimientos, abonos y saldos pendientes. |
| 4 | Cuentas por pagar | Registrar obligaciones, proveedores, vencimientos, abonos y saldos. |
| 5 | Inventario | Productos, SKU opcional, existencias, movimientos y alertas de stock bajo. |
| 6 | Clientes y proveedores | Fichas, datos de contacto y relación con operaciones. |
| 7 | Ganancias y pérdidas | Resumen de ingresos y gastos por periodo, con criterios y exclusiones visibles. |
| 8 | Presupuestos | Límites por categoría y comparación entre presupuesto y ejecución. |
| 9 | Informes PDF | Informes descargables con periodo, fecha de generación y criterios aplicados. |
| 10 | Excel editable | Exportación .xlsx con hojas y columnas estructuradas. |
| 11 | Documentos | Adjuntar, clasificar, listar y buscar documentos autorizados. |
| 12 | Indicadores y alertas | Tendencias, vencimientos, variaciones y alertas basadas en reglas verificables. |

## Chat IA transversal

El asistente podrá responder preguntas como:
- ¿Cuánto vendí este mes?
- ¿Qué gastos tuve en una categoría durante este periodo?
- ¿Qué clientes tienen saldos pendientes?
- ¿Qué pagos vencen pronto?
- ¿Dónde está el informe o documento que guardé?

### Límites del chat

- Consultar únicamente los datos a los que el usuario autenticado tiene acceso.
- Basar respuestas numéricas en consultas y cálculos del sistema.
- Indicar cuando faltan datos o existe ambigüedad.
- No inventar registros, saldos, documentos ni transacciones.
- Solicitar confirmación antes de crear, editar o eliminar registros.
- Registrar trazabilidad de las acciones que se implementen.

## Reglas de negocio iniciales

- Guardar importes con precisión decimal adecuada; evitar errores de coma flotante en cálculos monetarios.
- Definir explícitamente estados de pago, abonos, anulaciones y vencimientos.
- Distinguir flujo de caja de resultado de ganancias y pérdidas.
- No sumar transferencias internas como ingresos o gastos operativos.
- Los informes deben indicar periodo, moneda, filtros y fecha de generación.
- La moneda inicial prevista es USD, sujeta a confirmación en el diseño de configuración del negocio.

## Fuera del alcance inicial

- Declaraciones tributarias.
- Contabilidad formal certificada.
- Facturación electrónica oficial o integración con SRI.
- Nómina y gestión laboral.
- Conexión bancaria automática.
- Asesoramiento financiero profesional automatizado.

Cualquier ampliación de este alcance requiere una decisión explícita.
