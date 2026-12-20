# Changelog

Formato basado en Keep a Changelog; versionado SemVer.

## [5.4.6] — 2026-12-20

Integra las correcciones de la revisión de errores aplicada a la línea
v5.2.0-pro. Los hallazgos que esta rama ya tenía resueltos de otro modo
(impresión nativa por `FacturaProAndroid`, listas que re-renderizan solo
filas con `renderXxxRows` para no perder el foco al buscar, nota propia en
el ajuste de inventario, validación de import y estado v4 con migraciones)
se mantienen sin cambios; se porteó lo que faltaba:

### Corregido
- **KPI «Por cobrar»**: calcula con `dueInvoices()+invoiceBalance()` (solo FE
  aceptadas con cliente y saldo pendiente); ahora coincide con el tile de
  la vista Pagos.
- **Mensaje sin saldos**: clave nueva `pg.noDue` (ES/EN); registrar un pago
  sin facturas pendientes ya no muestra la clave cruda.
- **`payLabel`/`catLabel`**: patrón de fallback real — si la clave de
  traducción no existe devuelve el valor crudo, nunca texto `pay.xxx`.
- **Conversión de pedidos web**: ignora líneas cuyo producto fue eliminado
  del catálogo y aborta con mensaje claro (`td.noProducts`) si el pedido
  quedó sin líneas válidas; antes fallaba con TypeError.
- **Fechas locales**: los 12 usos de `toISOString().slice(0,10)` (POS,
  formularios con fecha por defecto, nombres de respaldo/CSV) pasan a
  `dayKey()`, que formatea la fecha local; evita desfaces de un día cerca
  de medianoche en Costa Rica (UTC-6).
- **Edición bloqueada**: mensaje específico `inv.lockedEdit` al intentar
  editar una factura aceptada o enviada a Hacienda (antes el genérico de
  módulos no incluidos).
- **Versiones**: `branding.json` y manifest en `5.4.6` (versionCode 3,
  `android/VERSION_CODE`); pie de login actualizado de `v5.4.4` a `v5.4.6`.

## [5.4.0] — 2026-12-11

