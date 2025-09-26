# Patrón de Diseño en Python

## Patrón elegido: **Facade (Fachada)** y **Adapter**.

## Decisión
La vista de carga de QR mezclaba responsabilidades (leer PDF/imagen, convertir buffers, detectar múltiples QR, limpiar y parsear JSON). Esto hacía difícil testear y mantener.

- **Facade**: centralizamos toda la complejidad en `QRReaderFacade.extract_payloads(uploaded_file)`.
- **Adapter**: `ImageAdapter` transforma fuentes heterogéneas (PDF/imagen) a `np.ndarray` BGR para OpenCV.

## Implementación
- Módulo nuevo: `app1/services/qr_reader.py`
  - `QRReaderFacade`: método público `extract_payloads` → devuelve lista de `QRPayload`.
  - `ImageAdapter`: convierte PDF/imagen a `np.ndarray` BGR.
  - `QRPayload`: dataclass tipada con validación básica.

- Cambios en `views.py`:
  - `CargarQRView` ahora usa la fachada; se elimina lógica duplicada de parsing en la vista.

## Beneficios
- **Mantenibilidad**: menos acoplamiento, responsabilidades separadas.
- **Testabilidad**: podemos testear `QRReaderFacade` con PDFs/imágenes de prueba sin levantar Django.
- **Reutilización**: cualquier otra vista o tarea puede consumir `QRReaderFacade`.
- **Claridad**: la vista queda más corta y expresiva (Single Responsibility).
