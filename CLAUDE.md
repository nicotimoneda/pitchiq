# PitchIQ

Informes tácticos de equipo sobre StatsBomb Open Data. Cada cifra del informe se ancla a una métrica calculada (grounding por citas). Web bilingüe ES/EN servida con FastAPI. **Solo localhost: no se despliega.**

## Comandos (uv)
```bash
uv run uvicorn app.main:app --port 8000 --reload   # web → http://localhost:8000
uv run pytest                                      # unitarios (sin red, LLM mockeado)
uv run pytest -m e2e                               # Playwright (antes: uv run playwright install chromium)
uv run python scripts/precompute.py --demo-data --jobs 6 --solo-faltan   # regenerar datos de equipos
uv run python scripts/precompute.py --equipos <slug>                     # informe LLM de un equipo
```
Tras regenerar datos con el servidor arrancado, ejecuta `touch app/main.py` para que se recargue.

## Mapa
- `src/pitchiq/metrics/` — presión, espacial 360, balón parado, ataque y jugadores.
- `src/pitchiq/agent/` — `dossier.py` (claves estables), `grounding.py` (verificar citas), grafo LangGraph y clientes LLM.
- `src/pitchiq/rag/` — glosario sin dígitos e índice Qdrant (`data/index/`, en .gitignore).
- `app/` — FastAPI, plantillas y `static/report/{teams,informes}/<slug>.json`.
- `scripts/publicacion.yaml` decide qué equipos se publican. La identidad visual está en `scripts/identidad_equipos.yaml`.
- Arquitectura: consulta `graphify-out/` antes de leer a ciegas.

## Reglas
- **Todo en metros y m².** StatsBomb mide en yardas, así que convierte en origen con `config.a_metros` y no cambies solo las etiquetas.
- El redactor LLM escribe `{metrica.clave}` y nunca dígitos. El RAG nunca aporta números.
- Backend LLM según el entorno: `PITCHIQ_LLM_URL`+`PITCHIQ_MODELO` > `ANTHROPIC_API_KEY` > CLI `claude -p`.
- Los tests con red llevan el marcador `network` y quedan excluidos por defecto. El LLM siempre va mockeado en los tests.
- Escudos oficiales prohibidos (son marcas): usa iniciales y colores del club.
- Al verificar la web con `content-visibility`, usa `textContent` y no `innerText`.
- Gráficas y colores: skill `dataviz`. UI: skill `ui-ux-pro-max`.
