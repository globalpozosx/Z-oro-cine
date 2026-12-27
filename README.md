# Z-oro-cine

Aplicación cinematográfica para eventos con galería, momentos cumbre, captura desde cámara, carga de archivos, registro de usuarios y simulación de compra.

## Arquitectura

- **Interfaz:** React compilado y servido como sitio estático.
- **Estado de sesión:** React state con persistencia local para usuario, momentos y galería.
- **Captura:** `MediaDevices.getUserMedia` y `MediaRecorder` para grabación real.
- **Carga:** selección de fotos y videos desde el dispositivo; límite de 250 MB y duración máxima de video de 60 segundos.
- **Eventos:** temporizador persistente y control de momentos cumbre.
- **Compra:** flujo local demostrativo con comprobante, sin cargos reales ni almacenamiento de datos bancarios.

## Ejecución

Servir el directorio desde cualquier servidor estático:

```bash
python3 -m http.server 4173
```

La cámara requiere HTTPS o `localhost` y permiso del navegador.
