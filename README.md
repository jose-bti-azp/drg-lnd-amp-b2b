# Landing B2B · Ampollas Dr. Grandel

Landing para profesionales de la estética sobre Ampoule Selection y Ampoule Excellence de Dr. Grandel.

- Diseño alineado con la landing B2B de Timeless (jose-bti-azp/lnd-prof-grandel-tmls), que marca la pauta: el CSS común es el de Timeless; los estilos propios de ampollas van al final del bloque `<style>`.
- Ramas: `main` (publicación) y `beta` (trabajo del equipo y la diseñadora). Los cambios de beta pasan a main solo con la confirmación de Jose.
- Sin analítica, sin cookies y sin peticiones a terceros. Tipografías alojadas en `fonts/`.
- Dominio: https://ampoules.dr-grandel.es (GitHub Pages desde main, CNAME en el repo).

## Idiomas (ES · CA · EU)
- El castellano es el idioma por defecto y está escrito en `index.html`. Catalán y euskera están en `js/i18n.js` (objetos `ca` y `eu`).
- **El equipo solo edita el castellano.** Las traducciones las mantiene Claude: cuando ve cambios en beta, traduce los textos nuevos o cambiados a CA y EU (regla de Jose, 01/12/2026).
- Cada texto traducible lleva `data-i18n="clave"` (o `data-i18n-alt` / `data-i18n-aria`). No hace falta ponerlo en los textos nuevos: Claude lo añade al traducir. Al editar, conviene no borrar ese atributo de los textos que ya lo tienen.
- `js/i18n-es.json` guarda el castellano de cada clave tal como estaba al traducirla; sirve para detectar qué ha cambiado. No hay que tocarlo.
- Mientras un texto nuevo o cambiado no se haya traducido, en CA/EU puede salir el texto antiguo o el castellano.
- El idioma se elige con los botones ES · CA · EU de la cabecera, con `?lang=ca` / `?lang=eu` en la dirección, o se recuerda el último elegido en ese navegador.
- Los enlaces a las otras webs `*.dr-grandel.es` añaden `?lang=` automáticamente para mantener el idioma.
- Mensajes ya escritos de WhatsApp y asunto del email: en catalán para CA; en castellano para ES y EU.
- El aviso legal solo está en castellano.
