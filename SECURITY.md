# Seguridad — FacturaPro (v5.3.0, diciembre 2026)

Revisión de seguridad realizada sobre `index.html` (app) y `dashboard.html`. La aplicación es un
archivo estático sin backend: los datos viven en `localStorage` del navegador o del WebView del APK.
Ese modelo define el alcance de lo que la seguridad puede (y no puede) lograr aquí.

## Hallazgos y acciones

### 1. Autenticación ficticia — CRÍTICO → CORREGIDO
**Antes:** el login aceptaba *cualquier* usuario y contraseña (`bindLogin` creaba la sesión sin
validar nada), el formulario venía precargado con `admin / admin` y la ayuda de la pantalla lo
anunciaba abiertamente.

**Ahora:**
- Base de usuarios real (`S.users`) en el estado, con usuario inicial `admin`.
- Contraseña guardada como **hash SHA-256 con sal aleatoria de 16 bytes por usuario**
  (`sha256hex(sal + contraseña)`), nunca en texto plano.
- SHA-256 implementado en JS puro (sin dependencias y sin requerir `crypto.subtle`,
  que no está disponible en WebView sobre `file://`). Verificado contra vectores de prueba
  estándar (`"abc"` → `ba7816bf…`) y contra la salida de Node `crypto`.
- **Cambio de contraseña** en **Ajustes → Seguridad**: exige la contraseña actual, mínimo
  8 caracteres y confirmación; genera una sal nueva al actualizar.
- Credenciales precargadas eliminadas del formulario; la sesión se invalida en migración y el
  campo de contraseña se limpia tras cada ingreso.

### 2. Mensaje de error uniforme — MEDIO → CORREGIDO
Usuario inexistente y contraseña incorrecta producen **exactamente el mismo mensaje**
("Usuario o contraseña incorrectos"), para no revelar qué credencial falló ni permitir
enumerar usuarios.

### 3. Validación de versiones de estado — ALTO → CORREGIDO
`load()` e importación de respaldo solo aceptaban estados `v:2`; un estado `v:3` era descartado y
**reemplazado por la semilla vacía** (pérdida de datos silenciosa tras actualizar). Ahora ambos
aceptan `v:2` y `v:3` con migración automática (añade usuarios, invalida sesiones antiguas sin
usuario, conserva todos los datos).

### 4. Inyección HTML (XSS) — AUDITADO SIN VECTORES DIRECTOS
Las 34 asignaciones `innerHTML` de la app se revisaron una por una:
- Todo dato de entrada de usuario (nombres de clientes/productos, notas, búsquedas, chat del
  asistente) se inserta mediante `esc()` (escape de `& < > " '`).
- Las interpolaciones restantes son valores fijos del código (tipos de resultado, colores de
  leyenda, clases).
- El chat del asistente escapa la pregunta del usuario (`esc(q)`) y sus respuestas son texto
  generado por reglas, sin eco de la entrada.
- Riesgo residual: es **self-XSS** en la práctica — solo el propio usuario del dispositivo puede
  escribir datos en la app. No hay superficie multiusuario remota.

### 5. Dependencias externas — BAJO → DOCUMENTADO
Única dependencia externa: Google Fonts (`fonts.googleapis.com`) en `index.html` y
`dashboard.html`. No hay `fetch`/XHR ni otros recursos remotos: la app es 100% offline. Si el CDN
no responde, la app funciona con las fuentes de respaldo del sistema.

## Límites del modelo (importantes)

- La autenticación es **del lado del cliente**: protege contra acceso casual al dispositivo, no
  contra un atacante con acceso físico avanzado o que edite el estado del navegador. Para
  multiusuario real con servidor, se requiere backend.
- Los datos de `localStorage` no están cifrados. Recomendaciones: bloqueo de pantalla en el
  dispositivo, respaldos periódicos (Ajustes → Descargar respaldo) y almacenar el respaldo en
  ubicación segura.
- El keystore de firma **no está en el repositorio** (`*.keystore` ignorado por `.gitignore`): se genera
  localmente en el primer build (passphrase aleatoria en `android/.keystore.pass`, permisos 0600) o se
  inyecta por entorno (`FACTURAPRO_KEYSTORE` + `FACTURAPRO_STOREPASS`). Con el repo público no se puede
  firmar un APK falso que Android acepte como actualización.

## Credenciales y buenas prácticas

- Sin contraseñas por defecto publicadas: la contraseña de `admin` **se crea en el primer arranque** de la app.
- Contraseñas con **PBKDF2-HMAC-SHA256 (10 000 iteraciones) + sal aleatoria por usuario**; el respaldo JSON contiene solo el hash.
- **Bloqueo progresivo** del ingreso tras 5 intentos fallidos (30 s; se duplica en cada intento extra, máx. 5 min).
- **Sesión con expiración** (8 h) y **cierre por inactividad** (10 min).
- Instalaciones anteriores a v5.3.0: cambio de contraseña forzado en el primer ingreso tras actualizar.
- Si la olvidas: **Ajustes → Restablecer** borra los datos y la app vuelve al primer arranque.
