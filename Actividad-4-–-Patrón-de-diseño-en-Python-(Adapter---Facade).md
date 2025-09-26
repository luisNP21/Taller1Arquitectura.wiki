
# Patrón de diseño en Python 
Objetivo: aislar y simplificar la lectura/decodificación de códigos QR (desde PDF o imagen) para que el resto del sistema no dependa de librerías concretas, sea más fácil de probar y de mantener.

## 1) Problema detectado (antes)

* La vista que carga QRs hacía demasiadas cosas: leer archivos, renderizar PDFs a imágenes, detectar y decodificar QRs, limpiar/parsear JSON y construir la respuesta HTML.
* Estaba fuertemente acoplada a librerías específicas (PyMuPDF/Fitz para PDF y OpenCV para QR).
* Cambiar de librería o estrategia implicaba modificar la vista.
* Dificultaba la prueba unitaria y la evolución del código.

## 2) Decisión de diseño

Se aplicaron dos patrones complementarios:

* Adapter: encapsula la detección/decodificación de QR detrás de una interfaz estable. Hoy usa OpenCV; mañana podría cambiarse por pyzbar o incluso un servicio externo sin tocar el resto del sistema.
* Facade: provee un punto de entrada único y simple que, dado un archivo (PDF o imagen), devuelve una lista normalizada de payloads QR en JSON. La fachada decide si tratar el archivo como PDF o imagen, hace la conversión a “frames” y coordina al Adapter para la decodificación.

## 3) Estructura propuesta

* Un “servicio” de QR (la fachada) que:

  * Soporta PDF e imágenes.
  * Orquesta la lectura, la limpieza y el parseo de los datos.
  * Devuelve un formato uniforme (id, referencia, modelo, talla, sexo, color).
* Un “adaptador” de detección que:

  * Expone métodos para decodificación múltiple y única.
  * Internamente usa la librería elegida (p. ej., OpenCV).
* La vista se limita a orquestar: invoca al servicio, recibe los datos y renderiza.

## 4) Uso en la vista (nivel conceptual)

* La vista recibe el archivo subido por el usuario.
* Llama a la fachada con el nombre y los bytes del archivo.
* La fachada convierte el PDF a imágenes (o toma la imagen), llama al Adapter para decodificar QR y entrega una lista de objetos con los campos esperados.
* La vista usa esos datos para buscar los zapatos en la base, mostrarlos y permitir el cambio de estado, sin saber “cómo” se decodificó el QR.

## 5) Justificación y mejoras

* Desacoplamiento: la vista ya no conoce detalles de Fitz/OpenCV.
* Sustituibilidad: cambiar la tecnología de decodificación no exige modificar el controlador ni las plantillas; solo se provee otro Adapter.
* Mantenibilidad: responsabilidades separadas y código más legible.
* Testabilidad: la fachada y el adaptador se pueden probar de forma aislada con dobles/mocks.
* Calidad:
* Usabilidad interna (DX): flujos más claros y simétricos.
* Compatibilidad: fácil incorporar nuevos formatos o decodificadores.
* Rendimiento: optimizaciones localizadas (p. ej., DPI de PDF) sin tocar vistas.
* Seguridad: sanitización y validación centralizada del JSON.


