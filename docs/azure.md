# Publicación en Azure — INTEC

Actualizado: 2026-10-01. **Desplegada y verificada.** Es una demo con datos ficticios.

**URL:** https://intec-fuel-dev-b805.northcentralus.cloudapp.azure.com

**CI/CD desde 2026-10-01:** push a fase-2-producto o workflow_dispatch en esa rama
ejecuta pruebas, construye/publica imagen y despliega automáticamente a esta VM,
en cola sin cancelar la ejecución activa. [Operación y recuperación](github-azure-deploy.md).
Los apartados fechados anteriores describen despliegues manuales históricos.

## Cuenta y alcance autorizados

El usuario autorizó crear lo necesario exclusivamente en su cuenta de INTEC:

- Cuenta: `1128305@est.intec.edu.do`.
- Suscripción: `Azure for Students`, `44f41884-c42a-4162-898f-d83d8d987ff3`.
- Tenant: `6856181f-daf8-4725-ac51-dd9f7dfe2f2b`.
- Grupo: `rg-intec-fuel-dev-b805`, región `northcentralus`.

Los scripts pasan la suscripción explícitamente: la sesión CLI también tiene una cuenta
de otra organización que no está autorizada para este despliegue.

## Acceso

- Usuario inicial: `admin@combustible-demo.test` (ficticio, rol Administrador).
- Contraseña: **solo en Key Vault**, nunca en el repositorio ni en el chat. Para verla, con tu
  sesión de Azure iniciada:

  ```powershell
  az keyvault secret show --subscription 44f41884-c42a-4162-898f-d83d8d987ff3 --vault-name kv-intec-fuel-dev-b805 -n bootstrap-password --query value -o tsv
  ```

- Al entrar por primera vez: **activar MFA** en *Mi seguridad* y cambiar la contraseña. El cambio
  no actualiza Key Vault; ese secreto solo sirve para el primer acceso.

## Colaboración Azure — 2026-09-30

Por solicitud explícita del titular, se igualaron los permisos de administración del
proyecto para un compañero existente en el tenant INTEC, object ID
`e333eaea-7226-40a8-a583-a26d4d940caa`:

- `Owner` en `rg-intec-fuel-dev-b805`: gestión de recursos y asignación de permisos.
- `Key Vault Secrets Officer` en `kv-intec-fuel-dev-b805`: gestión de secretos.
- `Storage Blob Data Contributor` en `stintecfueldevb805`: archivos de despliegue y respaldos.
- Propietario de la app Entra SMTP `intec-combustible-smtp-b805` y de su service principal.

Las tres asignaciones RBAC y ambas listas de propietarios se verificaron por lectura
posterior en Azure/Graph. No se otorgaron permisos sobre la suscripción completa ni
otros proyectos; el presupuesto de suscripción queda fuera de este acceso. GitHub y
el login de la aplicación TanQR tienen permisos separados. El compañero debe iniciar
sesión en el portal con su cuenta INTEC y abrir el grupo de recursos; su acceso desde
su propia sesión todavía no fue comprobado.

La misma autorización se extendió a un segundo compañero el 2026-09-30,
UPN `1113684@est.intec.edu.do`, object ID `20543572-1fd6-48ad-b56c-9393445e5b1b`.
Se verificaron Owner del grupo (`e92f9a19-684d-4f74-afde-501fe26d7072`),
Key Vault Secrets Officer (`74ce9c27-7c2a-4d1b-989b-604d710597d6`),
Storage Blob Data Contributor (`9f2d3930-fb50-4249-bdde-60f192cfe9f3`)
y propiedad de la misma app y service principal SMTP mediante lectura posterior.
Alcance y límites idénticos al primer compañero; entrada desde su sesión pendiente.

## Recursos

| Recurso | Nombre | Para qué |
|---|---|---|
| VM Ubuntu 24.04, `Standard_B2als_v2` (2 CPU, 4 GiB) | `vm-intec-fuel-dev-b805` | Docker: app (Kestrel TLS 1.3 :443) + PostgreSQL 17 sin puertos publicados |
| IP pública estática + DNS | `pip-intec-fuel-dev-b805` → `130.131.46.104` | FQDN `*.cloudapp.azure.com` |
| NSG | `nsg-intec-fuel-dev-b805` | 443 y 80 (ACME) públicos; 22 solo IP de administración |
| Key Vault (RBAC) | `kv-intec-fuel-dev-b805` | 8 secretos de la app + `smtp-*` |
| Storage (sin claves de cuenta) | `stintecfueldevb805` | `backups/` diarios y `deployments/` (código) |
| Communication Services + Email | `acs-intec-fuel-dev-b805`, `email-intec-fuel-dev-b805` | SMTP de la demo |
| App Entra | `intec-combustible-smtp-b805` | Credencial SMTP (secreto vence 2027-09-23) |
| Application Insights + Log Analytics | `appi-intec-fuel-dev-b805`, `log-intec-fuel-dev-b805` | Prueba estándar `wt-intec-fuel-health`: `/health` cada 15 min + certificado ≥ 14 días |
| Alerta + grupo de acciones | `alerta-demo-caida`, `ag-intec-fuel-dev-b805` | Correo a la cuenta del propietario si la prueba falla |
| Presupuesto (suscripción) | `presupuesto-credito-estudiante` | USD 45/mes; correo al 80 % real, 100 % real y 100 % previsto |

