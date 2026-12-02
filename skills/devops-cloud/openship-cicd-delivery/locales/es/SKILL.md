# CI/CD de despliegue con Atlas y OpenShip

## Propósito

Definir un pipeline repetible que lleve un candidato exacto desde la rama de trabajo hasta
previsualización y, tras aprobación humana, a producción. La migración de base de datos forma parte
del mismo artefacto que la aplicación: se ejecuta con un rol owner y termina antes de arrancar web y
worker.

## Cuándo utilizarla

- Hay que desplegar una aplicación con migraciones en un proyecto de Atlas/OpenShip.
- Se prepara una promoción de previsualización a producción con backup y rollback.
- Se diseña un gate de CI que impida desplegar un journal de migraciones incompleto.

## Cuándo no utilizarla

- No hay proyecto, entorno ni SHA exacto identificados.
- Se pretende ejecutar migraciones con el rol runtime de la aplicación.
- Se quiere probar funcionalmente en producción o automatizar la aprobación de producción.

## Invariantes

- **Misma imagen** para migrar y servir. Un job contra la imagen ya desplegada aplica migraciones
  del build anterior.
- **Migración con owner** (`APP_ROLE=migrate` o equivalente), preflight de base y owner, sin seed y
  sin arrancar la app. Nunca `db:migrate` con el rol runtime.
- **Orden**: migrate termina con éxito; después arrancan web y worker. Si falla, el deploy falla.
- **SHA exacto**: el deploy por rama no identifica el artefacto. Se despliega por commit.
- **Producción**: aprobación humana explícita, copia restaurable verificada, rollback ensayado y
  mantenimiento. Sin QA funcional en producción.
- **Secretos**: se referencian por nombre; nunca se imprimen ni se guardan en el repositorio.

## Información necesaria

- Proyecto y servicios por entorno; base de datos, roles owner/runtime y red privada.
- Rama de trabajo, remoto y SHA de 40 caracteres que se va a desplegar.
- Runner de Actions: sistema, arquitectura, etiquetas, acceso a Docker/red y aprobaciones.
- Credencial de migración (owner) y variables de identidad del build.
- Política de promoción, ventana, backup y rollback.

## Procedimiento

1. **Inventario y preflight.** Confirma proyecto, servicios, base, hosts, rama, SHA y estado del
   último deployment. Comprueba que no hay otro deploy en curso y que `autoDeploy` es el esperado.
   Sin SHA exacto o sin correspondencia entre rama y proyecto, detente.
2. **Gate estático.** Ejecuta el workflow que valida que cada SQL tiene entrada de journal, que los
   índices son contiguos y que los `when` no retroceden (salvo excepciones históricas declaradas).
   El gate no toca la base. Si falla, no se despliega.
3. **Migración.** Ejecuta el one-shot de migración con la credencial owner, el nombre de base y el
   owner esperados como preflight. Debe terminar con código 0. Verifica el ledger de migraciones y
   que no se ha sembrado ni arrancado la app.
4. **Deploy.** Despliega el SHA exacto. Inyecta la identidad del build (SHA, rama, release). Espera
   el estado listo y confirma que la migración terminó antes que web y worker.
5. **Smoke.** Comprueba salud, ausencia de rutas de bypass, identidad del build, rutas legales,
   revocación de sesiones y auditoría de escrituras críticas. Revisa incidentes abiertos.
6. **QA.** Ejecuta la matriz funcional en previsualización con datos de prueba. Correo, pagos y
   proveedores externos sin sandbox se marcan como bloqueados, no como verdes.
7. **Promoción.** Solo con previsualización aceptada: identidad legal/proveedores reales, aprobación
   numerada para el SHA exacto, backup de base y snapshot, restauración verificada y rollback
   ensayado. Despliega producción en mantenimiento y verifica solo lectura.
8. **Cierre y rollback.** Registra deployment, versión, SHA, migraciones y evidencia. Si algo falla,
   vuelve al deployment anterior retenido; una migración no se revierte sola: aplica el SQL inverso
   revisado o restaura la copia. Nunca borres volúmenes, proyectos ni backups automáticamente.

## Criterios de parada

- Migración fallida, ledger inconsistente, SHA distinto o build sin identidad.
- Servicio de migración que no termina antes de la app o app arrancada con esquema viejo.
- Falta de secreto, backup no restaurado, rollback no ensayado o mantenimiento no confirmado.
- Cualquier intento de ejecutar migraciones con el rol runtime o de probar en producción.

## Evidencia

Deployment ID, versión, SHA, resultado del gate, salida del preflight de owner, código del
migrador, filas del ledger, smoke, veredicto de QA y decisión de promoción. Sin secretos.
