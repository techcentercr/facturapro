# FacturaPro

Sistema de facturación para Costa Rica (comprobantes Hacienda v4.4) — 100 % estático: un solo `index.html` sin backend.

## Acceso inicial

- **Usuario:** `admin` · **Contraseña:** `admin`
- Cámbiala en **Ajustes → Seguridad** (mínimo 8 caracteres) antes de uso real.
- ¿Olvidaste la contraseña? En la pantalla de entrada, **"¿Olvidaste tu contraseña?" → Confirmar**: restablece `admin`/`admin` **sin borrar tus datos**.
- **Rescate total:** abre la app con `?reset=1` en la URL (p. ej. `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/index.html?reset=1`): borra el estado guardado y vuelve a `admin`/`admin`. Úsalo si el enlace de arriba no funciona o la página parece vieja.
- El pie de la pantalla de entrada muestra la **versión publicada** (p. ej. "· v5.4.4") — si no la ves, la página servida no es este `index.html`.

## Publicar en GitHub Pages

1. Sube `index.html`, `.nojekyll` y este `README.md` a la raíz del repositorio (Add file → Upload files).
2. **Settings → Pages**: Source **Deploy from a branch** · Branch **main** · Folder **/ (root)** → **Save**.
3. Espera 1–3 minutos. El sitio queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Notas:

- El repositorio debe ser **público** para usar Pages en el plan gratuito.
- `.nojekyll` hace que Pages publique los archivos directamente, sin el proceso Jekyll.
- Para verificar que la versión publicada es la nueva: el pie del login muestra **"· v5.4.4"** y el enlace "¿Olvidaste tu contraseña?" **abre un aviso de confirmación**.
