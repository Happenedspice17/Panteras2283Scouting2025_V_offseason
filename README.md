<div align="center">

<img src="docs/assets/banner.svg" alt="Scouting 2025 Offseason" width="100%">

### App de scouting FRC 2025 (REEFSCAPE) que guarda cada partido en Google Sheets, con QR de respaldo

![Estado](https://img.shields.io/badge/estado-terminado_sep_2025-6b7280?style=for-the-badge)
![Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?style=for-the-badge&logo=google&logoColor=white)
![HTML](https://img.shields.io/badge/HTML_+_Tailwind-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Panteras](https://img.shields.io/badge/FRC-Panteras_2283-111?style=for-the-badge)

</div>

---

## 📑 Índice
- [Qué es](#-qué-es)
- [Inicio rápido](#-inicio-rápido)
- [Datos que registra](#-datos-que-registra)
- [Estructura](#-estructura)
- [Para Claude y otras IAs](#-para-claude-y-otras-ias)
- [Licencia](#-licencia)

## 🎯 Qué es
Formulario web para el offseason 2025 de Panteras 2283: el scouter llena partido, equipo y puntos; al enviar, los datos van a una hoja de Google por un Web App de Apps Script y se genera un **QR de respaldo** por si no hay Wi-Fi. También muestra la tabla de lo enviado, exporta y limpia datos.

```mermaid
flowchart LR
  S[Scouter] --> H[main.html<br/>formulario]
  H -- POST --> G[main.gs · doPost]
  G --> T[(Hoja 'Scouting Data')]
  H -- GET --> D[main.gs · doGet] --> H
  H -- sin red --> Q[QR de respaldo]
```

## 🚀 Inicio rápido
1. Crea una Google Sheet con una pestaña llamada **`Scouting Data`**.
2. *Extensiones → Apps Script*: pega el contenido de **`main.gs`** y guarda.
3. *Implementar → Nueva implementación → Aplicación web*: ejecutar como **Yo**, acceso **Cualquier usuario**. Copia la URL.
4. En **`main.html`** cambia `const SCRIPT_URL = "YOUR URL HERE";` por esa URL.
5. Abre `main.html` en el navegador (o publícalo) y empieza a registrar.

> La URL del Web App acepta datos de cualquiera que la tenga: no la publiques en un repo público.

## 📊 Datos que registra
| Fase | Campos |
|---|---|
| Identificación | fecha (auto), partido, número de equipo, iniciales |
| Autónomo | Coral L1–L4, Algae, comentarios |
| Teleop | Coral L1–L4, Algae, Processor, Algae en reef |
| Endgame | Deep / Shallow / DNC |
| Notas | comentarios generales |

## 🗂️ Estructura
```
main.html       formulario, tabla de datos y QR (Tailwind + qrcodejs por CDN)
main.gs         Apps Script: doPost guarda fila, doGet devuelve los datos
docs/assets/    banner del README
tools/mapa.py   mapa del repo para Claude (MAPA.md)
```

## 🤖 Para Claude y otras IAs
Lee [`MAPA.md`](MAPA.md) y [`CLAUDE.md`](CLAUDE.md). Proyecto terminado (último cambio 1 sep 2025).

## 📄 Licencia
Sin licencia publicada. © 2025 Carlos Emiliano Escamilla Garibay · Panteras 2283.
