# Berrea
Una revista para pensar con flores, castillos y cabeza.
# Berrea | Landing page para colaboradores

Landing page de **Berrea**, una revista de pensamiento crítico con estética medieval revival. Es parte de mi trabajo de fin de grado (TFG).

La página explica el proyecto, enlaza al vídeo con toda la información y tiene un formulario para que la gente que quiera colaborar con textos para el número 1 (el jardín) pueda ponerse en contacto conmigo.

## Qué incluye

- Explicación del proyecto y de los movimientos sociales que caben en la revista.
- Tema del número 1: el jardín, con ideas para escribir.
- Vídeo informativo (enlace o incrustado).
- Formulario de colaboración con comprobación de mayoría de edad y texto de protección de datos (RGPD).
- Diseño responsive, con navegación accesible por teclado y respeto a `prefers-reduced-motion`.

## Tecnologías

- HTML y CSS, en un solo archivo (`index.html`).
- JavaScript básico para validar y enviar el formulario.
- Fuentes de Google Fonts: Grenze Gotisch y EB Garamond.
- [FormSubmit](https://formsubmit.co/) para enviar las respuestas del formulario por correo.

## Cómo personalizarla

Busca estos textos en `index.html` y cámbialos:

- `TU-ENLACE-AL-VIDEO`: enlace al vídeo (o descomenta la opción de YouTube incrustado).
- `[TU NOMBRE Y APELLIDOS]` y `[TU NOMBRE]`: en el texto legal y en el pie de página.
- `[FECHA...]`: fecha hasta la que se conservan los datos.
- Los colores y las tipografías están al principio del CSS, en el bloque `:root`.

## Formulario

Las respuestas llegan por correo gracias a FormSubmit. La primera vez que se envíe el formulario desde la web publicada, FormSubmit manda un correo de activación que hay que confirmar. Después de eso funciona con normalidad.

Nota: el formulario no funciona abriendo el archivo directamente desde el ordenador, hay que publicar la página.

## Publicarla con GitHub Pages

1. Sube `index.html` a este repositorio.
2. Ve a **Settings > Pages**.
3. En **Source**, elige la rama `main` y la carpeta `/ (root)`.
4. Guarda. En unos minutos tendrás el enlace de tu página.

## Protección de datos

Los datos del formulario se usan solo para gestionar las colaboraciones del proyecto y se conservan hasta que termine. El texto legal completo está en el propio formulario.

## Autoría

Proyecto de fin de grado de Rosaura Tirado.
