# Reto técnico - High Garden Coffee

Análisis del consumo doméstico de café (1990–2019) + un asistente RAG sobre los resultados.

## Contenido

| Archivo | Qué es |
|---|---|
| `01_Analisis_High_Garden_Coffee.ipynb` | Análisis completo: limpieza, EDA, métricas (CAGR), clustering de mercados y forecasting con Prophet |
| `02_RAG_Coffee_Assistant.ipynb` | Bonus: asistente que responde preguntas de negocio sobre el análisis (RAG con embeddings + Llama 3.3 vía Groq) |
| `coffee_db.parquet` | Datos de origen |
| `knowledge_base.json` | Base de conocimiento que alimenta el RAG (la genera el notebook 1) |
| `requirements.txt` | Dependencias con versiones fijas |
| `Dockerfile` / `docker-compose.yml` | Entorno reproducible |

## Cómo ejecutarlo (Docker — recomendado)

Solo hace falta tener **Docker Desktop** instalado. No hay que instalar Python ni librerías.

1. **Configurar la API key de Groq** (para la parte generativa del notebook 2). Es gratis en
   https://console.groq.com. Copiar el ejemplo y pegar la key:

   ```bash
   cp .env.example .env
   # editar .env y poner: GROQ_API_KEY=gsk_...
   ```

2. **Levantar el entorno:**

   ```bash
   docker compose up --build
   ```

3. **Abrir JupyterLab** en el navegador: http://localhost:8888/lab?token=coffee
   (el token es `coffee`, ya viene configurado).

4. Abrir los notebooks y ejecutarlos con **Run All**. Recomiendo correr primero el `01_...`
   (genera `knowledge_base.json`) y luego el `02_...`.

5. Para apagar: `Ctrl+C` y `docker compose down`.
