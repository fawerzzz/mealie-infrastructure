# Mealie Infrastructure

Развёртывание [Mealie](https://github.com/mealie-recipes/mealie) (менеджер рецептов) в Kubernetes по GitOps-схеме: Helm chart, автоматическая синхронизация через ArgoCD, HTTPS с автоматическими сертификатами, мониторинг доступности в Grafana.

## Что внутри

- **Приложение**: Mealie v3.30.0, 2 реплики, requests/limits по CPU и памяти
- **БД**: PostgreSQL 16, PVC (local-path, 1 Gi), readiness и liveness probes
- **Доступ**: ingress-nginx, TLS через cert-manager (Let's Encrypt)
- **Деплой**: ArgoCD (automated sync, prune, selfHeal), приложение описано в `app.yaml`
- **CI**: GitHub Actions, `helm lint`, `helm template`, yamllint и kubeconform
- **Мониторинг**: Grafana с ingress и TLS, Blackbox Probe проверяет `/api/app/about` внутри кластера и снаружи

## Схема

```
git push → GitHub Actions (lint + validate)
              ↓
          ArgoCD следит за main → helm-chart/ → кластер
              ↓
   ingress-nginx → Mealie (2 реплики) → PostgreSQL (PVC)
              ↓
   Blackbox Probe → Prometheus → Grafana
```

## Структура

| Путь | Назначение |
|------|------------|
| `helm-chart/` | Helm chart приложения (Mealie, Postgres, Ingress, Probe) |
| `k8s/` | Plain-манифесты до перехода на Helm (только для ознакомления, в деплое не участвуют) |
| `monitoring/values.yaml` | Values для стека мониторинга (Grafana ingress, TLS) |
| `app.yaml` | ArgoCD Application |
| `.github/workflows/ci.yaml` | CI-проверки |

## Как развернуть

Нужны: кластер Kubernetes, установленные ingress-nginx, cert-manager и ArgoCD.

1. Создать ClusterIssuer: `kubectl apply -f k8s/cluster-issuer.yaml`
2. Создать секрет с доступом к БД в namespace `mealie` (проверь): секрет `mixed-secret` с ключами `db-user`, `db-pass`, `db-url`
3. Подключить приложение к ArgoCD: `kubectl apply -f app.yaml`
4. Установить стек мониторинга с `monitoring/values.yaml` (проверь: команда установки)

ArgoCD сам создаст namespace и синхронизирует чарт.