IaC: `infra/main.bicep`, `infra/modules/resources.bicep`, `infra/correo.bicep`, `infra/monitoreo.bicep`,
`infra/presupuesto.bicep`. Decisiones: ADR-014, ADR-015 y ADR-017.

## Instalación inicial y alternativa manual de recuperación

Todo es idempotente; repetir un paso reutiliza lo existente.

1. Iniciar sesión **con MFA**. Si Azure responde "without authenticating through MFA", el token solo
   tiene `amr=pwd`; forzar el segundo factor:

   ```powershell
   $c = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes('{"access_token":{"amr":{"essential":true,"values":["mfa"]}}}'))
   az login --tenant 6856181f-daf8-4725-ac51-dd9f7dfe2f2b --use-device-code --scope https://management.core.windows.net//.default --claims-challenge $c
   ```

2. `./scripts/azure-infra.ps1` (what-if) y luego `./scripts/azure-infra.ps1 -Deploy`.
3. `./scripts/azure-secretos.ps1`: genera una vez los secretos y los guarda en Key Vault.
4. `./scripts/azure-correo.ps1` (what-if) y `-Deploy`: app Entra, ACS y `smtp-*` en Key Vault.
5. Alternativa manual: subir el código probado y ejecutar el instalador en la VM (sin SSH, ver ADR-015):

   ```powershell
   git archive --format=tar.gz -o artifacts/azure/src-e21e3c2.tar.gz e21e3c293a62a1fec4dc0dd3bc939817fee1128f
   az storage blob upload --subscription 44f41884-c42a-4162-898f-d83d8d987ff3 --auth-mode login --account-name stintecfueldevb805 -c deployments -n src-e21e3c2.tar.gz -f artifacts/azure/src-e21e3c2.tar.gz --overwrite
   az vm run-command invoke --subscription 44f41884-c42a-4162-898f-d83d8d987ff3 -g rg-intec-fuel-dev-b805 -n vm-intec-fuel-dev-b805 --command-id RunShellScript --scripts '@deploy/azure/instalar.sh'
   ```

   `deploy/azure/instalar.sh` comprueba el SHA-256 del paquete, construye la imagen, escribe el env
   (0600) desde Key Vault, obtiene el certificado Let's Encrypt, inicializa la base, arranca la app
   e instala respaldo y prueba de restauración. **Para actualizar** a otro commit: cambiar
   `REVISION` y `SRC_SHA256` en el script, subir el nuevo paquete y repetir el paso 5.
6. `./scripts/azure-monitoreo.ps1` (what-if) y `-Deploy`: prueba de disponibilidad, alerta y presupuesto.
   El correo de aviso es el de la cuenta con sesión en `az`; no se guarda en el repositorio.

## Operación

- **Certificado:** `certbot.timer` renueva; el hook `/etc/letsencrypt/renewal-hooks/deploy/combustible.sh`
  genera el PFX y reinicia la app. Vence 2026-12-22 si no se renovara.
- **Respaldo:** `combustible-backup.timer` diario 07:30 UTC → `backups/combustible-<AAAAMMDDTHHMMSSZ>.dump`
  en Blob (versionado y borrado suave 7 días). Copias locales de 7 días en `/var/backups/combustible`.
- **Prueba de restauración:** `/usr/local/sbin/combustible-restore-test` restaura el último respaldo en
  un PostgreSQL aislado sin red y compara filas por tabla con la base en uso.
- **Reinicio:** Docker arranca con el sistema y los contenedores tienen `restart: unless-stopped`;
  tras `az vm restart` la app vuelve sola (verificado 2026-09-23, ~15 s, 0 reinicios fallidos).
- **Vigilancia:** si `/health` falla o el certificado vence en < 14 días llega un correo (`alerta-demo-caida`);
  resultados en Application Insights → Disponibilidad.
