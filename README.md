# Curso PRL · Personal de oficinas (art. 19 Ley 31/1995)

Curso PRL de Previjob para el puesto de personal de oficinas, genérico para cualquier empresa cliente (código de curso `ofg`, PRL-OFG).

- Web: https://curso-prl-personal-oficinas.onrender.com
- Panel único de administración: https://curso-prl-taf-api.onrender.com/admin/?curso=ofg
- API compartida: curso-prl-taf-api (curso `ofg`)

Estructura: `src/m*.js` (contenido), `src/engine.js`, `src/template.html`. Generar con `cd src && python3 build.py` → `index.html`, `admin/index.html`, `course-meta.json` y `informacion-puesto-oficinas.pdf` (información del puesto para descargar en la entrega del art. 18).

## Juegos con código (Genially)
Un apartado puede llevar un juego de Genially (exportado como «HTML sin conexión»). El juego va en el propio repo, dentro de un iframe del curso, y **bloquea el test de autoevaluación de ese apartado
(y por tanto todo lo posterior) hasta que el alumno escribe el código que aparece al final del juego**. El código no está en el JS del navegador: lo valida la API compartida
(`POST /api/juego`) y esta guarda que el alumno lo ha superado (no se vuelve a pedir, ni en otro dispositivo).

Hoy: **apartado 0.1** (clave `0-0`) → `genially/leccion0/genially.html` («¿Derecho u obligación?»).

### Cómo añadir un juego nuevo
1. En Genially: Descargar → **HTML sin conexión** (opción de pago). Descomprime el ZIP en `genially/<nombre>/` (p. ej. `genially/leccion3/`) y borra la guía en PDF. El juego debe mostrar el código al terminar.
   (El `.gitignore` ya deja pasar `genially/**`, aunque haya png/jpg.)
2. En `src/m<N>.js`, en el apartado (el objeto de `L`) añade: `game:{src:"genially/<nombre>/genially.html",t:"Juego: título"},`.
   El juego sale **antes** de la autoevaluación de ese apartado. Clave del apartado = `<lección>-<apartado desde 0>`: lección 3, apartado 2 → `3-1`.
3. `cd src && python3 build.py`, commit y push del repo del curso.
4. Reimporta en la web única: `tools/importar.sh <carpeta> <ruta-de-este-repo> <id>` (copia también `genially/`), commit y push de `cursos-prl-previjob`.
5. Da de alta el código **en el servidor**: panel de administración → botón **🎮 Juegos** → curso, apartado (`3-1`), código → Guardar.
   (Alternativa: variable `JUEGOS_CODES` de la API, `{"ofg":{"0-0":"CODIGO"}}`; solo se usa para insertar códigos que aún no existen.)
6. Prueba con un alumno de prueba: código incorrecto → rechazado; correcto → test desbloqueado; luego bórralo (`DELETE /api/me`).
Mientras no haya código dado de alta para ese curso/apartado, el servidor no bloquea nada y el campo del código responde «no tiene juego configurado»: da de alta el código antes de publicar.

### Cambiar el código
Panel → 🎮 Juegos → ✏️ Editar → Guardar (el cambio es inmediato; quien ya lo superó no tiene que repetirlo). Recuerda cambiar también el texto que muestra el juego en Genially.

### Modo revisión
El juego se ve y el campo del código funciona (comprueba contra la API con el token de revisión), pero el test no se bloquea y no se guarda nada.

### Cambios del motor (engine.js / template.html) para reutilizarlo en otros cursos
`gOk/gameHTML/bindGame` + tarjeta `qc-<clave>` en `lesson()`, `api()` admite `o.headers`, `REVTOK`, y CSS `.gframe/.gcode/.gmsg` en la plantilla. Para otro curso, copia esos bloques.

### Límite conocido
El código se valida en el servidor, pero el propio juego de Genially lo muestra al final: alguien que abra el código fuente del juego (`genially.html`, datos en base64) podría leerlo. Es una barrera pedagógica, no de seguridad.
