# Nimrod Ryder
AI Engineer · Agents, Data & Evaluation

I build AI and data systems, and measure what they actually do.

## Work
- **[Holotype](https://holotype.science)**: a sealed benchmark that tests whether language-model agents can find hidden edits in a simulated fruit fly brain by running experiments, not by recalling papers. 360 scored agent runs on six sealed brains. Preprint (Dec 2026): [doi:10.5281/zenodo.24727443](https://doi.org/10.5281/zenodo.24727443). Code, registrations and records: [doi:10.5281/zenodo.24672881](https://doi.org/10.5281/zenodo.24672881).
- **[Eidolum](https://eidolum.com)** ([code](https://github.com/nimrodryder/eidolum)): a live platform that tracks 570,000+ public stock predictions from analysts and social media and scores them against real market data. FastAPI, PostgreSQL and React, with 42 scheduled jobs and 160+ tests in CI.
  - **[Eidolum MCP server](https://github.com/nimrodryder/eidolum/tree/main/mcp)**: five read-only tools that let an AI assistant query the scored predictions. [Demo video](https://nimrodryder.com/eidolum-mcp).
  - **[LLM classifier evaluation](https://github.com/nimrodryder/llm-classifier-eval)**: how often Eidolum's LLM prediction classifier is right, measured on 200 hand-labelled examples with a held-out test split. Putting the labelling guideline into the judge prompt raised accuracy from 75% to 89%; a larger model with the same prompt changed nothing measurable. Limits stated in the README.
  - **[Power BI dashboard](https://github.com/nimrodryder/stock-prediction-accuracy-powerbi)**: star schema, DAX measures and Power Query on a 25,000-prediction sample pulled from PostgreSQL with SQL.
  - **[n8n ETL workflow](https://github.com/nimrodryder/n8n-eod-prices-etl)**: Eidolum's nightly prices job rebuilt in n8n (REST API, validation, PostgreSQL load, retries, error logging) and checked row by row against the Python version.
- **[nimrodryder.com](https://nimrodryder.com)**: case studies for each project, plus an interactive rendering of the fruit fly brain's feeding pathway from the FlyWire connectome.

## How I work
Decide before looking. Audit my own claims. Keep the failures in the record.

## Also
Jiu Jitsu World Champion, 3× European Champion, 3× World Games gold medalist.

[Website](https://nimrodryder.com) · [Holotype](https://holotype.science) · [Eidolum](https://eidolum.com) · [LinkedIn](https://www.linkedin.com/in/nimrodryder) · [ORCID](https://orcid.org/0009-0001-7609-0810) · [Email](mailto:nimrodryder@gmail.com)
