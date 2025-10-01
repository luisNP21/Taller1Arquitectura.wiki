# Actividad 3 – Principio de Inversión de Dependencias (DIP)

**Objetivo:** desacoplar la vista `CargarQRView` de los detalles técnicos de decodificación de códigos QR, de modo que dependa de una **abstracción estable** y no de una librería concreta. Esto facilita reemplazar la tecnología usada para leer QRs (OpenCV, pyzbar, zxing, API externa) sin modificar la vista ni la lógica principal.

---

## 1) Problema detectado (antes)

- La vista `CargarQRView` dependía de `QRReaderFacade`, el cual **usaba directamente OpenCV (`cv2.QRCodeDetector`)**.  
- No existía una capa de abstracción: si cambiábamos la librería de QR, había que reescribir el `Facade` y posiblemente la vista.  
- La lógica de decodificación y la búsqueda en la base de datos estaban **mezcladas en la vista**.  
- Era difícil realizar **pruebas unitarias**, ya que siempre se dependía de OpenCV y de un archivo real con QR.  

---

## 2) Decisión de diseño

Se aplicó el **Principio de Inversión de Dependencias (DIP)**:

- Se creó una **interfaz abstracta** `QRReader` (contrato) con el método `decode()`.  
- Se implementó una clase concreta `OpenCVQRReader` que cumple con esa interfaz, pero ahora está aislada.  
- Se introdujo un servicio de alto nivel `QRService` que orquesta la lectura de archivos e invoca al `QRReader` inyectado.  
- La vista `CargarQRView` ya **no conoce OpenCV directamente**: solo sabe que existe un `QRService` que recibe un `QRReader`.  
- La implementación se carga dinámicamente desde `settings.QR_READER_CLASS`, lo que habilita un reemplazo fácil.

---

## 3) Estructura propuesta

- **`QRReader` (interfaz):** define `decode(image_or_bytes)`.  
- **`OpenCVQRReader` (infraestructura):** implementación concreta basada en `cv2.QRCodeDetector`.  
- **`QRService` (servicio de dominio):** se encarga de abrir PDFs o imágenes, orquestar el proceso y retornar una lista de payloads en formato uniforme (`dict`).  
- **`CargarQRView` (vista):** se limita a usar `QRService`. No sabe cómo se decodifican los QR ni qué librería está detrás.  

---

## 4) Uso en la vista (`CargarQRView`)

1. El usuario sube un archivo con QR (PDF o imagen).  
2. La vista carga la clase concreta configurada en `settings.QR_READER_CLASS`.  
3. Se instancia el servicio `QRService` con el `QRReader` inyectado.  
4. El servicio procesa el archivo, delega la decodificación al `QRReader` y retorna payloads.  
5. La vista usa esos datos para buscar zapatos (`id` o `referencia`) en la base de datos y renderizar la respuesta.  

---

## 5) Justificación y mejoras

- **Desacoplamiento:** la vista ya no está ligada a OpenCV.  
- **Sustituibilidad:** se puede agregar otro lector de QR (pyzbar, zxing, API REST) solo creando otra clase que implemente `QRReader`.  
- **Configurabilidad:** la implementación concreta se selecciona desde `settings`, no desde el código.  
- **Mantenibilidad:** cada clase tiene una única responsabilidad (SRP):  
  - `QRReader`: contrato  
  - `OpenCVQRReader`: infraestructura  
  - `QRService`: lógica de orquestación  
  - `CargarQRView`: interacción con el usuario  
- **Testabilidad:** en pruebas podemos inyectar un `FakeQRReader` o `MockQRReader` para simular QRs sin necesidad de imágenes reales.  
- **Escalabilidad:** fácil añadir validaciones, logs, métricas o soporte a múltiples implementaciones sin tocar la vista.

---

 Con este rediseño, la vista `CargarQRView` cumple el **Principio de Inversión de Dependencias**, porque ahora depende de una **abstracción (`QRReader`)** y no de una implementación concreta (`OpenCV`).
