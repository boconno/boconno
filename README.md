# Hi there 👋

I build personal data projects: pipelines that collect my own data (fitness, spending,
room activity), model it, and run around the clock on a Raspberry Pi at home. By day, I'm
an Analytics & BI Manager at the Associated Press.

Because the data is personal, each project is designed so the code can be public while the
data stays private.

## Projects

| Project | What it does | Built with |
|---|---|---|
| [whoop-pipeline](https://github.com/boconno/whoop-pipeline) | Pulls sleep, recovery and workout data from the WHOOP API, models it with dbt and charts it | Python, DuckDB, dbt, Dagster, Streamlit |
| [amex-pipeline](https://github.com/boconno/amex-pipeline) | Categorizes credit card spending from Plaid into daily, weekly and monthly tables | Python, Plaid, DuckDB, dbt, Dagster |
| [radar-activity](https://github.com/boconno/radar-activity) | Reads a mmWave radar to detect people in a room, no camera needed, and records it 24/7 | Python, pyserial, systemd |
| [insights](https://github.com/boconno/insights) | The platform layer over the pipelines: each metric defined once, served through one read-only API, with decisions written up as ADRs | Python, dbt, MetricFlow, DuckDB, FastAPI |
| [pipeline-monitor](https://github.com/boconno/pipeline-monitor) | A Mac app showing the health of every pipeline on the Pi, with no open ports | Python, pywebview, SSH |
| [blake.exposed](https://github.com/boconno/blake.exposed) | My personal site | HTML, Cloudflare Pages |

## How I build them

- **Synthetic data in the repo, real data never.** Sample data comes from seeded
  generators, so anyone can run the projects without an account.
- **Privacy is tested, not just promised.** Errors and logs never contain data values,
  and tests plant marker values to catch leaks.
- **Hardened deployment.** Each service runs as its own sandboxed systemd user on the Pi,
  with secrets in owner-only files and nothing exposed beyond the machine itself.
- **Decisions on record.** System-level choices are written up as architecture decision
  records, and every metric is defined once in a semantic layer that all screens share.
- **Guardrails on every commit:** gitleaks secret scanning and linting, with tests in CI
  for the pipelines.
