# devops-gitops

Учебный GitOps-репозиторий практической работы №15 курса «Инструменты девопс» (MIREA, 5С).

- `k8s/` — манифесты Deployment и Service учебного приложения demo-web.
- `argocd/` — манифест Application Argo CD (auto-sync + self-heal).

Кластер: локальный k3d (`devops15`); желаемое состояние приложения живёт в этой ветке `main` и синхронизируется Argo CD.
