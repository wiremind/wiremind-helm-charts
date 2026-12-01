# agentgateway-crds

Helm chart for deploying agentgateway CRDs.

### How to update the Chart

The Chart has the same version as the `agentgateway` release, try to keep them equal.

CRDs are located [here](https://github.com/agentgateway/agentgateway/tree/main/controller/install/helm/agentgateway-crds/files/crds).

Use the release tag that matches `appVersion`, for example [v1.8.0](https://github.com/agentgateway/agentgateway/tree/v1.8.0/controller/install/helm/agentgateway-crds/files/crds).

**Do not forget to change APP_VERSION**

```bash
export APP_VERSION=v1.8.0
./scripts/update_crds.sh -r agentgateway/agentgateway -b "$APP_VERSION" --folder controller/install/helm/agentgateway-crds/files/crds -o charts/agentgateway-crds/files/crds/
```

Install `gateway-api-crds` before this chart.
