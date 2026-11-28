# Portal de preguntas anónimas – Seminario Pacto de Santidad

Página pública de envío de preguntas. Las preguntas se remiten a Google Apps Script y se guardan en una hoja de Google Sheets privada.

## Publicación
En GitHub, entra a **Settings → Pages** y configura:
- Build and deployment: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

Luego la página estará disponible en:
https://cristiannldm.github.io/pacto--de-santidad-preguntas/

## Privacidad
No subir ni guardar las preguntas en este repositorio. La hoja de cálculo debe permanecer con acceso restringido. El endpoint de Apps Script es público para permitir el envío de preguntas; no compartas el enlace de la hoja ni sus permisos de edición.

## Prueba
El formulario envía las preguntas mediante una petición de navegador `no-cors`. El navegador no puede leer la respuesta del servidor; por eso, después de una prueba, confirma que la pregunta haya aparecido como nueva fila en Google Sheets.
