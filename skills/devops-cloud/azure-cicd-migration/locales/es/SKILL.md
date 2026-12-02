# Migración de CI/CD, preview y producción a Azure

## Propósito

Trasladar un producto a Azure en tres etapas separadas y verificables —primero el
CI/CD, después la previsualización y solo al final la producción— con un presupuesto
cerrado y una escala elástica desde el primer entorno. Cada etapa tiene su gate de
evidencia; ninguna se declara terminada por haber desplegado, sino por haber probado.

## Cuándo utilizarla

- El CI actual está limitado por el host donde corre el runner (memoria, CPU o
  contención con otros servicios).
- Se ha decidido migrar el alojamiento a Azure y el CI/CD debe formar parte del
  mismo plan, no resolverse por separado.
- Existe un techo de gasto anual que no se puede superar y el diseño debe ser
  elástico: barato en reposo y capaz de crecer en picos.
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
- **Presupuesto**: importe anual máximo y, por tanto, techo mensual. Sin esa cifra no
  se elige arquitectura, solo se adivina.
- **Patrón de tráfico**: reposo, pico habitual y pico extremo (campañas, prensa,
  donaciones puntuales). La escala se dimensiona para el pico, no para la media.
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
3. **Presupuestar antes de dimensionar.** Convierte el techo anual en mensual
   (anual ÷ 12) y separa coste fijo de coste variable. Obtén precios reproducibles de
   la API pública de precios (por ejemplo,
   `https://prices.azure.com/api/retail/prices?$filter=serviceName eq 'Azure Container Apps' and armRegionName eq '<región>'`)
   y calcula:
   `réplicas × horas × (vCPU × tarifa_vCPU + GiB × tarifa_memoria) + peticiones + registro + logs`.
   Distingue tarifa *activa* de *idle*. Deja una holgura explícita para picos y
   escribe el resultado en el plan; una cifra sin consulta reproducible no es un
   hecho.
4. **Resolver la identidad antes de crear recursos.** Crea o solicita un *service
   principal* con rol acotado al grupo de recursos, o configura OIDC desde el
   repositorio. Nunca credenciales personales, nunca contraseña de una cuenta con
   MFA. Registra la retirada de la credencial como tarea obligatoria.
5. **Descartar el coste fijo que no quepa.** Una VM 24/7 consume presupuesto todos
   los días, haya o no trabajo. Referencia medida (2026-12, Spain Central): un
   `D4s_v5` a 0,214 USD/h son ~156 USD/mes y ~1.875 USD/año antes de discos; con un
   techo de 2.000 USD/año eso es ~94 % del total. Si el presupuesto no lo absorbe
   con holgura, no se despliega: se usa cómputo efímero.
6. **Montar CI/CD elástico.** Publica imágenes con tareas de registro (por ejemplo,
   ACR Tasks), que se pagan por segundo de build. Para jobs pesados que necesitan
   memoria, usa ejecuciones en contenedor con escala a cero (por ejemplo, ACA Jobs)
   en lugar de un runner permanente. Si de verdad hace falta una VM, demuéstralo con
   el modelo del paso 3 y añade apagado programado. Mantén etiquetas del runner,
   directorio efímero y caché; elimina builds duplicados del mismo SHA.
7. **Construir la imagen por digest**, nunca por etiqueta mutable. Registra el digest
   y el commit. Evita un registro nuevo si ya existe uno publicado.
8. **Levantar el preview con escala elástica**, en una plantilla declarativa:
   - `minReplicas = 0` (sin coste en reposo) y `maxReplicas` como **tope duro de
     coste**, no como reserva.
   - Regla de escala por concurrencia HTTP (por ejemplo, 50 peticiones por réplica);
     ajusta CPU y memoria al perfil real, no al máximo.
   - Cupo diario de logs y **sin claves de cobro, correo ni almacenamiento externo**,
     **sin crons ni workers**.
   - Comprueba que la API de la plantilla acepta cada propiedad: por ejemplo,
     `cooldownPeriod` no existe en el tipo `Scale` de
     `Microsoft.App/containerApps@2024-03-01`; el build lo rechaza con BCP037.
   - Mantén **una sola revisión activa** y `minReplicas=0` salvo necesidad: varias
     revisiones con `minReplicas=1` pueden agotar la capacidad del entorno y dejar
     las nuevas en `Activating` para siempre. Si ocurre, recrea la **app** (no el
     entorno) para liberar el estado; es una operación de minutos, no de horas.
