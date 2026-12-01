# Landing B2B · Ampollas Dr. Grandel

Landing para profesionales de la estética sobre Ampoule Selection y Ampoule Excellence de Dr. Grandel.

- Diseño alineado con la landing B2B de Timeless (jose-bti-azp/lnd-prof-grandel-tmls), que marca la pauta: el CSS común es el de Timeless; los estilos propios de ampollas van al final del bloque `<style>`.
- Ramas: `main` (publicación) y `beta` (trabajo del equipo y la diseñadora). Los cambios de beta pasan a main solo con la confirmación de Jose.
- Sin analítica, sin cookies y sin peticiones a terceros. Tipografías alojadas en `fonts/`.
- Dominio: https://ampoules.dr-grandel.es (GitHub Pages desde main, CNAME en el repo).

## Idiomas (ES · CA · EU)
- El castellano es el idioma por defecto y está escrito en `index.html`. Catalán y euskera están en `js/i18n.js` (objetos `ca` y `eu`).
- Cada texto traducible lleva `data-i18n="clave"` (o `data-i18n-alt` / `data-i18n-aria` para atributos). La clave une el texto del HTML con su traducción.
- **Si cambias un texto en castellano, cambia también su traducción en `js/i18n.js`** (busca la clave). Si no, en CA/EU seguirá saliendo el texto antiguo.
- Un texto nuevo sin `data-i18n` se verá en castellano en los tres idiomas hasta que se añada su clave y su traducción.
- El idioma se elige con los botones ES · CA · EU de la cabecera, con `?lang=ca` / `?lang=eu` en la dirección, o se recuerda el último elegido en ese navegador.
- Los enlaces a las otras webs `*.dr-grandel.es` añaden `?lang=` automáticamente para mantener el idioma.
- Mensajes ya escritos de WhatsApp y asunto del email: en catalán para CA; en castellano para ES y EU.
- El aviso legal solo está en castellano.
