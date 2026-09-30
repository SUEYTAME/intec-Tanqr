# Entidad–Relación de TanQR

Actualizado: 2026-09-30. Una página en blanco y negro con las 22 entidades de la diapositiva 10 y sus 33 claves foráneas internas.

- TanQR-ER.drawio: entidades y conexiones editables. Importar en Lucidchart: New → Import documents → Direct file import → Browse.
- TanQR-ER.svg: imagen vectorial.
- TanQR-ER.png: imagen de alta resolución.

Distribución y rutas rectas calculadas con Graphviz y conservadas en el editable. Muestra claves primarias, foráneas, unicidad de una columna, nulabilidad y cardinalidades. No es un diccionario de todos los atributos.

Fuente: snapshot EF Core contrastado con PostgreSQL local: 32 tablas y 42 FK en el esquema completo. Las seis tablas auxiliares de Identity, cuatro OAuth y __EFMigrationsHistory quedan fuera de esta vista. AppUser corresponde a AspNetUsers y LoginSession a Sessions.

TicketSettings, TicketSequences y AuditEvents no tienen FK declaradas. Actor, EntityId, TransferId y Ticket.Scope tampoco declaran FK: no se inventan conexiones. La presentación dice 21 entidades, pero enumera 22. PPTX original intacto.

SVG renderizado y revisado visualmente. Importación y aspecto final en Lucidchart pendientes del usuario: extensión bloqueó carga automática por Allow access to file URLs.
