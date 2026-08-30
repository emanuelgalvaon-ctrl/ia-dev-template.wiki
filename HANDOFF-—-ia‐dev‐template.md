# HANDOFF — ia-dev-template

## Contexto
Proyecto final del diplomado de IA aplicada al desarrollo: un backend FastAPI
(consulta del historial de transacciones LegacyPay) más un agente RAG basado en
ReAct, ambos funcionando con un Mock LLM local (sin API key ni cuota).
El código vive en `app/` (API) y `app/agent/` (agente), rama
`proyecto-final-Enmanuel_Galvao`. Útil para quien reciba el repo y quiera
entenderlo, correrlo o extenderlo sin fricción.

## Estado actual
- Funciona: GET /api/v1/transacciones (auth JWT, filtros, paginación por cursor,
  enmascarado de PAN) y el agente RAG ReAct con su Golden Set.
- No incluido: LLM real (usa Mock `:8001`), retriever sigue siendo lexical sin
  embeddings, no hay endpoint de creación de transacciones.
- CI corre: ruff → mypy → bandit → pytest (44 tests, 92% cobertura).
- Probado a mano: harness completo en verde + Golden Set del agente 3/3.

## Mejoras propuestas
1. Integrar LLM real (OpenAI/Claude) manteniendo el Mock para tests.
   Por qué: validar calidad semántica, hoy el Mock es determinístico.
   Por dónde: `app/agent/loop.py` (cliente) y `.env`. Esfuerzo: baja-medio.
2. Pasar el retriever a embeddings (RAG real) en vez de búsqueda lexical.
   Por qué: hoy falla ante sinónimos/reformulaciones.
   Por dónde: `app/agent/tools.py`. Esfuerzo: medio.
3. Limpiar artefactos de scope drift (ej. `schemas/transaction_create_request.py`).
   Por qué: evita malentendidos sobre el alcance real.
   Por dónde: `app/schemas/`. Esfuerzo: bajo.
4. Completar `docs/architecture/adrs/` y diagramas.
   Por qué: trazabilidad de decisiones. Esfuerzo: bajo.

## Recursos
- GitHub: https://github.com/emanuelgalvaon-ctrl/ia-dev-template
- Rama: `proyecto-final-Enmanuel_Galvao` · PR abierto → main
- README.md · AI_USAGE.md (decisiones con IA) · postmortem.md (lecciones)
- docs/prd/PRD.md · docs/architecture/adrs/ · docs/architecture/diagrams/
- docs/RUNBOOK_TROUBLESHOOTING.md · docs/MOCK_LLM_GUIDE.md