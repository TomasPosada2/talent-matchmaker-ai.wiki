# Architecture

Arquitectura de Talent Matchmaker AI al Sprint 8 (octubre de 2026). Todo corre
con Docker Compose. El detalle técnico completo está en
[`docs/architecture.md`](https://github.com/TomasPosada2/talent-matchmaker-ai/blob/main/docs/architecture.md)
del repositorio.

## Vista general

```mermaid
flowchart TB
    subgraph ING[Ingesta de CVs]
        direction LR
        GM[Gmail<br/>OAuth2] --> LI[Listener<br/>cada 60 s] --> AV[ClamAV<br/>antivirus] --> EX[Extracción<br/>PDF · DOCX · OCR] --> PE[Perfil con evidencia<br/>validado con schema]
        AV -. infectado .-> X[Descartado]
    end

    subgraph DATOS[Datos y operación]
        direction LR
        DB[(PostgreSQL<br/>perfiles · cuentas · vacantes)] -.- OPS[Backup diario · purga por retención<br/>Prometheus · alertas]
    end

    subgraph USO[Uso por el recruiter]
        direction LR
        U([Recruiter]) --> UI[Dashboard<br/>+ asistente flotante] -->|HTTPS| API[API REST<br/>JWT · roles · cuotas]
        API --> AG[Agente de ranking]
        API --> AS[Asistente]
        AG <--> CL{{Claude}}
        AS <--> CL
    end

    ING -->|perfiles| DATOS
    DATOS <-->|consultas| USO

    style X fill:#f8d7da
    style DB fill:#d1ecf1
    style CL fill:#fff3cd
```

Reglas que atraviesan todo el sistema:

- **Nada se inventa.** Cada campo del perfil guarda la cita textual del CV de
  donde salió; si no está en el CV queda en `null`.
- **El texto de un CV es dato, nunca instrucción.** Las herramientas de la IA
  lo marcan como no confiable y detectan intentos de *prompt injection*.
- **Solo el dashboard se publica a internet** (HTTPS con Caddy). La API, la
  base de datos y ClamAV quedan en la red interna de Docker.

## Cómo funciona el agente de ranking

El agente compara a los candidatos contra una vacante siguiendo el patrón
*Pensamiento → Acción → Observación*. Claude decide qué consultar, pero **solo
puede afirmar que un candidato cumple un requisito si la herramienta
`verificar_evidencia` encontró la cita en su CV**; lo que no tiene evidencia
queda en `requisitos_sin_evidencia`.

```mermaid
sequenceDiagram
    autonumber
    actor R as Recruiter
    participant D as Dashboard
    participant A as API
    participant AG as Agente<br/>agent.py
    participant C as Claude
    participant T as Herramientas<br/>agent_tools.py

    R->>D: Elige una vacante y pulsa "Generar ranking"
    D->>A: POST /rankings (vacante + JWT)
    A->>AG: rankear_candidatos(vacante, perfiles de PostgreSQL)
    AG->>C: Reglas del sistema + vacante

    loop Pensamiento → Acción → Observación (máximo 8 turnos)
        C-->>AG: Pensamiento + herramienta a usar
        AG->>T: consultar_perfiles o verificar_evidencia(candidato, requisito)
        Note over T: Reintenta hasta 3 veces si falla<br/>Marca el texto del CV como no confiable<br/>Detecta prompt injection
        T-->>AG: ¿tiene evidencia? + cita textual
        AG-->>C: Observación
    end

    C-->>AG: Ranking final en JSON
    Note over AG: 1. Lee el JSON (tolera texto alrededor)<br/>2. Confianza = requisitos con evidencia ÷ total<br/>3. Valida contra el schema
    AG-->>A: Ranking + pasos registrados + tokens y costo
    A--)R: Correo "Ranking listo" (Gmail)
    A-->>D: Ranking
    D-->>R: Puntaje, confianza y evidencia por requisito
```

Cada paso queda en el log en formato JSON, para poder auditar por qué un
candidato quedó en su posición. Un ranking de 21 candidatos contra 4
requisitos tarda unos 80 segundos y cuesta unos 0,18 USD. Sin llave de
Anthropic se puede usar el **modo demostración**, que hace coincidencia
textual local, sin IA y sin costo.

## Cómo funciona el asistente

El asistente es el botón **💬 Asistente** abajo a la derecha del dashboard.
Sigue el mismo principio que el agente, pero responde preguntas libres y
solo tiene herramientas de lectura: no puede modificar ni borrar datos.

```mermaid
flowchart LR
    P[Pregunta en el<br/>panel flotante] --> API[POST /chat<br/>cuota diaria · límites]
    API --> C{Claude decide}
    C -->|herramienta| T[buscar_candidatos<br/>ver_candidato<br/>verificar_requisito<br/>listar_vacantes<br/>estadisticas_candidatos]
    T -->|datos + cita del CV| C
    C -->|respuesta con email_id y evidencia<br/>máximo 6 pasos| R[Panel<br/>sin enlaces ni imágenes]
```

Si un dato no existe lo dice, y se niega a opinar sobre edad, género u otras
características personales.

## Componentes

| Capa | Módulos | Sprint |
|---|---|---|
| Entrada | `gmail_auth`, `gmail_inbox` (filtro `GMAIL_QUERY`, paginación), `email_polling` + `run_listener`, `email_detector` (bandeja simulada) | 1, 5, 8 |
| Ingesta | `attachment_handler`, `malware_scanner` (ClamAV por red), `text_extractor` (PDF/DOCX/OCR), `profile_structurer`, `schema`, `pipeline` | 1–5, 7 |
| Datos | `profile_repository`, `job_template_repository` (PostgreSQL) | 5 |
| Ranking | `vacancy_structurer`, `agent`, `agent_tools`, `demo_ranking`, `ranking_exporter` | 3, 4, 6, 8 |
| Asistente | `chatbot` | 8 |
| API | `api` (FastAPI), `auth` (JWT, roles, bloqueo de login), `email_notifier` | 5, 7 |
| Dashboard | `dashboard/` (login, candidatos, rankings, vacantes, analítica, administración, asistente flotante) | 6, 7, 8 |
| Privacidad y operación | `privacy` (supresión, retención), `observability` (métricas, alertas), backups, Docker Compose, CI | 7 |

Las limitaciones conocidas y el backlog pendiente están en el
[README](https://github.com/TomasPosada2/talent-matchmaker-ai#limitaciones-conocidas)
y en los [issues](https://github.com/TomasPosada2/talent-matchmaker-ai/issues).
