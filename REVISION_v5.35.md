# PalletTracker v5.35 (versionCode 65)

Corrige cómo se fija **Z** (total de LP del inbound) en el modo Inbound "Total".

## Qué cambió

### 1. Z se fija SOLO la primera vez (set-if-absent)
Antes (v5.34) Z se actualizaba con transacción "máximo", así que podía cambiar
durante el proceso. Ahora, al poner el RN en "Scan or input LP/RN/External LPN"
tras **iniciar o resetear** el container, cargan todas las pallets y el contador
`(N/M)` junto a "LP List:" muestra el total **M**. Ese primer total queda **FIJO**
para ese container. Volver a poner el RN durante el proceso **no cambia Z** (ni lo
sube ni lo baja).

- `FirebaseManager.publishTotalLP(int)`: transacción **set-if-absent** — escribe
  `equipos/{código}/containers/{id}/totalLP` solo si está vacío/0. Compartido con
  todo el equipo igual que antes.
- Respaldo: si en la primera lectura no hay contador `(N/M)`, se cuentan los LP
  (ILP) visibles de la lista y se fija ese número igual.

### 2. Al resetear el container, Z se borra para re-capturarse
- Nuevo `FirebaseManager.clearTotalLP()`: borra `totalLP` del container en Firebase
  (se propaga a todos los escáneres del equipo por el listener) y limpia la caché
  local en memoria (`teamTotalLP`, `lastScreenRemainingLP`). No hay Z en
  SharedPreferences.
- Se llama al resetear en `MainActivity.mostrarDialogoReset()` y en
  `FloatingDialogHelper.showResetDialog()`.
- Al **iniciar un container nuevo** no hace falta borrar: el nuevo `containerId` no
  hereda `totalLP` y el listener ya pone Z en 0.

### 3. Badge del FAB en modo Total: "X/Z"
En modo **Total + Inbound** con equipo, el badge del botón flotante muestra
`X/Z` (p.ej. **24/50**): a la izquierda el total de pallets que llevamos entre
todos (X), a la derecha el total de pallets del container (Z). Si Z aún se
desconoce, muestra solo X. El toast/notificación siguen mostrando "Llevamos X
entre todos · faltan Y de Z".

## Sin cambios
X (pallets del equipo) e Y = Z − X (nunca negativo) igual que v5.34. Containers
secuenciales, código de equipo, sync de pallets/containers, eliminaciones,
Picking (cronómetro), Inventario, reglas Firebase, SDKs: intactos. Strings
ES/EN/ZH: 402 claves en los 3 idiomas (sin claves nuevas).

## Compilación
`BUILD SUCCESSFUL`. Badging: versionCode 65, versionName 5.35, minSdk 26,
targetSdk 28. **Compilado y verificado offline; NO probado en escáner físico.**
