# Revisión v5.33 (versionCode 63)

## Modo Inventario — un solo escáner

### 1. Marcado manual = detección automática + siguiente ubicación
En "📍 Ubicaciones en pantalla" (modo Inventario), al marcar manualmente el
checkbox de una ubicación ahora se **guarda igual que una recogida detectada
automáticamente**: se publica con `FirebaseManager.publicarRecogida(ubicación, SKU, total)`,
exactamente el mismo camino que usa la detección de "éxito" de transferencia.
Como consecuencia, el recuadro verde **avanza a la "Siguiente ubicación"** y el
auto-scroll lleva la lista hasta ella.

- Guardia `marcadoAuto[]`: cuando el updater pinta los checks según Firebase no
  se vuelve a publicar (evita bucles). Solo el toque del usuario publica.
- Funciona con **un solo escáner** (persistencia offline de Firebase refleja la
  escritura local de inmediato) y mantiene la **compatibilidad con 2 escáneres**
  (si hay compañero, ve el marcado por el equipo).

### 2. Lista congelada + botón "Nueva lectura"
- Al capturar las ubicaciones (con el scroll automático existente), la lista se
  **congela** (`ubicacionesCongeladas`). Reabrir el overlay la reutiliza sin
  releer la pantalla, así **no se borra lo ya marcado**.
- Botón **"🔄 Nueva lectura"** (reutiliza `pt_nueva_lectura`, ya en ES/EN/ZH)
  dentro del overlay: descarta la lista congelada y vuelve a leer con scroll.

## No se tocó
Containers, código de equipo, sync de pallets/containers, eliminaciones, conteo,
detección WMS inbound/picking, firebase_reglas.json, UpdateChecker, applicationId,
firma, SDKs. Picking sin cambios. Strings: 400 por idioma (sin claves nuevas).

## Validación
- Compilado con Gradle 8.7 / Java 17 (assembleDebug OK).
- Badging: versionCode 63, versionName 5.33, minSdk 26, targetSdk 28.
- **Verificado lógicamente / compilado offline. NO probado en escáner físico**
  (iData 50, Android 9, API 28, sin GMS).