- Ejecutar cualquiera de estos con `az vm run-command invoke ... --scripts "@archivo.sh"` (en Windows
  PowerShell 5.1 un script de varias líneas en línea se corta en el primer salto: usar archivo).
- **Registros:** `docker compose -p combustible -f /opt/combustible/docker-compose.yml --env-file /opt/combustible/produccion.env logs app`
  y `/var/log/combustible-instalar.log`.

## Verificación (2026-09-23, desde internet)

| Comprobación | Resultado |
|---|---|
| TLS 1.3 | Aceptado, `TLS_AES_256_GCM_SHA384`, certificado Let's Encrypt válido (`Verify return code: 0`) |
| TLS 1.2 | Rechazado: alerta 70 `protocol version` |
| `/health/ready` | 200 `{"status":"ready"}` |
| Login real + `/api/auth/me` | Correcto, rol Administrador; clave incorrecta → 401 |
| Interfaz/PWA | Contexto seguro, manifest y service worker activos, sin errores de consola |
| PostgreSQL desde internet | Cerrado (5432/15432) |
| Respaldo a Blob | `combustible-20260923T085017Z.dump`, 100653 bytes |
| Restauración | 33 tablas, filas idénticas |
| Renovación | `certbot renew --dry-run` correcto |
| Reinicio de la VM | Arranque 13:05:51 UTC; `/health` 200 y login 200 sin intervención; `RestartCount=0` |

## Costo

