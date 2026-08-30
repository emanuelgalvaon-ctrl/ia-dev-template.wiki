Welcome to the ia-dev-template wiki!

1. Resumen 
- Qué es, contexto LegacyPay, doble track: API FastAPI (historial de transacciones) + Agente RAG ReAct.
- Estado: Release Candidate en proyecto-final-Enmanuel_Galvao.


2. Estructura del proyecto (árbol comentado) — sección central
app/                    ← Backend FastAPI (Track A)
  main.py               ← App + CORS + health + incluye routers
  mock_llm.py           ← Mock local de OpenAI (sin API key)
  routers/historial.py  ← GET /api/v1/transacciones (JWT + filtros + paginación cursor)
  schemas/historial.py  ← Modelos Pydantic de query params (desde/hasta/estado/page_size/cursor)
  services/historial_service.py ← Negocio: enmascarado PAN, paginación cursor
  repositories/historial_repo.py ← Datos en memoria, deterministas
  agent/                ← Agente RAG ReAct (Track B): loop, tools, logger
agent/                  ← Agente ReAct del módulo 4 (core + calculator + merchant_lookup)
tests/                  ← pytest (historial, agent, sanity, tools, transaction)
evals/eval_agent.py     ← Golden Set del agente RAG (3 casos deterministas)
docs/                   ← PRD, ADRs, diagramas (ERD, secuencia), guías nivelación
data/                   ← merchants_sample.json
scripts/                ← verify_setup.sh
.github/workflows/      ← CI (ruff → mypy → bandit → pytest)


3. Cómo correr en 5 min
- Setup: cp .env.example .env + uv sync
- Levantar Mock LLM (:8001) y backend (:8000)
- Ejemplo curl real a GET /api/v1/transacciones (con header JWT de test) y unos query params.


4. Cómo probar
- Harness completo (4 comandos del CI)
- Golden Set: uv run --frozen python -m evals.eval_agent
- Tests: uv run --frozen pytest


5. Cómo extender
- Mapa de "dónde va cada cosa" (nuevo endpoint → routers+schemas+services+repo; nueva tool del agente → app/agent/tools).
- Advertencia honesta: señalar que app/schemas/transaction_create_request.py es un artefacto didáctico de scope drift (no es código vivo — el POST no existe), para que quien reciba el repo no lo malinterprete.


6. Puntos de entrada a la doc
- Enlaces: docs/prd/PRD.md, docs/architecture/adrs/adr-0003-paginacion.md, docs/architecture/diagrams/, AI_USAGE.md, postmortem.md.