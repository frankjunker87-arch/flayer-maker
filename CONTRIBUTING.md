# Cómo contribuir

Gracias por querer mejorar **flayer-maker**. El proyecto es deliberadamente simple: toda la aplicación vive en `index.html`, con HTML, CSS y JavaScript puros, sin frameworks, dependencias ni paso de compilación.

## Probar tus cambios

1. Abre `index.html` directamente en el navegador, o sirve la carpeta con `python3 -m http.server` y entra a `http://localhost:8000`.
2. Llena cada sección del formulario (marca, título, servicio estrella, lista de servicios y bloques libres) y confirma que la vista previa se actualiza al instante.
3. Cambia los colores con el selector y también escribiendo un código hexadecimal.
4. Verifica las tres salidas: descarga en HTML, copiado al portapapeles e impresión / PDF.
5. Revisa el resultado en una ventana angosta (móvil) y en escritorio, y que ningún texto se salga del flyer.

## Criterios para un pull request

- Mantén el proyecto en un solo archivo y sin dependencias externas; si un cambio necesita una librería, explica por qué en el PR.
- Todo debe seguir funcionando 100% en local: no se envían datos del formulario a ningún servidor.
- Cuida la accesibilidad básica: etiquetas asociadas a sus campos, contraste suficiente y navegación con teclado.
- Describe en el PR qué cambiaste, cómo lo probaste y adjunta una captura si el cambio es visual.
- Cambios pequeños y enfocados se revisan más rápido que reescrituras completas.

## Ideas bienvenidas

Plantillas de flyer adicionales, exportación a imagen, guardar borradores en el navegador y mejoras de accesibilidad e impresión.