Estimación consultada en [Azure Retail Prices API](https://prices.azure.com/api/retail/prices):
unos **USD 36.29/mes** (VM 27.45, disco 5.00, IPv4 3.65, Blob 0.16, Key Vault 0.03). No incluye
impuestos, tráfico saliente adicional ni correo (ACS cobra por mensaje). La vigilancia suma
≈ USD 1.7/mes (USD 0.00056 por ejecución de la prueba, ~2 880/mes, + USD 0.10 la alerta).

**Crédito (2026-09-23):** Cost Management mostraba USD 7.30 gastados en 12 meses (casi todo el SQL
`db-intec-demo`, ajeno a este proyecto); quedan ≈ USD 92.7. Con ≈ USD 43/mes de toda la suscripción
alcanza ≈ 2 meses. El saldo oficial de Azure for Students lo ve el titular en el portal de Azure →
**Education** → Overview (microsoftazuresponsorships.com responde "no active Sponsorship": es otro programa).
Si el crédito se agota Azure deshabilita la suscripción y la demo cae. Apagar la VM (`az vm deallocate`) detiene el cargo de cómputo, no el de
disco ni IP. Una sola VM no ofrece alta disponibilidad.

## Límites conocidos

- **SSH:** la clave `artifacts/azure/id_ed25519` tiene una frase de paso desconocida; la administración
  se hace con `run-command` (ADR-015).
- **Imagen:** `intec-combustible:0.4.0-e21e3c2`, construida en la VM desde el paquete privado
  `src-e21e3c2.tar.gz` (SHA-256 `242fc5917944e27db988276f4a85abb600bdb74a0a2d20d87265a04d8545a331`),
  no descargada de GHCR. Despliegue comprobado el 2026-10-01 con `/health/ready` HTTP 200.
- **Correo:** ACS entregó el ticket de prueba `COM-2026-000001` en el buzón del usuario (2026-09-23, bandeja de entrada, QR y PDF). Es correo de demo;
  el SMTP institucional (B-02) sigue pendiente para operación real.
- SMS (B-01), datos reales (B-04) y prueba en Android físico (CA-6) siguen pendientes. Revisión desplegada: `4db7a30` (incluye paneles por rol, galones legibles, QR PDF, tablas PDF y refresco de estados entre sesiones).
  Gateway Twilio implementado; cuenta Trial bloquea contenido personalizado (572006), ver `docs/sms-twilio.md`.
- **Alertas:** Azure exige que el titular verifique su correo en el grupo de acciones (OTP de 30 min);
  sin eso la alerta `alerta-demo-caida` no se entrega.
- Data Protection guarda sus claves dentro del contenedor (aviso en el arranque). Solo afecta al token de restablecimiento de contraseña, que se genera y consume en la misma petición.
- Key Vault con *purge protection* activada (2026-09-23, irreversible).
- Datos DEMO en producción: departamento/empleado/vehículo/combustible/estación/tanque `DEMO*`, ticket `COM-2026-000001` consumido, cierre del 2026-09-23 de `DEMO-EST` y usuario `despacho@combustible-demo.test` desactivado.

## Verificación de publicación — 2026-09-30

CI `36730599453` success en los cuatro jobs; backend 66/66 y navegador 10/10.
La ejecución del instalador terminó 14:48:35 UTC con checksum del paquete correcto,
sin migraciones pendientes, PostgreSQL healthy conservado y app `0.4.0-e43897b`.
Imagen local construida: `sha256:215b077b38723ccb2e14699eb780247ac90803cd0b19f840e118d87fb2e78c2c`.
`/health/ready` externo devolvió HTTP 200/ready; el bundle web servido contiene el
refresco al recuperar foco/visibilidad y el intervalo de 15 s.

Desde la aplicación publicada se descargó COM-2026-000008: imagen QR incrustada,
decodificación idéntica al PNG; reporte de despachos 12 columnas con cinco filas
coincidentes y sin recorte de página/celda. Nombre DEMO mal codificado corregido
puntualmente por API, sin cambiar inventario. COM-2026-000009 fallaba SMTP 5.1.4
por dirección `.test`; con dirección autorizada por el usuario, reenvío Email=Sent,
SMS=Outbox, ticket Enviado sin despacho. SMTP aceptó; bandeja del destinatario no
confirmada. Detalle sin secretos: `docs/qa-presentacion-2026-09-30.md`.

## SMS Twilio — 2026-09-30

Adaptador de 2b34698, CI [36742182779](https://github.com/SUEYTAME/intec-Tanqr/actions/runs/36742182779)
correcta: backend 82/82, navegador 10/10, frontend y contenedor correctos.
Secretos Twilio cargados mediante scripts/azure-sms.ps1 al Key Vault existente.
La cuenta Trial rechaza texto personalizado (572006); Upgrade y recepción real
del ticket pendientes del usuario. Ver [SMS Twilio](sms-twilio.md).

Publicación completada 16:20:10 UTC: imagen 0.4.0-2b34698, RestartCount=0,
SMS_PROVIDER=twilio y credenciales/remitente presentes (valores no registrados).
Conectividad desde VM a Twilio comprobada: HTTP 400/572006. /health/ready HTTP 200.
PDF público COM-2026-000008 descargado, render inspeccionado y QR idéntico al PNG
(146 caracteres). Login con contraseña bootstrap devolvió 401: prueba de ticket
y reporte privado requieren acceso actual del usuario; no se cambió la contraseña.

## SMS genérico de presentación — 2026-09-30

Usuario autorizó SMS fijo de Twilio solo para hoy. Release 0.4.0-4db7a30, CI
36745051245 success (backend 88/88, navegador 10/10, frontend y contenedor).
Instalador terminó 16:42:55 UTC y salud pública HTTP 200.
TWILIO_TRIAL_TEMPLATE=sms_order_confirmation; TWILIO_TRIAL_UNTIL=2026-09-30,
ambas en Key Vault. Mensaje con datos de ejemplo de Twilio, sin datos del ticket;
detalle DEMO Trial explícito. Pasada la fecha de República Dominicana, Failed sin HTTP.
Prueba directa y aprobación local COM-2026-000004 delivered; usuario confirmó la
recepción de la prueba inicial. RF-09 personalizado sigue abierto. ADR-020.

## Extensión SMS de presentación — 2026-10-01

Por petición del usuario, TWILIO_TRIAL_UNTIL=2026-10-01 en .env, Key Vault y VM.
Vence 2026-10-02 00:00:00, hora de República Dominicana. Imagen Azure 0.4.0-4db7a30,
RestartCount=0, health ready y prueba SMS desde Azure delivered sin error.
Backend 88/88, build frontend correcto y local reiniciado. Continúa la plantilla
genérica sms_order_confirmation, sin datos del ticket. RF-09 completo permanece abierto.

## Publicación vigente — 2026-10-01

Azure ejecuta **0.4.0-e21e3c2**, cambios de Hesler revisados y publicados.
CI 36932529714 cuatro jobs success: backend 122/122, navegador 10/10;
backend local 122/122 y build/lint correctos. Salud 200, RestartCount=0,
PostgreSQL healthy y datos/configuración preservados. Instalador fijado a e21e3c2.
No existe job de despliegue automático: CI publica GHCR; repetir el paso 5 con
el commit y checksum nuevos para actualizar Azure. Las versiones anteriores
arriba son evidencia histórica. Detalle: [QA de despliegue](qa-despliegue-2026-10-01.md).


## CI/CD verificado — 2026-10-01

Release automática **0.4.0-64b4018**. Actions 36939082916, cinco jobs success;
lectura independiente VM coincide en imagen/label/run 57, salud 200, RestartCount=0
y PostgreSQL healthy. Configuración preservada. Los pushes de fase-2-producto
despliegan después de las pruebas e imagen; ya no requiere repetir el paso manual.
[Operación, permisos y recuperación](github-azure-deploy.md).
