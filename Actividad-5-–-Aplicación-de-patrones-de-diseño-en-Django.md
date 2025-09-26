
## Patrones seleccionados

1. **Vistas basadas en clases (CBV) + Mixins (Controladores/Presentación)**
2. **Normalización de modelos (Capa de datos)**
 

---

## 1) CBV + Mixins (Controladores)

### Decisión

Migramos vistas funcionales a **Class-Based Views** y aplicamos **`LoginRequiredMixin`** en las vistas que requieren autenticación. Elegimos CBV porque encapsulan comportamiento común (GET/POST, validación, redirecciones) y permiten **composición** con mixins en lugar de herencias profundas o duplicación de lógica.

### Dónde se aplica

* Autenticación y navegación: `LoginView`, `LogoutView`, `LandingView`, `CategoriasView`.
* Catálogo/categorías: `ApacheHombreView`, `ApoloHombreView`, `AmakaHombreView`, `NauticoHombreView`, `BotaHombreView`, `CasualHombreView`, `ApacheMujerView`, `BotaMujerView`.
* Clientes / Carrito / Pedidos: `VerClientesView` (ListView), `CrearClientesView` (CreateView), `VerCarritoView`, `AgregarPedidoView`, `GenerarPedidoView`, `PedidoListView`, `PedidoZapatosView`.
* Operaciones sobre el carrito/pedidos: `EliminarPedidoView`, `EliminarTodoPedidoView`, `ActualizarPedidoView`.
* QR y stock: `CargarQRView`, `VerStockView`.

### Beneficios

* **Mantenibilidad**: menos código repetido; cada vista expresa una “intención” clara.
* **Seguridad**: con `LoginRequiredMixin` se asegura acceso autenticado donde aplica.
* **Evolución**: es sencillo extender (añadir paginación, permisos, formularios, etc.).
* **Pruebas**: los controladores tienen puntos de extensión (`get_context_data`, `form_valid`, `post`, etc.) que facilitan tests.

### Cambios en el repositorio

* `views.py`: migración de funciones → CBVs y adición de mixins.
* `urls.py`: uso de `.as_view()` y limpieza de rutas duplicadas.


---

## 2) Normalización de modelos (Datos)

### Decisión

Mantener entidades y relaciones **claras y normalizadas**: `Pedido` con FK a `Cliente`; `Zapato` con FK a `Pedido`. Esta estructura evita redundancia, favorece integridad y consultas eficientes.

### Dónde se aplica

* `Cliente` (entidad independiente).
* `Pedido(empleado, cliente, observaciones, …)` con **FK a `Cliente`**.
* `Zapato(referencia, modelo, talla, sexo, color, estado, …)` con **FK a `Pedido`**.

Además, se usan consultas optimizadas como `select_related('cliente')` en `PedidoListView`.

### Beneficios

* **Rendimiento**: menos “N+1 queries” (uso de `select_related`).
* **Consistencia**: una sola fuente de verdad por entidad; integridad referencial.
* **Evolución**: es fácil añadir estados extra o nuevas relaciones sin romper el modelo.

### Cambios en el repositorio

* Modelos ya estructurados (no fue necesario reescribirlos), pero se documenta su **uso normalizado** y se reforzó su explotación con `select_related`.

### Cómo verificar

* Listado de pedidos carga datos del cliente sin sobreconsultas.
* Flujo `GenerarPedidoView` crea el `Pedido` y asocia los `Zapato` con coherencia.

---


### Conclusión

Con la migración a **CBV+mixins** (controladores) y la **normalización de modelos** (datos), el proyecto ya implementa **al menos dos patrones de diseño de Django en partes diferentes de la arquitectura**, cumpliendo el requisito de la actividad. Además, tu base actual incluye **Template Inheritance** y un **URL Dispatcher** ordenado, lo que fortalece la mantenibilidad y escalabilidad del sistema.
