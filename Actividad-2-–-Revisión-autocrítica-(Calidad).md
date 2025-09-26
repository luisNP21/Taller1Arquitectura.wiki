# Actividad 2 – Revisión autocrítica (Calidad)

A continuación evaluamos el proyecto frente a los **atributos de calidad** vistos en clase —**usabilidad, compatibilidad, rendimiento y seguridad**— indicando **qué ya cumple**, **qué mejoramos** en esta iteración (migración a CBV y orden de URLs), y **qué falta por invertir** (acciones priorizadas).

> Nota: En esta sección **no** abordamos patrones de diseño; eso se documentará en las actividades 3 y 4.

---

## 1) Resumen de mejoras aplicadas en esta entrega

* **Migración a Vistas Basadas en Clase (CBV)**: `LoginView`, `LogoutView`, `LandingView`, `CategoriasView`, `…`, `CargarQRView`, `VerStockView`, etc.

  * Beneficios: código más **mantenible**, separación clara de **HTTP methods**, fácil de **extender** con mixins como `LoginRequiredMixin`.
* **URLs ordenadas y consistentes** (`app1/urls.py`):

  * Rutas **específicas → generales**, nombres (`name="…"`) únicos y semánticos, rutas por **recurso** (p. ej., `zapatos/<int:pedido_id>/`).
  * Eliminamos duplicados y usos mixtos FBV/CBV en las mismas rutas.
* **Plantillas con estado del filtro conservado** (`ver_stock.html`):

  * Evitamos lógica de request dentro del template (p. ej., `request.POST.getlist()`), y pasamos **valores seleccionados** desde la vista al contexto, mejorando **usabilidad** y **mantenibilidad**.
* **Lectura de PDF sin dependencias nativas**:

  * Sustitución de `pdf2image` + Poppler por **PyMuPDF (fitz)** en `CargarQRView`.
  * Beneficio: **compatibilidad** entre equipos (reduce instalaciones del sistema) y mejor **rendimiento** en render de páginas.

---

## 2) Usabilidad

### ¿Qué ya cumple?

* **Flujo claro de usuario**: login → landing → categorías → carrito → pedido → QR → stock.
* **Mensajes de feedback** con `django.contrib.messages` (éxito/error en creación de clientes, generación de pedido, actualización de estados, etc.).
* **Catálogo por tarjetas** (`categorias.html`) con botones consistentes y rutas legibles.
* **Filtros de stock** con preservación de selección (checkboxes y selects regresan marcados), y contador **“Número Total de Zapatos”**.

### Mejoras aplicadas

* **CBV + contextos explícitos**: vistas como `VerStockView` generan un contexto claro (`referencias`, `modelos`, `selecciones_*`), y el template se simplifica.
* **Manejo de errores de CSRF**: vista `csrf_failure` con plantilla dedicada para mensajes más entendibles.

### Inversión pendiente (prioridad)

* Formularios con **ayuda contextual** y validaciones visibles (client-side ligeras + server-side).
* **Componentes reutilizables** (fragmentos de template) para tarjetas de categoría, tablas y formularios.
* **Paginación** en listados largos (stock y pedidos) para mejorar lectura.

---

## 3) Compatibilidad

### ¿Qué ya cumple?

* **Requerimientos claros** en `requirements.txt` con versiones fijadas.
* **Evitar dependencias nativas**: uso de **OpenCV** (detector QR) y **PyMuPDF** para PDFs; ya no exigimos Poppler en cada máquina.
* Archivos estáticos servidos con `{% static %}` (plantillas listas para `collectstatic`).

### Mejoras aplicadas

* **Sustitución de `pdf2image` por `fitz`**: reduce fricción de instalación entre Windows/macOS/Linux.
* Limpieza de imports y dependencias redundantes en `views.py`.

### Inversión pendiente (prioridad)

* Añadir **tests de smoke** en CI (mínimos) para asegurar que el stack corre en entornos limpios.
* Revisión de **encoding/regionalización** (formatos de fecha/hora y moneda si aplica).

---

## 4) Rendimiento

