CLUSTER_NAME := eso-tutorial
ESO_NAMESPACE := external-secrets
ESO_CHART_VERSION := 2.15.0

.PHONY: setup validate clean

setup:
	kind delete cluster --name $(CLUSTER_NAME) >/dev/null 2>&1 || true
	kind create cluster --name $(CLUSTER_NAME) --image kindest/node:v1.32.2 --wait 60s
	helm repo add external-secrets https://charts.external-secrets.io >/dev/null 2>&1 || true
	helm repo update external-secrets
	helm upgrade --install external-secrets external-secrets/external-secrets \
		--namespace $(ESO_NAMESPACE) \
		--create-namespace \
		--version $(ESO_CHART_VERSION) \
		--wait
	kubectl apply -f cluster-secret-store.yaml
	kubectl create namespace demo --dry-run=client -o yaml | kubectl apply -f -
	kubectl apply -f external-secret.yaml

validate:
	@set -eu; \
	mkdir -p .tmp; \
	trap 'rm -rf .tmp' EXIT; \
	helm template external-secrets \
		https://github.com/external-secrets/external-secrets/releases/download/helm-chart-$(ESO_CHART_VERSION)/external-secrets-$(ESO_CHART_VERSION).tgz \
		--namespace external-secrets \
		--kube-version 1.32.2 \
		--include-crds > .tmp/eso-chart.yaml; \
	grep -q 'kind: ClusterSecretStore' cluster-secret-store.yaml; \
	grep -q 'kind: ExternalSecret' external-secret.yaml; \
	grep -q 'name: fake' cluster-secret-store.yaml; \
	grep -q 'name: application-secrets' external-secret.yaml; \
	grep -q 'kind: CustomResourceDefinition' .tmp/eso-chart.yaml; \
	rm -rf .tmp; \
	echo "External Secrets Operator validation passed."

clean:
	kind delete cluster --name $(CLUSTER_NAME)
