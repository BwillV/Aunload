# PalletTracker v5.34 (versionCode 64)

## Qué se pidió
En **Modo Inbound**, al cambiar el botón flotante de **"Yo"** a **"Total"**, mostrar:
> **"Llevamos X entre todos · faltan Y de Z"**

- **Z** = total de LP del inbound (la lista completa del container), fijo aunque la
  lista en pantalla baje al ir ingresando pallets.
- **X** = pallets sincronizados del equipo en el container actual (conteo que ya existía).
- **Y** = Z − X (mínimo 0). Respaldo: si la lista en pantalla indica menos LP restantes
  que Y, se usa ese número de pantalla.
- Si Z aún se desconoce, se muestra solo **"Llevamos X entre todos"**.

## Cómo se detecta Z (del diagnóstico 21/12 08:04 enviado por Will)
La pantalla **"Put Away"** del WMS muestra:
```
LP List:
(0/33)
Scan to Add    Select All
ILP-592922 ... ILP-592928 ...
```
El contador **"(N / M)"** da el total directo: **M = 33 = Z**, **N = agregados**.
No hace falta contar filas ni hacer scroll: se lee M del contador.

- `ScreenCaptureService.procesarTotalLPSiAplica()` (nuevo): solo en Inbound; confirma
  que es la lista de LP (texto "LP List" / "Scan to Add" / "Put Away"), extrae `(N/M)`
  con `PAT_LP_COUNTER`, publica **M** como Z y guarda **M−N** como respaldo local
  (LP restantes en pantalla).

## Dónde se guarda Z
Firebase: `equipos/{código}/containers/{containerId}/totalLP`
- Nodo **hermano** de `pallets/` (no toca la estructura existente ni las reglas).
- Se actualiza por **transacción tipo máximo**: solo sube. Así un escáner que vio 33
  fija Z=33 para todo el equipo, y otro que llegó tarde (ve menos) no lo baja.
- Z es **por container**: al iniciar un container nuevo vuelve a desconocido hasta que
  alguien vuelva a ver la lista del nuevo inbound.

### FirebaseManager (nuevo)
- `publishTotalLP(int)` — transacción máximo sobre `containers/{id}/totalLP`.
- `attachTotalLPListener()` — escucha Z del container vigente (se engancha junto al de
  pallets; se desengancha en `detachTeam`).
- `getTeamTotalLP()` — Z compartido actual (0 = desconocido).
- `setLastScreenRemainingLP()` / `getFreshScreenRemainingLP()` — respaldo local de LP
  restantes vistos en pantalla (válido 10 min).

### FloatingButtonService
- `buildTotalInboundDetail()` — arma "Llevamos X entre todos · faltan Y de Z".
- El **toast** al pasar a "Total" y la **notificación persistente** muestran ese texto
  en Inbound con equipo. El número del badge sigue siendo X.

## Textos (ES/EN/ZH, 402 claves cada uno)
- `fab_total_resumen` = "Llevamos %1$d entre todos · faltan %2$d de %3$d"
- `fab_total_solo` = "Llevamos %1$d entre todos"

## NO se tocó
Containers secuenciales, código de equipo, sync de pallets/containers y eliminaciones,
conteo existente, detección WMS de otros modos, Picking, Inventario, `firebase_reglas.json`,
UpdateChecker, applicationId, firma, SDKs.

## Estado
Compilado y verificado offline. **NO probado en escáner físico** (iData 50, Android 9,
API 28, sin GMS).
