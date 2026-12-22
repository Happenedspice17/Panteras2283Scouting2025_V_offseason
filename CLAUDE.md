# Reglas para Claude

Respuestas a Charles: español de México, directas y cortas. README y docs: completos y profesionales, para quien los lea.

## Qué es
App de scouting FRC 2025 (REEFSCAPE) de Panteras 2283, offseason: `main.html` (formulario) envía a `main.gs` (Google Apps Script, `doPost`/`doGet`) que escribe en la pestaña `Scouting Data`. Proyecto terminado (sep 2025). No subas la URL real del Web App (`SCRIPT_URL`): el repo es público.

## Rutas: lee MAPA.md antes de explorar
`MAPA.md` es el mapa del repo (una línea por carpeta). Empieza por ahí y abre solo lo que la ruta indica; si el mapa no lo tiene, usa `grep`/`find` y agrega la ruta que faltaba:
- carpeta: `python3 tools/mapa.py <carpeta>` · archivo: `python3 tools/mapa.py <archivo>` (funciones o títulos con líneas) y lee solo ese rango
- dónde se define: `python3 tools/mapa.py def <nombre>` · quién lo usa: `python3 tools/mapa.py usa <texto>`

Tras crear, mover o borrar archivos corre `python3 tools/mapa.py` y sube `MAPA.md`. Si una tarea se repite y no tiene ruta, agrégala a la tabla de abajo.

## Trabajo completo
Charles no revisa GitHub: lo que entregues es lo que queda. Por eso:
- **Termina, no te detengas en el primer paso.** Una tarea acaba cuando el resultado existe y lo verificaste: corre el script, la prueba, el render o el export, lee la salida y arregla lo que falle antes de reportar.
- **Si algo falla, busca otra vía** (otro comando, otro script, otra fuente) antes de decir que no se puede. Di qué probaste.
- **Decide tú lo reversible** (nombres, carpetas, formato, el valor por defecto razonable) y di en una línea qué elegiste. Pregunta solo lo que cuesta dinero, se publica o no se puede deshacer.
- **PRs:** rama → commit → PR → espera los checks → si están verdes, haz merge tú (squash) y borra la rama. Si un check falla, arréglalo en la misma rama; no lo desactives.
- **Deja el repo mejor que como lo encontraste:** si falta una ruta, un script o una regla, o una está mal, arréglala en el mismo PR (tabla "Pide → Haz", `tools/README.md`, `MAPA.md`).
- **Cierra con el siguiente paso:** al reportar, di qué sigue; si es reversible y está dentro del repo, hazlo.


## Correr y probar
| Pide | Haz |
|---|---|
| ¿Dónde está algo? | `MAPA.md` → `python3 tools/mapa.py main.gs` |
| Probar | pega `main.gs` en Apps Script, implementa como Web App, pon la URL en `SCRIPT_URL` y abre `main.html` |
| Verificar antes del PR | `python3 tools/mapa.py` si moviste archivos |
