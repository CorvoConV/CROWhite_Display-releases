# CROWhite Display 0.5.0
- **Conexión por cable activada:** puerto serie en IO28/IO29 a 57 600 baudios, para el montaje en las impresoras. Compilado, sin probar con una Duet.
- **Pantalla Conexión:** muestra los contadores de errores del cable y los pines correctos. Antes hablaba del "conector UART", que es el que no hay que usar.
- **Ajuste fino con confirmación:** en Trabajo en curso, velocidad, flujo, ventilador de capa y altura Z se confirman con un solo diálogo al dejar de tocar los botones. Compilado, sin probar en la pantalla.
- **Simulación con datos reales:** la parada y las respuestas a mensajes avisan de que no se han enviado. Antes salía "Parada de emergencia enviada" aunque la orden se rechazaba.
- **Parada:** el aviso "enviada" solo sale si la orden se ha entregado.
