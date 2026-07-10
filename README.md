# Athena AI — Market Engine

## Project structure

```text
.
├── frontend/
│   └── src/
│       ├── components/
│       ├── features/{dashboard,sports,stocks,search,watchlist}/
│       ├── pages/
│       ├── services/
│       ├── hooks/
│       ├── types/
│       └── styles/
├── backend/
│   ├── app/
│   │   ├── api/routes/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   │   ├── data_collection/
│   │   │   ├── public_intelligence/
│   │   │   ├── statistical_intelligence/
│   │   │   ├── feature_engineering/
│   │   │   ├── prediction_engine/
│   │   │   ├── explainability/
│   │   │   └── accuracy/
│   │   └── workers/
│   └── tests/
├── database/{migrations,schema,seeds}/
├── docker/
└── docs/{architecture,api,data-sources,models}/
```
