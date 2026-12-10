# lake_sismico-aovivo
Pepiline medalhão de terremotos n Databricks

## Databricks Asset Bundle

O repositório é um bundle (`databricks.yml` + `resources/`). O job `lake_sismico` roda em serverless:
`bronze_usgs` e `bronze_emsc` em paralelo → `silver_usgs` → `silver_emsc` → `gold`.

```powershell
databricks auth login --host https://<seu-workspace>.cloud.databricks.com
databricks bundle validate
databricks bundle deploy -t dev
databricks bundle run -t dev lake_sismico
```

O ano ingerido é o parâmetro `ano` do job (padrão `2025`): `databricks bundle deploy -t dev --var="ano=2024"`.
