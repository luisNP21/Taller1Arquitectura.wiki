# Bono - Nueva funcionalidad

## Funcionalidad implementada: Búsqueda de productos
Se añadió una barra de búsqueda global que permite localizar productos por:
- Referencia
- Modelo
- Color
- Sexo (Hombre/Mujer)

Los resultados permiten:
- Visualizar modelo, sexo y referencia del producto.
- Seleccionar color, talla, requerimientos y observaciones.
- Agregar productos directamente al pedido desde la búsqueda.

---

## Cambios principales

### Vista de búsqueda
- Se creó la clase `BuscarProductosView` basada en **Class-Based Views (CBV)**.
- Se aplicó **LoginRequiredMixin** para restringir acceso a usuarios autenticados.
- Se aprovecharon consultas con `Q` para permitir búsqueda flexible (referencia, modelo, color, sexo).

### Plantilla de resultados
- Nueva plantilla `buscar_productos.html`.
- Hereda de `base.html` para mantener coherencia visual.
- Integra formularios de agregar a pedido como en las categorías.

### Limpieza y consistencia
- Se reorganizaron imports y código duplicado en `views.py`.
- Se reutilizaron listas globales de **COLORES** y **TALLAS**.
- Se mantuvo coherencia entre catálogo y búsqueda.

---

## Justificación de la funcionalidad
La búsqueda centralizada mejora la **experiencia del usuario**, ya que permite:
- Acceder rápidamente a un producto específico sin navegar por todas las categorías.
- Reducir tiempo de interacción en escenarios con un catálogo extenso.
- Mantener un flujo integrado: el usuario puede buscar, revisar y agregar al pedido en un solo paso.

---

## Justificación de los patrones aplicados

- **CBV + Mixins (Controladores/Presentación)**  
  Se eligió una vista basada en clase (`BuscarProductosView`) con `LoginRequiredMixin` porque facilita la reutilización y separación de responsabilidades (autenticación, renderizado, filtrado). Esto evita duplicar lógica en múltiples funciones.  

- **Normalización de modelos (Datos)**  
  El modelo `Zapato` se mantiene como única fuente de verdad. Gracias a consultas con `Q`, la búsqueda es flexible sin necesidad de estructuras adicionales o duplicación de datos.  

- **Template Inheritance (Presentación)**  
  `buscar_productos.html` hereda de `base.html`, lo cual asegura consistencia visual con el resto de la aplicación y simplifica el mantenimiento del diseño.  

En conjunto, estos patrones garantizan **mantenibilidad, escalabilidad y cohesión** entre búsqueda y catálogo.  

---


