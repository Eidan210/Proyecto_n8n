<div align="center">

<a href="https://eidan210.github.io/portafolio-junior/">
  <img src="docs/assets/banner.svg" alt="Preselección de candidatos" width="100%"/>
</a>

<br/>

![n8n](https://img.shields.io/badge/n8n-workflow-BE185D?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-3.5_Flash_Lite-BE185D?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-datos-BE185D?style=for-the-badge&logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-avisos-BE185D?style=for-the-badge&logo=gmail&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-bot_RR._HH.-BE185D?style=for-the-badge&logo=telegram&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-BE185D?style=for-the-badge&logo=javascript&logoColor=white)

**Automatiza la primera criba de un proceso de selección.**<br/>
Gemini evalúa la hoja de vida y n8n avisa al equipo de RR. HH.

[El problema](#el-problema) ·
[Tecnologías](#tecnologías) ·
[Funciones clave](#funciones-clave) ·
[Evidencias](#evidencias) ·
[Instalación y uso](#instalación-y-uso) ·
[Aprendizajes](#aprendizajes)

</div>

---

## Sobre el proyecto

Sistema que automatiza la primera criba de un proceso de selección. El candidato se postula desde un portal web con su hoja de vida en PDF; un flujo de **n8n** la hace evaluar con **Google Gemini** contra los requisitos de la vacante, guarda el resultado en **Google Sheets** y avisa por **Gmail** y **Telegram**. La decisión final siempre la toma una persona de RR. HH.

![Dashboard de RR. HH. con candidatos evaluados](docs/dashboard-rrhh.webp)

<img src="docs/assets/flow.svg" alt="Portal, validación en n8n, evaluación con Gemini, clasificación y avisos" width="100%"/>

## El problema

Cuando una empresa abre una vacante, Recursos Humanos recibe decenas o cientos de hojas de vida en PDF. Revisarlas a mano toma días y lo que el candidato escribe en el formulario no siempre coincide con su CV. Hace falta una primera evaluación rápida, objetiva y trazable que no quite al reclutador la última palabra.

## Tecnologías

| Tecnología | Para qué se usa |
| :--- | :--- |
| **n8n** | Orquesta todo: webhooks, validaciones, ramas por puntuación y envío de avisos (`n8n.json`, 39 nodos). |
| **Google Gemini** (`gemini-3.5-flash-lite`) | Lee el PDF, extrae experiencia, habilidades y nivel educativo, y calcula la compatibilidad 0-100. También es el modelo del agente de Telegram. |
| **Google Sheets** | Base de datos: hojas `Candidatos` (13 columnas) y `Vacantes` (5 columnas). |
| **Gmail** | Correo de confirmación con ticket al candidato y reporte HTML a RR. HH. |
| **Telegram** | Alerta a los reclutadores y bot con IA para consultar y decidir. |
| **HTML5, CSS3 y JavaScript** | Portal web de tres pantallas sin frameworks, con modo claro/oscuro. |

## Funciones clave

<img src="docs/assets/features.svg" alt="Postulación, evaluación con IA, avisos y gestión desde Telegram" width="100%"/>

<details>
<summary><b>Ver todas las funciones</b></summary>

- **Postulación con PDF:** formulario con arrastrar y soltar, validación de tipo de archivo y consentimiento de tratamiento de datos. Las vacantes del desplegable se leen en vivo de Google Sheets.
- **Validación y anti-duplicados:** n8n comprueba los 6 campos obligatorios, el consentimiento, que llegue el PDF y un token de seguridad. Si algo falla, o si el mismo correo ya aplicó a la misma vacante, detiene la ejecución con un mensaje explicativo.
- **Evaluación con IA:** Gemini devuelve un JSON estricto (experiencia, habilidades, nivel educativo, compatibilidad, resumen, preguntas de entrevista y observaciones), que un nodo de código limpia y valida.
- **Clasificación por compatibilidad:**
  - 🟢 **≥ 80 %:** revisión prioritaria.
  - 🟡 **60-79 %:** revisión manual.
  - 🔴 **< 60 %:** revisión secundaria.
- **Registro y avisos:** cada candidato recibe un ticket `TF-<año>-<ejecución>`, se guarda en Sheets y dispara tres avisos: correo al candidato, reporte con semáforo a RR. HH. y alerta por Telegram.
- **Dashboard de RR. HH.:** 5 indicadores (total, score promedio, analizados, aceptados, rechazados), filtros por vacante y estado, y búsqueda por nombre o ID.
- **Gestión de vacantes:** alta de vacantes con código generado automáticamente, y listado de las existentes.
- **Bot de Telegram con IA (*human-in-the-loop*):** un agente con memoria de conversación responde a `/pendientes`, `/candidato <ID>` o a lenguaje natural ("pasa a … a Contratado"). Consulta candidatos con una herramienta de solo lectura y, por instrucción del prompt, solo modifica la columna `Revision_RRHH`. También puede gestionar vacantes.

</details>

## Evidencias

| Portal de postulación | Gestión de vacantes |
| :---: | :---: |
| ![Formulario de postulación](docs/portal-postulacion.webp) | ![Gestión de vacantes](docs/gestion-vacantes.webp) |

> Las capturas se tomaron con el backend simulado y datos de ejemplo: los candidatos son ficticios y las vacantes son las del prompt del flujo.

### Flujo de la postulación

```mermaid
flowchart TD
    A["Portal web (index.html)"] -->|"POST con datos + PDF"| B["Webhook Postularse"]
    B --> C{"¿Datos, consentimiento, PDF y token válidos?"}
    C -- No --> X1["Detener con mensaje de error"]
    C -- Sí --> D["Buscar en Sheets: ¿correo + vacante ya existe?"]
    D -- Sí --> X2["Detener: duplicado"]
    D -- No --> E["Responder 200 al portal"]
    E --> F["Gemini analiza el PDF"]
    F --> G["Limpiar JSON + ticket TF-año-ejecución"]
    G --> H{"Compatibilidad"}
    H -- "≥ 80" --> I1["Revisión prioritaria"]
    H -- "60-79" --> I2["Revisión manual"]
    H -- "< 60" --> I3["Revisión secundaria"]
    I1 & I2 & I3 --> J["Guardar en Sheets (Candidatos)"]
    J --> K1["Gmail: confirmación al candidato"]
    J --> K2["Gmail: reporte a RR. HH."]
    K2 --> K3["Telegram: alerta"]
    L["Dashboard (dashboard.html)"] <-->|"Webhook DashBoard"| J
    M["Bot de Telegram + agente Gemini"] <-->|"Herramientas de Sheets"| J
```

### Pruebas realizadas

| Caso | Qué se probó | Resultado esperado |
| :---: | :--- | :--- |
| TC-01 | Perfil afín a la vacante | Score ≥ 80, guardado en Sheets, correos y alerta en Telegram |
| TC-02 | Perfil poco afín | Score < 60, queda como revisión secundaria sin borrarse |
| TC-03 | Mismo correo a la misma vacante | El segundo registro se rechaza como duplicado |
| TC-04 | Envío sin PDF | El formulario y n8n bloquean el envío |
| TC-05 | `/pendientes` en Telegram | Lista de candidatos sin revisar |
| TC-06 | "Pasar a Contratado" desde Telegram | Se actualiza la celda `Revision_RRHH` |
| TC-07 | Dashboard | KPIs y filtros calculados con los datos de Sheets |

<details>
<summary><strong>Modelo de datos (Google Sheets)</strong></summary>

**Hoja `Candidatos`:** `ID_Candidato`, `Nombre`, `Correo`, `Telefono`, `Vacante`, `Experiencia`, `Habilidades`, `Nivel_Educativo`, `Score_Compatibilidad`, `Estado`, `Fecha_Postulacion`, `Observaciones_IA`, `Revision_RRHH`.

**Hoja `Vacantes`:** `Vacante`, `Código`, `Tecnologías`, `Experiencia`, `Nivel_Mínimo`.

**JSON que devuelve Gemini:**

```json
{
  "experiencia_anios": 2,
  "habilidades": ["Python", "Django", "PostgreSQL", "Git"],
  "nivel_educativo": "Técnico en Programación",
  "compatibilidad": 85,
  "resumen_perfil": "…",
  "preguntas_entrevista": ["…"],
  "observaciones": "…"
}
```

El prompt prohíbe usar género, edad, fotografía, nacionalidad u otras características personales protegidas, y obliga a priorizar lo que dice el PDF sobre lo declarado en el formulario. Los prompts completos están en los nodos `Analyze document1` y `AI Agent2` de [`n8n.json`](n8n.json).

</details>

## Instalación y uso

**Requisitos:** n8n (Docker, `npx n8n` o n8n Cloud), una URL pública hacia tu n8n (por ejemplo, [ngrok](https://ngrok.com/)), y cuentas de Google AI Studio, Google Cloud (Sheets y Gmail) y Telegram.

1. **Clona el repositorio:**

   ```bash
   git clone https://github.com/Eidan210/Proyecto_n8n.git
   cd Proyecto_n8n
   ```

2. **Levanta n8n y expónlo:**

   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ngrok http 5678   # en otra terminal
   ```

3. **Importa el flujo:** en `http://localhost:5678`, crea un workflow y pega el contenido de [`n8n.json`](n8n.json). Después actívalo.

4. **Crea las credenciales** en *Settings → Credentials*:
   - **Google Gemini:** API key de [AI Studio](https://aistudio.google.com/).
   - **Google Sheets OAuth2:** con las APIs de Sheets y Drive habilitadas.
   - **Gmail OAuth2:** con el permiso `gmail.send`.
   - **Telegram:** token de @BotFather.

5. **Apunta todo a tus cuentas:**
   - En los nodos de Google Sheets, pon el **Document ID** de tu hoja.
   - En **Notificacion RRHH**, pon tu correo.
   - En **Enviar a Telegram**, pon tu **Chat ID**.
   - En `app.js`, `dashboard.js` y `nueva-vacante.js`, cambia `N8N_CONFIG.baseUrl` por tu URL pública.

6. **Abre el portal:**

   ```bash
   python -m http.server 8000
   ```

   - Postulación: `http://localhost:8000/index.html`
   - Dashboard: `http://localhost:8000/dashboard.html`
   - Vacantes: `http://localhost:8000/nueva-vacante.html`

```text
Proyecto_n8n/
├── index.html · app.js                     # Portal de postulación
├── dashboard.html · dashboard.js           # Dashboard de RR. HH.
├── nueva-vacante.html · nueva-vacante.js   # Gestión de vacantes
├── styles.css                              # Estilos (modo claro/oscuro, responsive)
├── n8n.json                                # Workflow completo para importar
└── docs/                                   # Capturas del README
```

## Aprendizajes

- **Orquestar servicios reales con n8n:** webhooks con respuesta inmediata al cliente y procesamiento posterior, ramas con `Switch` y manejo de errores con `Stop and Error`.
- **Pedir a un LLM salidas estructuradas y no confiar en ellas a ciegas:** el prompt exige JSON estricto, y aun así un nodo de código limpia los bloques de markdown y valida el resultado antes de guardarlo.
- **Diseñar con el humano en el centro:** la IA clasifica, pero solo una persona marca *Contratado* o *Rechazado*. Las consultas del agente de Telegram van por una herramienta de solo lectura y el prompt acota la escritura a esa columna.
- **Integrar frontend y automatización:** `fetch` contra webhooks, CORS, estados de carga y mensajes de error que explican qué revisar.
- **Cuidar la equidad del proceso:** el prompt excluye explícitamente las características personales protegidas.

<div align="center">
<br/>
<sub>Desarrollado por <b>Eidan Alexander Carreño</b> (<a href="https://github.com/Eidan210">@Eidan210</a>) · Campuslands · <a href="https://eidan210.github.io/portafolio-junior/">Ver mi portafolio</a></sub>
</div>
