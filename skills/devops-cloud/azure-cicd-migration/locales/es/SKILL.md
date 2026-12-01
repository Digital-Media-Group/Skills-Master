# Migración de CI/CD, preview y producción a Azure

## Propósito

Trasladar un producto a Azure en tres etapas separadas y verificables: primero el
CI/CD, después el entorno de previsualización y solo al final la producción. Cada
etapa tiene un gate de evidencia propio; ninguna se declara terminada por haber
desplegado, sino por haber probado.

## Cuándo utilizarla

- El CI actual está limitado por el host donde corre el runner (memoria, CPU o
  contención con otros servicios).
- Se ha decidido migrar el alojamiento a Azure y el CI/CD debe formar parte del
  mismo plan, no resolverse por separado.
- Ya existe trabajo previo de migración (plantillas, bitácoras, imágenes) que hay
  que revisar y continuar en lugar de repetir.

## Cuándo no utilizarla

- Solo hay que subir un contenedor aislado sin CI ni promoción asociada.
- No existe autorización para crear recursos ni presupuesto aprobado.
- El objetivo es un corte de DNS inmediato: eso es la última etapa, nunca la primera.

## Información necesaria

- **Inventario medido del CI**: quién orquesta (GitHub Actions, OpenShip, otro),
  dónde se ejecuta, límites del contenedor y **memoria realmente disponible**
  durante los jobs.
- **Necesidad real de recursos**: pico del build, pico del typecheck y tamaño de las
  bases de prueba. Se mide; no se estima.
- **Identidad de despliegue** que funcione sin interacción: *service principal* o
  federación OIDC. Los flujos con MFA, *passkey* o código de dispositivo no sirven
  para CI.
- Suscripción, tenant, región y presupuesto aprobado.

## Procedimiento

1. **Inventariar antes de tocar nada.**
   - Localiza la definición real del runner (repositorio de infraestructura, no solo
     el panel del proveedor). Comprueba si el contenedor vivo tiene el límite que
     declara el fichero: un compose actualizado no cambia nada si el contenedor no
     se recreó.
   - Mide memoria disponible dentro del job (`/proc/meminfo` y
     `/sys/fs/cgroup/memory.max`) en cada intento. Sin ese dato, cualquier ajuste es
     una suposición.
2. **Distinguir límite de contenedor de capacidad de host.** Un `cgroup` holgado no
   crea memoria. Si el host aloja muchos servicios, el build muere igualmente por
   SIGKILL del kernel. Documenta ambos números antes de decidir.
3. **Corregir la configuración declarada** (límite de memoria, CPU) mediante una
   rama y una revisión en el repositorio de infraestructura. Revisa trampas
   conocidas: `memswap_limit` igual a `mem_limit` significa **sin swap**; y un
   `deploy` que se reconstruye desde Git puede sobrescribir los valores guardados en
   el panel.
4. **Resolver la identidad antes de crear recursos.** Crea o solicita un *service
   principal* con rol acotado al grupo de recursos, o configura OIDC desde el
   repositorio. Nunca credenciales personales, nunca contraseña de una cuenta con
   MFA. Registra la retirada de la credencial como tarea obligatoria.
5. **Dimensionar el runner con las medidas del paso 1.** Referencia práctica:
   build ~6,5 GB, typecheck ~4 GB ⇒ 4 vCPU / 16 GB y cgroup de 12–16 GiB. Añade el
   PostgreSQL de pruebas (sidecar `tmpfs`) y deja margen de al menos 2×.
6. **Mover el CI/CD primero.** Reutiliza el compose existente del runner en una VM
   dedicada; cambia solo ubicación, credenciales y registro. Mantén las etiquetas
   del runner, el directorio de trabajo efímero y la caché de dependencias.
   Elimina los builds duplicados del mismo SHA: publica el artefacto en el job de
   build y consúmelo en el de navegadores.
7. **Construir la imagen por digest**, nunca por etiqueta mutable. Registra el
   digest y el commit. Evita un registro nuevo si ya existe uno publicado.
8. **Levantar el preview aislado** con una plantilla declarativa (por ejemplo,
   Bicep para Container Apps): mínimo de réplicas 0, cupo diario de logs, **sin
   claves de cobro, correo ni almacenamiento externo**, **sin crons ni workers** y
   base de datos aislada (o de solo lectura). Verifica `/api/health` y ejecuta la
   matriz completa de navegadores y accesibilidad sobre ese SHA.
9. **Preparar producción solo tras certificar el preview.** Copia restaurable,
   migraciones como tarea explícita y un único migrador, crons con su secreto
   inyectado y rollback ensayado. El corte de DNS y la retirada del alojamiento
   anterior exigen autorización explícita y por escrito.
10. **Evitar el doble planificador.** Mientras convivan ambos alojamientos, ningún
    cron debe ejecutarse dos veces: doble facturación o dobles envíos. Desactiva el
    antiguo antes de activar el nuevo.
11. **Retirar lo anterior** (runner, entorno, DNS, credenciales) solo cuando la etapa
    nueva esté en verde y con evidencia registrada.

## Validación

- El límite de memoria del runner se lee **dentro del job** y coincide con lo
  declarado.
- Un job completo de CI termina en verde sobre el SHA candidato, sin fallos por
  memoria.
- El preview responde `/api/health` y la matriz de navegadores pasa sobre el mismo
  SHA que se desplegará.
- En producción: salud correcta, migraciones aplicadas una sola vez, crons
  ejecutándose en un único sitio y rollback probado.
- Cada gate deja evidencia: identificador de ejecución, SHA, digest y resultado.

## Resultado esperado

Tres etapas cerradas en orden —CI/CD, preview, producción— cada una con evidencia
propia, un runner dimensionado con datos y un procedimiento de corte reversible. El
trabajo previo se continúa, no se duplica.

## Seguridad

Nivel de riesgo: **high**. Crear recursos, mover runners, cambiar DNS y tocar
producción son acciones con coste e impacto. No ejecutes ninguna sin autorización
explícita, presupuesto aprobado y copia restaurable. Maneja las credenciales por
nombre, nunca las imprimas, y elimina las temporales al terminar. Un despliegue
correcto no demuestra funcionamiento: solo la validación lo hace.
