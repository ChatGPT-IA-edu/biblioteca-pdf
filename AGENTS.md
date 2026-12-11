# Normas para agentes

Este repositorio es un **almacén** de PDF de la Biblioteca digital. Lo llena el bot que
mantiene la biblioteca; las fichas, la búsqueda y la web están en el repositorio
`ChatGPT-IA-edu/ChatGPT-IA-edu.github.io`, carpeta `biblioteca/`.

- **Solo se añade.** Un PDF subido no se reescribe ni se borra salvo que lo pida la autoría, que
  quien lo aportó lo retire del grupo con el botón del bot (lo borra el propio bot) o que
  cambie la licencia: el historial de git guarda todas las versiones y el repositorio
  crecería sin límite.
- **Nombre:** `<id>.pdf`, donde `<id>` es el número del mensaje en el tema 21753 del grupo.
- **Solo PDF con licencia que permita redistribuirlos** (la CC del propio documento manda
  sobre lo que diga su web; si el documento no dice nada, vale la de la web).
- **Tope: 800 MB por almacén** (GitHub Pages no publica sitios de más de 1 GB). Antes de
  añadir, si `du -s --exclude=.git` más el nuevo pasa de 800 MB, se crea el siguiente
  almacén (`biblioteca-pdf-2`, `-3`…) con este mismo README, AGENTS.md, `.nojekyll` y su
  `catalogo.json`, se activa Pages (rama `main`, raíz) y se sube allí. La web no cambia:
  cada documento guarda en su ficha la dirección completa de su PDF.
- `catalogo.json` lista los PDF de este almacén; se actualiza en el mismo commit que el PDF.
- `.nojekyll` evita que Pages procese los archivos con Jekyll.
