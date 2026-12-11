# Arquitectura técnica — propuesta inicial

## Estado

Este documento registra una propuesta para validar antes de implementar. No afirma que los servicios estén creados, conectados o configurados.

## Arquitectura candidata

| Capa | Opción propuesta | Responsabilidad |
|---|---|---|
| Frontend | React + TypeScript | Interfaz web adaptable y módulos de la aplicación. |
| API / backend | Cloudflare Workers | API autenticada, reglas de negocio y orquestación. |
| Base de datos | Cloudflare D1 | Datos estructurados de usuarios, negocios y operaciones. |
| Archivos | Cloudflare R2 | Documentos adjuntos y archivos generados, con controles de acceso. |
| IA | Proveedor por seleccionar (evaluar Gemini y alternativas) | Comprensión de preguntas y explicación de resultados autorizados. |
| Versionado | GitHub privado | Código, documentación y revisión de cambios. |

No utilizar Netlify. No desplegar hasta contar con autorización expresa.

## Límites de confianza y seguridad

1. El navegador nunca será autoridad para permisos ni cálculos.
2. El backend validará la identidad y autorización en cada operación.
3. Toda consulta y mutación deberá estar limitada al usuario y negocio correspondientes.
4. No confiar en identificadores de usuario o negocio enviados libremente por el cliente.
5. Los archivos se entregarán mediante autorización del backend o URLs temporales con vencimiento.
6. Las claves de proveedores se guardarán como secretos del entorno, nunca en el repositorio ni en el frontend.
7. El chat IA recibirá solo el contexto mínimo necesario y autorizado.
8. Las acciones de escritura iniciadas por IA requerirán confirmación y validación del backend.
9. Implementar registros de auditoría para cambios financieros relevantes.
10. Definir copias de seguridad, retención y recuperación antes de producción.

## Modelo de datos preliminar

Entidades candidatas:
- users / identities
- businesses
- business_members (preparado para roles si se aprueba colaboración)
- customers
- suppliers
- products
- inventory_movements
- sales
- sale_items
- expenses
- receivables
- receivable_payments
- payables
- payable_payments
- budgets
- documents
- audit_events

Las relaciones, restricciones, índices y políticas de retención deben definirse antes de crear migraciones. No almacenar datos sensibles innecesarios.

## Integridad financiera

- Usar enteros en unidades menores (centavos) o una estrategia decimal exacta y consistente.
- Definir reglas para redondeo, impuestos futuros, descuentos, abonos y anulaciones.
- Mantener pruebas unitarias para totales, saldos, reportes y movimientos de inventario.
- La IA no será la fuente de verdad de los valores calculados.

## Generación de archivos

- PDF: generación en backend o entorno controlado, con plantillas versionadas.
- XLSX: hojas con encabezados, formatos, filtros y datos editables.
- Validar límites de tamaño, tipos MIME y nombres de archivo para adjuntos.
- Evitar exponer archivos de un negocio a otro.

## Decisiones pendientes antes de implementar

- Estrategia de autenticación y proveedor de identidad.
- Modelo de negocio: una cuenta puede administrar uno o varios negocios.
- Roles y permisos para colaboradores.
- Esquema definitivo y migraciones de D1.
- Límites de almacenamiento y políticas de R2.
- Proveedor de IA, costes, privacidad y límites de uso.
- Bibliotecas de PDF y XLSX.
- Estrategia de pruebas, observabilidad, copias de seguridad y recuperación.
