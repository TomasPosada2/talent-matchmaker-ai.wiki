# Future Work

## Para cerrar el proyecto (Sprint 8)

| Issue | Qué falta | Por qué importa |
|---|---|---|
| [#74](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/74) | Aviso de privacidad y autorización del candidato (Ley 1581) | Sin esto no se pueden procesar CVs reales |
| [#68](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/68) | Pruebas de aceptación con reclutadores reales | Confirmar que el ranking coincide con el criterio humano |
| [#77](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/77) | Desplegar en un servidor con HTTPS | Hoy corre en local |
| [#78](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/78) | Copia de los backups fuera del servidor | Si se pierde el servidor, se pierden datos y backups |
| [#70](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/70) | Retrospectiva y traspaso | Cierre del proyecto |

## Después del proyecto (backlog priorizado)

| Prioridad | Issue | Mejora |
|---|---|---|
| P1 | [#79](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/79) | Paginar la lista de candidatos (límite de escala en ~5.000 perfiles) |
| P1 | [#80](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/80) | Ranking con IA en segundo plano y con cuota por recruiter |
| P1 | [#81](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/81) | Exportar rankings a CSV y PDF desde el dashboard |
| P1 | [#82](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/82) | Estado del candidato: tiempo de contratación y embudo |
| P1 | [#83](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/83) | Prueba de punta a punta automática en CI |
| P2 | [#84](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/84) | Pool de conexiones a PostgreSQL |
| P2 | [#85](https://github.com/TomasPosada2/talent-matchmaker-ai/issues/85) | Bloqueo de login en la base de datos, para varias réplicas de la API |

## Ideas a más largo plazo

- Llevar el agente más allá de la preselección: proponer entrevistas y
  seguir a cada candidato hasta la contratación.
- Comparar el ranking del agente con las decisiones reales de contratación
  para medir su precisión con el tiempo.
