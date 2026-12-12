# FacturaPro

Sistema de **facturación electrónica y punto de venta** para Costa Rica, en un único archivo HTML (`index.html`), con acabado profesional **metálico** (oro / gunmetal / plata / bronce) y **APK Android** incluido.

> Proyecto educativo/demo. Los datos son **ficticios** y se generan localmente; **sin conexión real** con el Ministerio de Hacienda ni con ningún servicio de facturación.

## Contenido

| Archivo | Descripción |
|---|---|
| `index.html` | App completa: dashboard, POS, inventario, clientes, reportes, contabilidad, POSMOVI AI, login (v5.2.0-pro) |
| `dashboard.html` | Dashboard ejecutivo independiente con el mismo tema |
| `apk/FacturaPro.apk` | APK firmado, listo para instalar en Android 7.0+ |
| `android/` | Proyecto Android (wrapper WebView, sin Gradle) |
| `scripts/` | Scripts de build reproducibles |
| `src/` | Código fuente separado (CSS, i18n, Hacienda, app); se une en un solo HTML con `python3 scripts/build_html.py` |

## Características de la app

- Facturas FE / TE / NC / ND con totales de IVA estilo Costa Rica (₡ CRC)
- **Códigos CABYS**: campo por producto con sugerencias del catálogo oficial (BCCR/Hacienda v vigente); el código se hereda a las líneas de factura/cotización y sale impreso en el PDF
- **Hacienda v4.4 · modo pruebas**: genera XML conforme al XSD oficial (FE/TE/NC/ND) con clave de 50 dígitos y consecutivo de 20, validación offline de requisitos, payload para la API de recepción y script CLI (`scripts/hacienda_stag.py`) para token → envío → consulta en STAG. Ver `docs/HACIENDA.md`
- Punto de venta con carrito, métodos de pago (efectivo, tarjeta, SINPE Móvil) y stepper de cantidades
- Inventario con alertas de stock, clientes con saldos, reportes con gráficos SVG propios
- Bilingüe ES/EN, impresión de documentos formateada, datos en `localStorage`
- Identidad visual metálica: sidebar gunmetal, acentos oro cepillado, tarjetas de módulos en acero/cobre/latón/platino

## Instalar el APK

1. Copia `apk/FacturaPro.apk` a tu teléfono y ábrelo.
2. Acepta la instalación de "apps desconocidas" (es un APK firmado por el proyecto, no de Play Store).
3. Busca el icono dorado **FacturaPro**. Funciona 100% offline; los datos quedan en el dispositivo.

## Compilar el APK desde cero

```bash
bash scripts/build_apk.sh
```

El script descarga solo las herramientas necesarias (build-tools 34 y platform-33 de `dl.google.com`, ~130 MB) y compila **sin Gradle ni Android SDK instalados**:

```
El HTML distribuible se regenera desde `src/` antes de empaquetar (`scripts/build_html.py`, ya integrado en build_apk.sh). Pipeline del APK:

ecj (compilación Java sobre JRE) → d8 (DEX) → aapt2 (recursos+assets)
→ zip (classes.dex) → zipalign → apksigner (firma)
```

- **Solo Linux o WSL**: el script descarga herramientas `-linux` y usa `/tmp`; en Windows, ejecútalo dentro de WSL.
- **En cada release**: sube `android/VERSION_CODE` (o exporta `VERSION_CODE=N` antes de compilar); si el versionCode no crece, Android no instalará el APK como actualización.

Requisitos: JRE/JDK 17+, `curl`, `unzip`, `python3` (con Pillow para el icono), `keytool`.

> **Nota de seguridad:** el keystore de firma **no se publica en el repositorio** (`*.keystore` en `.gitignore`). En el primer build el script genera `android/release.keystore` local con passphrase aleatoria guardada en `android/.keystore.pass` (permisos 0600, sin versionar). Para CI o producción define `FACTURAPRO_KEYSTORE` y `FACTURAPRO_STOREPASS`.

## Estructura del proyecto Android

```
android/
├── AndroidManifest.xml                  # package com.designsoft.facturapro, minSdk 24, targetSdk 34
├── src/com/designsoft/facturapro/MainActivity.java   # WebView offline + puente nativo (impresión y descargas)
├── res/drawable/ic_launcher.png         # icono dorado metálico (generado con scripts/gen_icon.py)
├── res/values/strings.xml
├── assets/www/index.html                # copia generada por el build (sin versionar)
└── VERSION_CODE                         # versionCode del próximo release (VERSION_CODE lo sobreescribe)
```

## Demo web (GitHub Pages)

El proyecto funciona sin backend: basta con abrir `index.html` en el navegador. Si activas **Settings → Pages** del repositorio, la app queda publicada en `https://<usuario>.github.io/facturapro/`.

## Acceso inicial

La app incluye una **credencial inicial `admin` / `admin`** para entrar de inmediato:

- **Usuario `admin`, contraseña `admin`**: asignada automáticamente en el primer arranque; ya no aparece la pantalla de "Primer uso".
- **¿Olvidaste tu contraseña?**: el enlace en la pantalla de entrada restablece la contraseña a `admin` (pide confirmación) **sin borrar tus datos**: clientes, facturas y productos se conservan.
- La contraseña se guarda con **PBKDF2-HMAC-SHA256 (10 000 iteraciones) y sal aleatoria** por usuario; nunca en texto plano. Cámbiala en **Ajustes → Seguridad** antes de uso real (mínimo 8 caracteres).
- **Instalaciones anteriores a v5.3.0**: al iniciar sesión se pide definir una contraseña nueva (cambio forzado).
- Tras **5 intentos fallidos** el ingreso se bloquea 30 s (se duplica en cada intento extra, máx. 5 min).
- La **sesión expira a las 8 horas** y se cierra tras **10 minutos de inactividad**.
- Si prefieres empezar de cero: **Ajustes → Restablecer** (dentro de la sesión) borra los datos y la app vuelve a la credencial inicial `admin` / `admin`.
- La app arranca **vacía**: sin clientes, productos ni facturas de ejemplo. La empresa se configura en Ajustes.
- Consulta el análisis completo en [SECURITY.md](SECURITY.md).
