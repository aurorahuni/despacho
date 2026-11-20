---
name: Formulario de contacto web con Web3Forms
description: >-
  Usar al conectar el formulario de contacto de una web estática (Cloudflare
  Pages u otra) a Web3Forms: crear la cuenta, sacar la clave, ponerla en el
  código, publicar y probar.
---
# Formulario de contacto con Web3Forms

Web3Forms recibe los envíos del formulario y los manda por correo a la cuenta. La clave de acceso es pública (va en el JavaScript de la web), pero no se escribe en el chat sin necesidad.

## Pasos
1. **Cuenta.** En https://app.web3forms.com/auth/login escribir el correo que recibirá los mensajes y pulsar «Continue with Email». La casilla de Cloudflare «Verify you are human» hay que pulsarla con clic real y esperar a que diga «Success!» ANTES de enviar; si no, sale «Please complete the verification to sending code» o «Failed to send verification code».
2. **Código.** Llega un código de 6 cifras al correo; caduca rápido y a veces el correo tarda. Lo más rápido: pedir el código y pasar enseguida la pantalla a la dueña del correo para que lo escriba ella. Si tras varios intentos sale «Failed to send», esperar unos minutos (límite por intentos) y empezar de cero con «Back».
3. **Formulario.** En «Create Your First Form» poner un nombre claro (p. ej. «Contacto <dominio>») y el dominio de la web. Al crear, sale la Access Key (UUID de 36 caracteres) en la página y en la URL `onboarding/setup?key=...`.
4. **Código de la web.** Respaldar antes los archivos (copia `.bak_<fecha>` del JS y del zip). Enviar por `fetch` a `https://api.web3forms.com/submit` (POST, JSON, `Accept: application/json`) añadiendo `access_key`, `subject` y `from_name` al cuerpo. Considerar éxito solo si la respuesta trae `success: true`; mostrar un mensaje de gracias en el idioma de la página y limpiar el formulario. Si falla, mantener un respaldo (p. ej. abrir `mailto:`). Comprobar con `node --check`.
5. **Prueba por API.** Un `curl` POST con la clave y asunto «PRUEBA ...» debe devolver `"success":true`. Pedir a la dueña que confirme que el correo de prueba llegó (mirar spam).
6. **Publicar.** Rehacer el zip sin los archivos `.bak_*` (Python zipfile, archivos en la raíz) y subirlo como nuevo deployment de producción en Cloudflare Pages sin tocar dominios ni DNS. Verificar que el JS publicado (con `?v=` para saltar caché) contiene `api.web3forms.com/submit`.
7. **Anotar** en las notas de sistemas: cuenta, nombre del formulario, deployment y respaldos.

## No hacer
- No usar un campo secreto de entorno para el código de verificación: el navegador no puede leerlo; usar formulario seguro o pasar la pantalla.
- No pulsar «Resend» muchas veces seguidas: bloquea los envíos.
- No cambiar dominios, DNS ni otros ajustes de la cuenta.
- No publicar sin respaldo previo.