Segunda ola de mejoras (#23–#39 del plan de evolución). Todo sigue 100 % offline:
sin nuevos permisos de red ni servicios externos.

### Fiscal
- **Exoneraciones de IVA por línea (#23)**: tipo (catálogo oficial 01–11 + 99),
  número, institución por código, fecha y puntos exonerados por cliente;
  casilla "Exo" por línea en el editor de FE/NC/ND; `calcTotals` separa el
  monto exonerado y el IVA a cobrar; el XML v4.4 declara el impuesto pleno con
  el bloque `<Exoneracion>` dentro de `<Impuesto>`, `ImpuestoNeto` como parte
  no exonerada y `TotalExonerado` en el resumen. Validación en hgValidate y
  notas de verificación de etiquetas contra el XSD antes del go-live.
- **Outbox de envío (#24)**: cada envío registra estado `pendiente →
  aceptada/rechazada` con reintentos acumulados; insignia en la lista de
  facturas; exportación en lote del payload de Hacienda para el CLI
  (Ajustes → Datos → Exportar envío pendiente).
- **FE recibidas (#25)**: nuevo módulo con clave de 50 dígitos validada,
  emisor, fecha, total e IVA; tiles de crédito fiscal del período.

### Datos
- **Papelera (#30)**: clientes y productos borrados van a una papelera
  restaurable con purga automática a 30 días. Facturas y pagos siguen fuera
  (integridad fiscal).
- **Duplicados (#31)**: bloqueo de clientes con la misma identificación y
  productos con el mismo código al guardar.
- **Migraciones versionadas (#32)**: corredor `migrateState` en cadena
  (v2→v3→v4); el esquema del estado sube a v4 y es probado en CI.
- **Respaldo vinculado a la empresa (#33)**: los respaldos llevan `_meta`
  (empresa, versión, build) y la restauración advierte si el archivo pertenece
  a otra empresa; marca `lastBackupAt` para el centro de avisos.

### Negocio
- **Cobro SINPE (#26)**: número SINPE de la empresa en Ajustes; se imprime en
  facturas, cotizaciones, recibos y estados de cuenta, y se muestra en el
  cobro POS con pago SINPE.
- **Ciclo de compras con costo (#27)**: nuevo módulo Compras (COM): líneas
  producto/cantidad/costo, entrada de inventario con costo promedio
  ponderado, gasto opcional vinculado y reversa completa al eliminar.
  Valoración de inventario al costo (usa `cost`; si no hay, precio).
- **Stock comprometido (#28)**: cotizaciones abiertas/vencidas y pedidos
  nuevos/confirmados reservan mercadería; POS y inventario trabajan con
  disponible = físico − comprometido.
- **Listas de precio (#29)**: precio mayista por producto y cliente marcado
  como mayista; aplicado en POS y editor.
- **Etiquetas imprimibles (#35)**: plancha de etiquetas del catálogo filtrado
  (código, descripción, precio).

### Interfaz
- **Centro de avisos (#34)**: la campana agrega cartera vencida (+30 días),
  respaldo pendiente (>7 días o nunca) y planilla del mes sin registrar.
- **Accesibilidad (#36, parcial)**: `aria-label` en botones de icono
  (filas, editor, POS) y tamaño de fuente global (100/110/125 %) en
  Ajustes → Apariencia.

### Android
- **Modo kiosco (#37)**: autoarranque (`BOOT_COMPLETED`) para el dispositivo
  dedicado de caja e icono adaptivo (drawable-anydpi-v26).

### Calidad / build
- **XML de muestra en CI (#38)**: `scripts/gen_samples.js` genera FE/NC/ND/TE
  con el generador real y verifica clave, consecutivo, exoneración y
  resumen; la validación XSD corre en CI cuando la cache de esquemas existe.
- **Hash de build (#38)**: `build_html.py` inyecta el commit corto de git;
  visible en la barra lateral y en Ajustes → Acerca de.
- **White-labeling (#39)**: `branding.json` + `--branding` en el build;
  marca, vendor y título ya no están fijados en el código.
- Pruebas unitarias ampliadas: exoneración (5 casos) y migraciones (5 casos);
  32 pruebas en total.
- Versión unificada 5.4.0 (manifest, sidebar, Acerca de).

### Corregido
- **Cambio de contraseña en Ajustes (crítico)**: comparaba contra SHA-256 de 1
  ronda y todos los usuarios nuevos ya tienen PBKDF2 — el cambio siempre
  fallaba con "La contraseña actual no es correcta"; y al "funcionar" guardaba
  el hash degradado. Ahora usa `verifyPass` (soporta legacy y PBKDF2) y guarda
  el nuevo hash con PBKDF2. Verificado en navegador: cambio → logout → ingreso
  con la contraseña nueva.
- **XML Hacienda (crítico)**: `CodigoTarifaIVA` era fijo `08` (13 %) para toda
  línea gravada — con productos a 4/8/1/2 % el XML era rechazable y el
  `TotalDesgloseImpuesto` agrupaba todas las tarifas bajo 08. Nuevo mapa de
  códigos v4.4 (01=4, 03=1, 04=2, 07=8, 08=13) y un bloque de desglose por
  cada tarifa presente. `FechaEmision` se compone en UTC−6 real (antes horas
  del dispositivo con sufijo fijo −06:00) y `FechaEmisionIR` de NC/ND usa la
  fecha del documento referenciado. `PrecioUnitario` se redondea antes de
  calcular montos y el % de exoneración heredado de líneas viejas ya no
  contradice al total de la app.
- **Carrito POS (crítico)**: ignoraba la tarifa por producto y mostraba/cobraba
  13 % para todo; el tiquete sí la aplicaba. Ahora carrito y cobro usan la
  misma tarifa (verificado: producto a 8 % cobra ₡1 080 y no ₡1 130) y la
  etiqueta muestra el porcentaje real.
- **"Ventas POS de hoy" y cierre de caja**: comparaban con la fecha UTC; en
  Costa Rica (UTC−6) toda venta desde las 18:00 desaparecía del día. Ahora
  fecha local (`dayKey`).
- **KPI "Por cobrar"**: sumaba el total de las facturas a crédito sin restar
  abonos (quedaba inflado); ahora usa `invoiceBalance` igual que Pagos y
  Estados de cuenta.
- **Estados de cuenta**: los tiquetes/facturas al contado figuraban como
  "cargo" sin abono → deuda eterna por ventas ya pagadas. Solo el crédito
  genera cargo.
- **Importación de respaldo**: aceptaba cualquier JSON con 3 arrays y podía
  dejar el estado inservible (pérdida silenciosa). Ahora exige `company` y
  `seq`; si el estado local está dañado, se guarda una copia en
  `fo_app_v1_corrupt` antes de reiniciar.
- **XSS en avisos**: códigos de producto, cédulas y nombres de ruta llegaban
  sin escapar a `toast()`/`askConfirm()` (innerHTML) — escapados.
- Texto con marcadores literales ("₡{r}", "{n} productos") en Fidelidad,
  Tienda y Subsidios: `t()` → `tf()`; claves i18n faltantes
  (`gcat.insumos`, `pay.fidelidad`, `pos.ivaRate`, `pos.exento`) añadidas en
  es/en; etiqueta fija "IVA (13%)" ahora genérica; la ND ya no se muestra con
  signo negativo en listas; guard contra facturas eliminadas al guardar una
  ruta.
- Pendiente documentado (revisión externa): plazo de crédito editable en XML,
  botón STAG bloqueado por CSP, textos ES hardcodeados en respaldo CSV,
  indicador persistente de error de guardado y criterio de edición de
  rechazadas. 42 pruebas unitarias en verde.
- **Login confuso**: el campo "Usuario o email" mostraba `admin` solo como
  placeholder (texto de fondo), así que parecía lleno y el botón fallaba con
  "Ingresa usuario y contraseña". Ahora el último usuario usado se prellena
  de verdad al mostrar la pantalla de entrada (tras cerrar sesión, recarga y
  bloqueo por inactividad).
- El checkbox "Recordarme" era decorativo: nadie lo leía en el código. Ahora
  guarda/borra el último usuario en localStorage según su estado al iniciar
  sesión correctamente.
- **Recuperación de contraseña**: el enlace "¿Olvidaste tu contraseña?" era
  decorativo (no hacía nada). Ahora abre una confirmación y restablece la
  contraseña del usuario admin a `admin` **sin borrar datos**: clientes,
  facturas y productos se conservan. Resuelve el caso de un navegador con una
  contraseña anterior que ya no se recuerda, sin recurrir a la consola.
  4 pruebas nuevas de `resetAdminPass`: 40 en total.
- **Rescate por URL (`?reset=1`)**: abrir `index.html?reset=1` borra las claves
  de FacturaPro del navegador y recarga limpio (vuelve a `admin`/`admin`),
  quitando el parámetro de la URL. Funciona igual en GitHub Pages que en
  local y no requiere consola ni archivos extra — útil cuando en la página
  publicada quedó un estado o una versión anterior que bloquea el ingreso.
- **Marcador de versión**: el pie de la pantalla de entrada muestra la versión
  (p. ej. "· v5.4.4") para verificar de un vistazo qué versión está publicada
  en GitHub Pages.
- Texto de la pantalla de "Primer uso" actualizado: la credencial de fábrica
  es `admin`/`admin` (decía que no se publicaba contraseña por defecto).

### Cambiado
- **Credencial inicial `admin` / `admin`**: en instalaciones nuevas el usuario
  `admin` nace con la contraseña `admin` (PBKDF2-HMAC-SHA256 con sal
  aleatoria) y ya no se muestra la pantalla de "Primer uso". La pantalla queda
  como respaldo y los usuarios que ya tienen contraseña no se modifican.
  Documentado en README con la recomendación de cambiarla en
  Ajustes → Seguridad (mínimo 8 caracteres).

### Pendiente documentado
- Verificar etiquetas exactas de `Exoneracion` contra el XSD v4.4 con
  `scripts/xsd_validate_xml.py` antes de producción (el validador existe y
  los fixtures ya se generan en CI).
- El envío real requiere el firmador XAdES-EPES (iniciativa #9 del plan base);
  el outbox ya deja el estado y la exportación listos para ese momento.
- Accesibilidad completa (#36): contraste AA de la paleta y barrido de ARIA
  en vistas restantes.
