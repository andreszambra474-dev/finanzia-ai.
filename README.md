# Financia AI

Plataforma de gestión financiera para emprendedores y pequeños negocios, inicialmente enfocada en Ecuador y en español.

> Estado: planificación y construcción privada. No desplegado. No utilizar datos financieros reales hasta implementar y verificar autenticación, autorización, aislamiento de datos y copias de seguridad.

## Objetivo

Ayudar a pequeños negocios a registrar y comprender sus movimientos financieros, controlar cobros y pagos, organizar inventario y documentos, y generar informes exportables.

La primera versión será una herramienta de **gestión administrativa y financiera**, no un sistema de contabilidad tributaria ni un sustituto de un contador.

## Alcance funcional

Las 12 herramientas previstas son:

1. Ingresos y ventas.
2. Gastos.
3. Cuentas por cobrar.
4. Cuentas por pagar.
5. Inventario.
6. Clientes y proveedores.
7. Resumen de ganancias y pérdidas.
8. Presupuestos.
9. Informes PDF.
10. Exportación a Excel editable (.xlsx).
11. Gestión y búsqueda de documentos.
12. Indicadores, análisis y alertas.

El chat IA será una interfaz transversal para consultar y explicar la información autorizada del propio negocio. No se cuenta como una herramienta adicional dentro de las 12.

## Principios de producto

- Cálculos monetarios y financieros mediante lógica determinista y pruebas; la IA no inventa ni calcula saldos por su cuenta.
- La IA puede explicar resultados, responder preguntas y ayudar a localizar documentos.
- Separación estricta de datos entre usuarios y negocios.
- Confirmación explícita antes de acciones destructivas o cambios sensibles.
- PDF para compartir e informes; XLSX editable para continuar trabajando.
- No prometer cumplimiento tributario, facturación electrónica oficial ni integración con el SRI en esta etapa.
- Interfaz adaptable a móviles y escritorio.

## Mercado y experiencia inicial

- Mercado inicial: Ecuador.
- Idioma: español.
- Público: emprendedores y pequeños negocios.
- Precios y planes: pendientes de validación con usuarios; cualquier cifra actual es una hipótesis, no una decisión comercial.

## Estado técnico

La arquitectura propuesta se documentará en [docs/architecture.md](docs/architecture.md). El plan por fases está en [docs/roadmap.md](docs/roadmap.md).

No se ha autorizado publicar ni desplegar. No usar Netlify para este proyecto. La elección y configuración final de servicios se hará antes de implementar integraciones reales.

## Seguridad

- No subir claves, tokens, contraseñas ni archivos .env.
- Usar variables y secretos de entorno en los servicios correspondientes cuando se autorice su configuración.
- No almacenar información financiera real durante el prototipo sin controles de seguridad verificados.
- Probar autorización e aislamiento por usuario antes de cualquier prueba con datos reales.

## Desarrollo

Consultar los documentos de `docs/` antes de ampliar el alcance. Mantener las decisiones, propuestas y pendientes claramente diferenciados.
