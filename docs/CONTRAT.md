# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☑ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (`S`, `PAY_PER_REQUEST`) |
| Clé S3 d'un fichier | `<job_id>/<filename>` (avec `filename` sécurisé via `secure_filename`) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "550e8400-e29b-41d4-a716-446655440000",
  "bucket": "uploads",
  "key": "550e8400-e29b-41d4-a716-446655440000/rapport.txt",
  "filename": "rapport.txt",
  "submitted_at": "2026-12-03T10:30:00+00:00"
}