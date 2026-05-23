helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

helm template source-migration-repro bitnami/nginx \
  --namespace repro \
  --version 22.1.1 \
  -f values.yaml \
  > generated/manifest.yaml