### ¿Qué ya cumple?

* **Consultas eficientes** en listados clave: `Pedido.objects.select_related('cliente')` reduce N+1.
* **Generación de PDFs** con ReportLab (no “capturas” del HTML): coste controlado y predecible.
* **Detección QR** con `cv2.QRCodeDetector` y “**multi**-decode” para leer varios códigos por página.

### Mejoras aplicadas

* **Render de PDF con fitz a pixmap** (DPI controlado) antes de pasar a OpenCV; evita procesos externos.
* Filtros de stock construidos con `QuerySet` y condiciones **opcionales** (solo filtra lo necesario).

### Inversión pendiente (prioridad)

* **Índices** en modelo `Zapato` sobre campos de filtro (`referencia`, `modelo`, `estado`, `talla`, `color`) para acelerar `WHERE`.
* **Paginación** y/o **lazy-loading** en stock/pedidos.
* Medir y, si es necesario, comprimir imágenes QR generadas.

---

## 5) Seguridad

### ¿Qué ya cumple?

* **Autenticación obligatoria** con `LoginRequiredMixin` en vistas internas.
* **CSRF** habilitado y manejado (token en formularios + vista de error).
* **Mensajes** y redirecciones controladas (sin exponer trazas sensibles al usuario final).
* **Validación del upload**: aceptamos *solo* imágenes o PDF en `CargarQRView`, con manejo de errores si el archivo no es válido.

### Mejoras aplicadas

* Endurecemos el parser del QR (sanitización básica del JSON, manejo de excepciones) y **no confiamos** ciegamente en el contenido del código QR.

### Inversión pendiente (prioridad)

* **Permisos por rol** (p. ej., staff/admin para rutas de inventario y cambios de estado).
* **Límites de tamaño** y extensión en uploads (configurar `DATA_UPLOAD_MAX_MEMORY_SIZE`, validadores del `Form`).
* **CSP/Seguridad HTTP** (cabeceras como `SECURE_*`, `X-Content-Type-Options`, `X-Frame-Options`), sobre todo en despliegue.
* **Constraints en modelos** (Choices estrictos para `estado`, `sexo`; `unique_together` para claves naturales; `validators`).

---

## 6) Dónde está cada cosa (mapeo rápido)

* **Usabilidad**: `categorias.html`, `ver_stock.html` (filtros persistentes), mensajes en múltiples vistas (`CrearClientesView`, `GenerarPedidoView`, `CargarQRView`), `csrf_failure`.
* **Compatibilidad**: `requirements.txt`, uso de **fitz** en `CargarQRView`, `static` en plantillas.
* **Rendimiento**: `PedidoListView` (`select_related('cliente')`), filtros condicionales en `VerStockView`, render eficiente de PDF/QR.
* **Seguridad**: `LoginRequiredMixin` en vistas internas, CSRF tokens en formularios, validación/try-except en upload y parsing QR.

---

## 7) Priorización de inversión (quick wins → estratégicas)

1. **Quick wins**

   * Paginación en **stock** y **pedidos**.
   * Índices en campos de filtro de `Zapato`.
   * Validadores de archivo (tipo y tamaño) en `QRFileUploadForm`.

2. **Medio plazo**

   * Permisos/roles (p. ej., `django-guardian` o permisos de `Group`).
   * Constraints y `choices` en modelos para evitar estados inválidos.

3. **Estratégico**

   * Tests (unit y de integración básicos) y CI.
   * Endurecimiento de cabeceras de seguridad y configuración de despliegue.

---

### Conclusión

Con la migración a **CBV** y el **orden de URLs**, ya avanzamos en **mantenibilidad** y **consistencia** del proyecto. Eliminamos una dependencia nativa (Poppler) mejorando **compatibilidad** y **rendimiento** para el equipo. La **usabilidad** se fortaleció con feedbacks y filtros persistentes. Para cerrar la brecha hacia un nivel “bien desarrollado”, recomendamos invertir en **permisos por rol**, **paginación/índices**, **validaciones/constraints** y **seguridad de despliegue**.
