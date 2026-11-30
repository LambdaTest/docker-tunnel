# TestMu AI Tunnel Helm chart

Runs the [TestMu AI (formerly LambdaTest) Tunnel](https://www.testmuai.com/support/docs/testmu-tunnel/) in Kubernetes, so tests on the TestMu AI cloud can reach apps that run inside your cluster or private network.

## Install

You need a TestMu AI username and access key, from your [profile page](https://accounts.lambdatest.com/detail/profile).

Store them in a Secret:

```bash
kubectl create secret generic lt-credentials \
  --from-literal=LT_USERNAME='YOUR_USERNAME' \
  --from-literal=LT_ACCESS_KEY='YOUR_ACCESS_KEY'
```

Install the chart (Helm 3.8 or newer):

```bash
helm install my-tunnel oci://ghcr.io/lambdatest/charts/lambdatest-tunnel \
  --set credentials.existingSecret=lt-credentials
```

The tunnel name defaults to the release name (`my-tunnel` here). Use it in your test capabilities:

```yaml
tunnel: true
tunnelName: my-tunnel
```

The tunnel reaches your apps the way any pod in its namespace would, for example `http://my-service.my-namespace.svc.cluster.local:8080`.

## Common settings

| Value | Default | Description |
|---|---|---|
| `credentials.existingSecret` | `""` | Secret holding the username and access key (keys `LT_USERNAME` and `LT_ACCESS_KEY`) |
| `credentials.username` / `credentials.accessKey` | `""` | Used only without `existingSecret`; the chart then creates the Secret |
| `tunnel.name` | release name | Tunnel name to use in test capabilities |
| `tunnel.shared` | `false` | Share the tunnel with your whole team |
| `tunnel.loadBalanced` | `false` | Run several replicas under one tunnel name; required when `replicaCount` > 1 |
| `replicaCount` | `1` | Number of tunnel pods |
| `tunnel.allowHosts` | `""` | Comma-separated hosts to route through the tunnel; everything else goes over the internet |
| `tunnel.bypassHosts` | `""` | Comma-separated hosts that skip the tunnel |
| `tunnel.proxy.host` / `.port` / `.type` | `""` | Corporate proxy for the tunnel's outbound connection |
| `tunnel.proxy.existingSecret` | `""` | Secret with the proxy username and password (keys `PROXY_USER`, `PROXY_PASS`) |
| `tunnel.extraArgs` | `[]` | Any other [tunnel flags](https://www.testmuai.com/support/docs/lambda-tunnel-modifiers/), one per item |
| `tunnel.logLevel` | `info` | `info`, `warn`, `debug`, `error` or `fatal` |
| `image.repository` | `ghcr.io/lambdatest/tunnel` | Also available as `docker.io/lambdatest/tunnel` |
| `service.enabled` | `false` | Expose the tunnel's info API inside the cluster. It includes an endpoint that stops the tunnel, so keep it private. |

See [values.yaml](./values.yaml) for resources, security context, probes and scheduling options.

## Example: two load-balanced replicas

```bash
helm install ci-tunnel oci://ghcr.io/lambdatest/charts/lambdatest-tunnel \
  --set credentials.existingSecret=lt-credentials \
  --set replicaCount=2 \
  --set tunnel.loadBalanced=true
```

## Troubleshooting

- **Pod keeps restarting:** check `kubectl logs`. "status code: 401" means a wrong username or access key.
- **Tests can't reach your app:** test from inside the cluster with `kubectl run curl --rm -it --image=curlimages/curl -- curl http://my-service:8080`. The tunnel uses the same cluster DNS.

## Support

Email [support@testmuai.com](mailto:support@testmuai.com) or open an issue in [LambdaTest/docker-tunnel](https://github.com/LambdaTest/docker-tunnel/issues).
