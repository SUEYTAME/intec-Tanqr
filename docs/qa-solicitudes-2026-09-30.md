# Revisión de solicitudes — 2026-09-30

Revisión solicitada por el usuario por solicitudes que no aparecen en la página desplegada.

## Evidencia actual

- GitHub `SUEYTAME/intec-Tanqr`, rama predeterminada `fase-2-producto`: `70426bed3d670d1e3a8d784f7c48ea38c4a48247`. CI `36767392563`: backend, frontend, navegador y publicación GHCR correctos.
- Azure VM INTEC, suscripción `44f41884-c42a-4162-898f-d83d8d987ff3`: `combustible-app-1`, imagen `intec-combustible:0.4.0-4db7a30`; PostgreSQL healthy. Consulta mediante Run Command, transacción `BEGIN READ ONLY`.
- Azure: 18 solicitudes: 2 Pending, 12 Approved, 3 Rejected, 1 Cancelled. Ninguna pierde un catálogo referenciado en los joins de la lista.
- Navegador del usuario, Azure, Administrador: Solicitudes abre en Pendientes y muestra 2. Al seleccionar Todas muestra las 18, coincidentes con PostgreSQL. Última aprobada visible: COM-2026-000012, 2026-09-30 17:00 Santo Domingo, 10 galones.
- Base Docker local: 4 solicitudes, todas Approved, con vehículos de pruebas. Es otra base, no se sincroniza con Azure al publicar código en GitHub.
- Endpoint GET `/api/solicitudes/`: filtra por estado y pagina de 50. En Azure hay 18, por tanto la paginación no oculta registros en este caso.
- `frontend/src/Requests.tsx`: carga al entrar/cambiar página o filtro, y después de una operación propia. No refresca por foco/intervalo ni tiene botón Actualizar. Otra sesión puede dejar la lista visible desactualizada hasta volver a entrar o cambiar filtro.
- Diferencia entre Azure y GitHub en esta pantalla/endpoint: textos de entrega; consulta y creación sin cambios. La diferencia de versión no explica una solicitud ausente de esta lista.

## Conclusión y límites

No se observa pérdida de las solicitudes guardadas en Azure: las 18 se ven en Todas.
Las aprobadas/rechazadas/canceladas no pertenecen a Pendientes. Falta que el usuario
identifique la solicitud concreta que esperaba ver para determinar si su caso es filtro,
lista de otra sesión sin refrescar o creación en otro entorno.

No se crearon solicitudes, no se aprobaron tickets, no se enviaron mensajes ni se
modificaron datos o despliegues. No se mezcló la base de pruebas con la de Azure.
El código local tiene otra línea de commits y cambios previos en el vault; se preservaron.

## Verificación local

Build frontend correcto mediante `npm run build`. Resultado backend registrado en la bitácora.
Estas pruebas corresponden al checkout local `debd4e7`, no a la revisión GitHub `70426be`.
`dotnet test backend -c Release --nologo`: 88/88, cero fallos y omitidas (1 min 42 s).
