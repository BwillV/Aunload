# Revisión v5.31 (versionCode 61)

## Problema reportado por Wilson
- En la pantalla principal ("Pick Task List") el WMS no llega a mostrar todas
  las órdenes: tras ~10 órdenes las tareas no aparecen completas.
- Ahora están entregando tareas grandes (como 50 órdenes/cajas por tarea).
- Resultado: el plan de pallets se armaba solo con lo que alcanzaba a leerse en
  la lista; las tareas que solo se veían al entrar a su detalle nunca entraban
  al plan.

## Cambio
La app ahora **compone** la tarea cuando entras a su detalle aunque no se haya
leído en la lista principal. Todo en `PickTrackerStore.java` (local, sin tocar
Firebase, sin tocar el agrupado del advisor):

1. **`ensurePending(Context, taskId)`** (nuevo): da de alta una entrada mínima
   para la tarea si no existía en la "Pick Task List". No sobrescribe nunca una
   tarjeta ya leída de la lista.
2. **`startTask()`**: al abrir el detalle de una tarea nueva llama a
   `ensurePending()`. Las ubicaciones las sigue aportando `noteLocation()`, así
   que la tarea aparece en el plan en cuanto se ve su primera ubicación.
3. **`updateProgress()`**: si la tarea se compuso desde el detalle (sin conteo
   de DN de la lista, dn=0), estima su nº de artículos con el total de Skus del
   detalle, para que el agrupado por capacidad (20) la trate según su tamaño
   real. Nunca pisa el conteo de DN de una tarjeta ya leída de la lista.

## No se tocó
- Reglas de agrupado (PickTrackerAdvisor), capacidad 20, grande+pequeña, etc.
- Cronómetro, estadísticas, Firebase, containers, código de equipo, SDKs, firma.
- Paridad de strings (sin cadenas nuevas).

## Validación
- Compilado OK con Gradle 8.7 / JDK 17. Badging: versionCode 61, versionName
  5.31, minSdk 26, targetSdk 28.
- Validación offline del advisor (ReproFB2, diagnóstico real 23-nov): mismo
  resultado que v5.30 (6 pendientes → 3 pallets: 13a/6u, 20a/9u, 20a/9u). Sin
  regresión en el agrupado.
- **NO probado en escáner físico** (iData 50 / Android 9 / sin GMS): la lógica
  de composición depende del detector de pantallas del WMS, solo verificable en
  hardware real.
