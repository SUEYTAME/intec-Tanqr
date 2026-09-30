# Modelo ER de TanQR

Fecha: 2026-09-30. Fuente: `AppDbContextModelSnapshot.cs`, contrastado por consulta
de solo lectura contra el PostgreSQL local `combustible-db`.

`TanQR-ER.drawio` contiene cinco páginas editables, compatibles con la importación
de Lucidchart: modelo principal, catálogos, solicitudes/tickets, inventario/despacho
y seguridad/integraciones. Las tablas de otros dominios aparecen como referencias
grises en las páginas de detalle. La página principal muestra campos seleccionados;
las páginas de detalle incluyen todas las columnas del esquema.

## Comprobaciones

- 32 tablas de aplicación y 42 claves foráneas. Tablas y pares de tablas relacionadas
  coinciden entre el snapshot de EF Core y PostgreSQL local.
- `__EFMigrationsHistory` es una tabla técnica de migraciones; queda fuera del ER.
- La diapositiva 10, «Modelo de datos», de `TanQR (2).pptx` enumera 22 entidades,
  aunque su subtítulo dice 21. Todas existen en el esquema.
- `AppUser` se almacena en `AspNetUsers`; `LoginSession` se almacena en `Sessions`.
- El modelo físico añade seis tablas de ASP.NET Identity y cuatro de OpenIddict
  a las 22 entidades enumeradas en la presentación.
- La presentación abrevia relaciones: FuelSchedule también referencia Department;
  Ticket también referencia Employee, Vehicle, Department y FuelType;
  InventoryMovement también referencia Dispatch y FuelReceipt.
- Actor, EntityId, TransferId y Ticket.Scope no tienen FK declarada. No se inventan
  relaciones para ellos. Las cardinalidades únicas se obtienen de los índices únicos
  y las opcionales de la nulabilidad de la FK.

No se consultaron filas de usuarios, tickets ni secretos. No se verificó el esquema
de Azure en esta tarea; el usuario autorizó utilizar también la estructura del proyecto.
La presentación original no fue modificada.

## Importación en Lucidchart

En Documents: New → Import documents → Direct file import → Browse → seleccionar
`TanQR-ER.drawio`. La importación es editable y conserva las cinco páginas.
En la sesión de creación, la extensión de Chrome bloqueó la carga automática
porque faltaba habilitar «Allow access to file URLs». La creación del documento
en Lucidchart permanece pendiente hasta completar la carga y revisar el resultado.
