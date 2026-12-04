# kubernetes-repo

Kubernetes configuration for the Tasks app (frontend + backend + PostgreSQL).
App code lives in separate repos: `backend`, `frontend`. This repo holds only deployment config.

## Layout

```
kubernetes-repo/
├── cluster/                  # cluster-wide things: namespaces, RBAC, cert-manager issuer
└── apps/
    ├── development/          # namespace: development
    │   ├── frontend/
    │   ├── backend/
    │   └── database/
    └── production/           # namespace: production
        ├── frontend/
        ├── backend/
        └── database/
```

## Rules

- Developers: no write access (or pull requests only) to `apps/production/`.
- No plain Secrets in Git. Secret values live in Infisical; `infisical.yaml` only says where to fetch them.
- Manifests are added one lesson at a time: Deployment → Service → ConfigMap → Secret → Infisical → PVC → Ingress.
