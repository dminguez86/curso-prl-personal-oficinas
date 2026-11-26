# Curso PRL · Personal de oficinas (art. 19 Ley 31/1995)

Curso PRL de Previjob para el puesto de personal de oficinas, genérico para cualquier empresa cliente (código de curso `ofg`, PRL-OFG).

- Web: https://curso-prl-personal-oficinas.onrender.com
- Panel único de administración: https://curso-prl-taf-api.onrender.com/admin/?curso=ofg
- API compartida: curso-prl-taf-api (curso `ofg`)

Estructura: `src/m*.js` (contenido), `src/engine.js`, `src/template.html`. Generar con `cd src && python3 build.py` → `index.html`, `admin/index.html`, `course-meta.json` y `informacion-puesto-oficinas.pdf` (información del puesto para descargar en la entrega del art. 18).
