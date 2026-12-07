# Sin Espacio · Prospección

App web para el celular: tareas del día (correos, seguimientos y WhatsApp), calendario con la pausa de fin de año y un toque para abrir cada correo o chat ya escrito.

- Los datos de los prospectos están cifrados en `data.enc.json` (AES-GCM, clave derivada de un PIN de 6 dígitos).
- Se publica con Cloudflare Pages desde la rama `main`, sin comando de build y con la raíz como carpeta de salida.
- Lo que se marca como hecho se guarda en el navegador del celular.
