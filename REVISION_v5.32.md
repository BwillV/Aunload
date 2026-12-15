# Revisión v5.32 (versionCode 62)

## Problema reportado (Wilson, 15-dic-2026)
Por la mañana, **sin haber empezado a picar**, la pantalla "Picking — Mis
estadísticas" mostraba `Total inventory (EA) = 74` y `Total locations = 76`.
Al abrir la primera tarea del día (32 EA / 16 Skus, foto `IMG_20261215_080718.jpg`),
en lugar de **corregirse** esos 74, la nueva tarea **se sumó** al total viejo.

## Qué muestran las fotos
- `IMG_20261215_073005.jpg`: pantalla de estadísticas de Picking. "Today" con
  Tasks 0, Total inventory (EA) **74**, Total locations **76**, Picked 0,
  Time 0m 00s. Es el total **asignado** de la última lectura, no lo picado.
- `IMG_20261215_080718.jpg`: pantalla de detalle del WMS (no es la de stats):
  `PTO_0ZB58CNI`, `9 / 16 Skus, 11 / 32 EA Picked`. Confirma el tamaño real de
  la tarea en curso.

## Causa raíz (confirmada en código)
- "Total inventory (EA)" y "Total locations" en `PickingActivity.render`
  (`asigArt`/`asigLoc`) son la **suma asignada** de las tareas pendientes
  (`PickTrackerStore.getPendingTasks`), no lo picado.
- La **lectura de pendientes** (`KEY_PENDING`) solo se borraba con "Nueva
  lectura" (`clearReading`). `rolloverDayIfNeeded()` reinicia las estadísticas
  del día pero **NO** limpiaba la lectura. Por eso el plan de **ayer** (74/76)
  seguía vivo hoy por la mañana.
- En v5.31, `ensurePending()` (llamado desde `startTask()`) da de alta en la
  lista una tarea que el WMS no mostró en la "Pick Task List". Al abrir la
  primera tarea de hoy, se **añadía** al plan viejo de ayer → el total "se
  sumaba" en vez de empezar de cero.

## Arreglo (mínimo) — `PickTrackerStore.java`
Nuevo método `expireReadingIfStale(Context)`: si `KEY_READING_TS` (día en que
empezó la lectura actual) es de un **día anterior**, limpia el plan de lectura
(`KEY_PENDING`, `KEY_TASK_LOCS`, `KEY_TASK_LP`, `KEY_DONE`, `KEY_READING_TS`).
**No toca las estadísticas** (día/acumulado/ayer tienen su propio ciclo en
`rolloverDayIfNeeded`, que se conserva — las sugerencias de la mañana siguen
usando el promedio de ayer).

Se llama al inicio de los cuatro puntos de entrada de la lectura:
- `ensurePending()` → la primera tarea de hoy empieza una lectura nueva.
- `savePendingCards()` → el detector automático de un día nuevo arranca de cero.
- `getPendingTasks()` → la pantalla de stats y el plan no muestran lo de ayer.
- `hasReading()`.

Helper auxiliar `dayOf(long millis)` para comparar el día de un timestamp.

Punto 3 revisado: `updateProgress()` ya **corrige, no suma** — solo fija
`f[2] = skusTotal` cuando la tarea compuesta tiene `dn<=0`, y nunca sobrescribe
el conteo DN de una tarjeta leída de la lista ni duplica tareas. Sin cambios.

## Qué NO se tocó
Reglas de agrupado del Advisor, cronómetro, containers, código de equipo, sync
Firebase, detección WMS inbound/inventario, `firebase_reglas.json`,
UpdateChecker, applicationId, firma, SDKs. Paridad de strings ES/EN/ZH sin
cambios (no se añadió ningún string). Tareas terminadas en modo picking siguen
cronometrándose y contándose siempre.

## Validación
- **Compilación:** `BUILD SUCCESSFUL`. Badging: versionCode 62, versionName
  5.32, minSdk 26, targetSdk 28.
- **Regresión offline** (`/home/ubuntu/pttest`, `ReproFB2` con diagnóstico real
  23-nov): sigue dando **3 pallets (13a/6u, 20a/9u, 20a/9u)**, sin cambios.
- `PickTrackerStore` no compila fuera de Android; la lógica del nuevo método es
  local y simple (comparación de día por timestamp + remove de claves de
  lectura), revisada manualmente.

> **NO probado en escáner físico** (iData 50, Android 9, API 28, sin GMS).
> Compilado y verificado offline/lógicamente.
