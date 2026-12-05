# 📚 Tutorbot_Campus — Automatización de Tutorías en Telegram con n8n

Sistema de gestión y consulta de tutorías académicas automatizado con **n8n**, **Telegram Bot API** y **Google Sheets**. Incluye el módulo de **Coordinación Académica**, que genera el **Reporte de Tutorías por Materia** de la semana en curso y lo envía por Telegram al coordinador.

## 📑 Contenido

- [Objetivo](#-objetivo)
- [Arquitectura del flujo](#-arquitectura-del-flujo)
- [Formato del reporte](#-formato-del-reporte)
- [Requisitos y configuración](#-requisitos-y-configuración)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Cómo importar el workflow](#-cómo-importar-el-workflow)
- [Update: Examen #1](#-update-examen-1)
- [Evidencias](#-evidencias)

## 🎯 Objetivo

Facilitar el registro, seguimiento y consolidación de las solicitudes de tutoría académica del campus. La coordinación puede ver al instante qué materias concentran más demanda cada semana, sin revisar registros a mano.

## 🏗️ Arquitectura del flujo

El workflow de n8n tiene cinco nodos principales:

| # | Nodo | Función |
|---|------|---------|
| 1 | **Telegram Trigger** | Escucha los mensajes entrantes y captura `chatId`, el identificador del usuario (`telegram_user`) y el texto del comando. |
| 2 | **If** | Valida si el mensaje es la solicitud de reporte (`reporte` / opción del menú de Coordinación) y dirige el flujo a la consulta de datos. |
| 3 | **Google Sheets** | Lee los registros de tutorías agendadas/realizadas (documento `TutorBot_DB`, hoja `TUTORIAS`). |
| 4 | **Code in JavaScript** | Autoriza, filtra por semana, agrupa por materia y construye el mensaje (detalle abajo). |
| 5 | **Telegram → Send a text message** | Envía el resumen al chat del coordinador autorizado. |

**Detalle del nodo Code in JavaScript:**

1. Verifica que `telegram_user` coincida con el ID autorizado (`COORDINADOR_ID`).
2. Filtra las filas de `TUTORIAS` que pertenecen únicamente a la **semana actual**.
3. Agrupa por la columna `materia`, cuenta las tutorías de cada asignatura y calcula el acumulado general (`totalSemana`).
4. Construye el mensaje formateado para Telegram (`respuestaTelegram`).

## 📊 Formato del reporte

Cuando el coordinador solicita el reporte, el bot responde con esta estructura:

```text
📚 Resumen de Tutorías por Materia
----------------
🧮 Cálculo Diferencial: 1
💻 Programación Web: 1
📖 Algoritmos: 1
👤 Inglés Académico: 1
⚡ Física Electromagnética: 1
📊 Probabilidad - Preparación de examen: 1
----------------
📈 TOTAL SEMANA: 6
```

## 🛠️ Requisitos y configuración

Para ejecutar el workflow en una instancia local o en la nube de n8n:

1. **Instancia de n8n** en funcionamiento (por ejemplo, `http://localhost:5678`).
2. **Credencial de Telegram**
   - Crea un bot con `@BotFather` y copia el **Access Token**.
   - Configura la credencial **Telegram API** en n8n con ese token.
   - Envía `/start` al bot desde la cuenta del coordinador.
3. **Credencial de Google Sheets**
   - Conecta una cuenta de Google con acceso al documento `TutorBot_DB` y a la pestaña `TUTORIAS`.
4. **Variable de autorización**
   - En el nodo **Code in JavaScript**, define la constante `COORDINADOR_ID` con el ID numérico de Telegram del coordinador autorizado.

> ⚠️ **Seguridad:** nunca subas el token del bot al repositorio. Se guarda solo en la credencial de n8n. Revisa también que `workflow.json` no lo contenga antes de publicarlo.

## 📂 Estructura del repositorio

```text
Tutorbot_Campus/
├── workflow.json            # Exportación actualizada del flujo completo en n8n
├── screenshots/             # Capturas de evidencia del Examen #1
│   ├── 01_nodos_n8n.png
│   ├── 02_prueba_telegram_materias.png
│   ├── 02_prueba_telegram_tema.png
│   └── 03_google_sheets_tutorias.png
└── README.md                # Documentación técnica y guía de configuración
```

## 🚀 Cómo importar el workflow

1. Abre tu panel de n8n.
2. Crea un workflow nuevo y selecciona **Import from File** (o pega el contenido de `workflow.json`).
3. Asocia tus credenciales de **Telegram** y **Google Sheets** en los nodos correspondientes.
4. Guarda los cambios (`Ctrl + S`) y activa el workflow.

---

## 🆕 Update: Examen #1

### Funcionalidad agregada: Reporte de Tutorías por Materia

Se añadió al flujo de Coordinación Académica una opción que cuenta las tutorías de la semana actual por materia y envía el resumen por Telegram. Es una funcionalidad **de solo lectura**: consulta, filtra y consolida los datos de la hoja `TUTORIAS`, sin escribir ni modificar filas en Google Sheets.

### Lógica implementada

1. **Identificación y autorización**
   - Del evento de Telegram se extraen `telegram_user` y `chatId`.
   - El nodo Code compara el ID del remitente con `COORDINADOR_ID`. Si coincide, marca `autorizado: true` y permite generar y enviar el reporte.
2. **Filtrado por semana actual**
   - El nodo Google Sheets lee la hoja `TUTORIAS` de `TutorBot_DB`.
   - El nodo Code evalúa las fechas y conserva solo las del rango de la semana en curso (del lunes hasta el final de la semana), descartando el resto.
3. **Agrupación y total semanal**
   - Se recorre cada fila filtrada leyendo la columna `materia`.
   - Los conteos se acumulan en el objeto `resumenMaterias` y se suma el contador general `totalSemana`.
4. **Construcción y envío del mensaje**
   - El código arma `respuestaTelegram` con el encabezado `📚 Resumen de Tutorías por Materia`, el separador, el listado de materias con su cantidad y el cierre `📈 TOTAL SEMANA: [total]`.
   - El nodo **Send a text message** usa `{{ $json.chatId }}` como destino y `{{ $json.respuestaTelegram }}` como contenido.

### Paso a paso realizado

1. **Verificación del ID de Telegram y del bot**
   - Se consultó el ID numérico del coordinador en Telegram con `idbot`.
   - En `@BotFather` se ejecutó `/mybots` para identificar el bot activo y obtener su token desde **API Token**.
2. **Autorización en el nodo Code**
   - Se actualizó `COORDINADOR_ID` con el ID del coordinador para que la validación devolviera `autorizado: true`.
3. **Validación de datos y consolidación**
   - Se comprobó la lectura de la hoja `TUTORIAS` y la ejecución del nodo Code, verificando que se generaran `resumenMaterias`, `totalSemana` y el texto `respuestaTelegram`.
4. **Configuración del envío en n8n local (`localhost:5678`)**
   - En **Send a text message** se configuraron `Chat ID` (`={{ $json.chatId }}`) y `Text` (`={{ $json.respuestaTelegram }}`).
   - Se actualizó el **Access Token** en la credencial de Telegram de n8n con el token del bot y se guardó la credencial.
5. **Activación del chat y pruebas**
   - Se abrió la conversación con el bot y se envió `/start` para establecer la sesión.
   - Se guardó el workflow y se ejecutaron las pruebas de los nodos para validar el flujo de datos y el formato del reporte.

## 📸 Evidencias

**Entregables del repositorio**

- `workflow.json`: exportación del flujo actualizado en n8n.
- `README.md`: documentación completa con la sección `Update: Examen #1`.

### Captura 1: Flujo completo conectado en el canvas de n8n

*Panorámica del flujo en n8n con los cinco nodos conectados: `Telegram Trigger`, `If` (validación del comando de reporte), `Get row(s) in sheet` (lectura de la hoja `TUTORIAS`), `Code in JavaScript` (autorización, filtro semanal y consolidación por materia) y `Send a text message` (envío del reporte al coordinador).*

![Canvas de n8n con el flujo completo conectado](screenshots/01_nodos_n8n.png)

### Captura 2: Prueba en Telegram

*Conversación con el bot `TutorBot Asesorías` en Telegram. Primero el menú de materias disponibles y luego el flujo guiado: selección de la materia (Algoritmos), del tema a trabajar (Preparación de examen) y solicitud de la fecha en formato `YYYY-MM-DD`.*

![Menú de materias disponibles en el bot de Telegram](screenshots/02_prueba_telegram_materias.png)

![Flujo de selección de materia, tema y fecha en Telegram](screenshots/02_prueba_telegram_tema.png)

### Captura 3: Google Sheets (`TutorBot_DB` → `TUTORIAS`)

*Hoja `TUTORIAS` con los registros que lee el flujo. Este requerimiento solo lee, filtra por semana y consolida los datos existentes: no escribe ni modifica filas en Google Sheets.*

<!-- Descomenta cuando agregues la captura a screenshots/:
![Hoja TUTORIAS](screenshots/03_google_sheets_tutorias.png)
-->