9. **Elegir bien la base de datos del preview.** Reutiliza la base de preview real
   (o una rama de ella), no un clon vacío que solo conserva el esquema. Antes de
   migrar, crea una rama de seguridad restaurable. Aplica las migraciones como tarea
   explícita con el flujo protegido del proyecto, no al arrancar el contenedor, y
   valida el manifiesto o *bootstrap* del entorno. Si el proveedor de base de datos
   escala por su cuenta, verifica su autoscalado y su *pooler* en lugar de asumirlo.
10. **Separar entorno de build de entorno de ejecución.** Las variables de la etapa
    de compilación no llegan al contenedor final. Un secreto que el build necesita
    (por ejemplo, un captcha) debe inyectarse también en ejecución; de lo contrario
    la app arranca y falla solo en la ruta que lo usa.
11. **Proteger el borde del preview.** Un preview alojado en un proveedor sin
    protección perimetral es público aunque el anterior lo pareciera; el gate de
    Vercel no viaja con la aplicación. En Azure Container Apps usa **Easy Auth con
    Entra ID** (una app registration *single tenant* y el redirect
    `/.auth/login/aad/callback`). Detalles que importan:
    - ACA responde **401** con `WWW-Authenticate` en lugar de redirigir. La entrada
      para testers es `https://<fqdn>/.auth/login/aad`, o añade un redirect en el
      borde; no prometas un redirect que el producto no hace.
    - Excluye `/api/health` del gate para poder verificar el servicio.
    - El autologin de QA, si existe, se habilita **solo después** de verificar el
      borde (una marca explícita) y nunca en producción. Cuentas por entorno
      (dominio de QA distinto), contraseña inyectada como secreto.
    - Demuéstralo con una petición anónima: `/` debe dar 401/302 y el endpoint de
      login 302 al proveedor de identidad.
12. **Preparar producción solo tras certificar el preview.** Copia restaurable,
    migraciones como tarea explícita y un único migrador, crons con su secreto
    inyectado y rollback ensayado. En producción sube `minReplicas` a 1 si el
    arranque en frío perjudica la conversión, mantén el `maxReplicas` como tope y el
    corte de DNS sujeto a autorización explícita y por escrito.
13. **Evitar el doble planificador.** Mientras convivan ambos alojamientos, ningún
    cron debe ejecutarse dos veces: doble facturación o dobles envíos. Desactiva el
    antiguo antes de activar el nuevo.
14. **Retirar lo anterior** (runner, entorno, DNS, credenciales) solo cuando la etapa
    nueva esté en verde y con evidencia registrada.

## Validación

- El modelo de coste está escrito y su proyección anual queda **por debajo del techo**
  con holgura para picos; las tarifas salen de una consulta reproducible.
- La configuración de escala se lee del recurso desplegado: `minReplicas`,
  `maxReplicas` y regla de concurrencia coinciden con el plan.
- El límite de memoria del CI se lee **dentro del job** y coincide con lo declarado;
  un job completo termina en verde sobre el SHA candidato.
- El preview responde `/api/health`, autentica una cuenta real, devuelve identidad en
  `/api/auth/me` y la matriz de navegadores pasa sobre el mismo SHA.
- El borde está demostrado: `/` anónimo da 401/302, `/.auth/login/aad` da 302 al
  proveedor de identidad y `/api/health` sigue accesible.
- Las migraciones están aplicadas una sola vez; la base apunta al entorno correcto y
  existe una rama o copia de seguridad previa.
- Una petición anónima demuestra que el preview no es público (o queda documentado
  como riesgo aceptado y temporal).
- Cada gate deja evidencia: identificador de ejecución, SHA, digest, revisión y
  resultado.

## Resultado esperado

Tres etapas cerradas en orden —CI/CD, preview, producción— con coste proyectado y
verificado contra el techo anual, escala elástica configurada y evidenciada, y un
procedimiento de corte reversible. El trabajo previo se continúa, no se duplica.

## Seguridad

Nivel de riesgo: **high**. Crear recursos, mover runners, cambiar DNS y tocar
producción son acciones con coste e impacto. No ejecutes ninguna sin autorización
explícita, presupuesto aprobado y copia restaurable. Trata el presupuesto como un
gate duro: si la proyección supera el techo, se para el diseño, no se confía en que
«no llegará». Maneja las credenciales por nombre, nunca las imprimas, y elimina las
temporales al terminar. Un despliegue correcto no demuestra funcionamiento: solo la
validación lo hace.
