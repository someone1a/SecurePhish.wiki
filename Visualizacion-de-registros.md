# Visualizar registros de campañas

Cada intento de acceso a la página falsa se registra.

- Los registros se pueden visualizar en `/campaña/{nombre_de_campaña}`.
- También se guardan en archivos `.log` dentro del directorio `/logs`.

Información registrada:
- Email (o usuario) ingresado.
- Contraseña.
- Fecha y hora del intento.
- IP del visitante (opcional, según configuración).

---
