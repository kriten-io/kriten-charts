# Kriten Installation

## Table of Content

- [Kriten Installation](#kriten-installation)
  - [Table of Content](#table-of-content)
  - [Installation](#installation)
    - [Prerequisites and Guidelines](#prerequisites-and-guidelines)
    - [Quick start](#quick-start)
    - [Helm install](#helm-install)
    - [Helm Chart Parameters](#helm-chart-parameters)


## Installation

### Prerequisites and Guidelines

- Installation into dedicated kubernetes cluster or namespace is recommended to limit access to Kriten resources for administrators only:
  * No other workloads beside Kriten running in cluster/namespace.
  * Kubernetes and Helm access restricted to cluster/namespace for administrators only.
- Kubernetes 1.21+
- Helm v3+

### Quick start

To install Kriten along with local PostgreSQL:
```
helm repo add kriten https://kriten-io.github.io/kriten-charts/
helm repo update

kubectl create namespace kriten
helm install kriten kriten/kriten -n kriten

```

For simple examples refer to the following repo: https://github.com/kriten-io/kriten-examples.

Kriten's documentation can be found at that location: https://kriten.io

### Helm install

The Chart can be installed by cloning the Helm Chart from GitHub: https://github.com/kriten-io/kriten-charts

Kriten can be installed along with local PostgreSQL database (recommended for Dev and UAT environments) or with external PostgreSQL database (recommended for production use).

Kriten supports local authenticator and Microsoft AD authenticator at same time. If no Microsoft AD authenticator enabled and configured, only local authentication will take place.

Helm install with values.yaml modified for target configuration:

`$ helm install kriten ./kriten-charts -n kriten --create-namespace`


### Helm Chart Parameters

|Parameter|Description|Default|
|---------|-----------|-------|
|`rootPassword`|Root user password, should be changed after install|`"root"`
|`replicaCount`|Number of desired Kriten pods|`1`|
|`jobsTTL`|Kubernetes auto-deletion of completed/failed Jobs|`3600`|
|`jobsWorkerCount`|Number Kriten workers, monitoring k8s jobs|`1`|
|`jobsPollInterval`|Jobs polling interval for workers in seconds|`5`|
|`image.repository`|Kriten Docker image repository|`"kubecodeio/kriten"`
|`image.tag`|Kriten Docker image tag|`"latest"`
|`image.pullPolicy`|Pull policy for Kriten Docker image|`"Always"`
|`imagePullSecrets`|Kubernetes secrets to pull container images from private repository|`["name": "dockerhub]`|
|`name`|Kriten deployment name|`"kriten"`
|`serviceAccount.create`| Specifies whether a service account should be created for Kriten|`true`
|`serviceAccount.annotations`| Annotations to add to the service account|`{}`
|`serviceAccount.name`|The name of the service account to use, if not set and create true, a name is generated using the fullname template|`""`
|`service.type`|Kriten k8s service type|`ClusterIP`
|`service.port`|Kriten k8s service port|`80`
|`ldap.enabled`|LDAP/AD authenticator enabled|`false`
|`ldap.binUser`|LDAP/AD bind account name|`""`
|`ldap.bindPass`|LDAP/AD bind account password|`""`
|`ldap.fqdn`|LDAP/AD service IP or FQDN|`""`
|`ldap.port`|LDAP/AD access TCP port (389 or 639 for TLS)|`389`
|`ldap.baseDN`|LDAP/AD base DN|`""`
|`mcp.enabled`|MCP Enabled|`false`
|`mcp.stdoutLimit`|MCP Stdout Limit|`65536`
|`mcp.maxWaitSeconds`|MCP Max Wait Seconds to wait for response|`30`
|`mcp.pollIntervalMs`|MCP Poll Interval in Milliseconds|`2000`
|`jwt.key`|Private key or secret to sign issued JWT|`"vcwYCYkum_2Fsukk_i"`
|`jwt.expiry_seconds`|JWT expiry in seconds|`3600`
|`postgresql.install`|PostgreSQL installed as part of Kriten installation if set to *true*, or use external if *false* |`true`
|`postgresql.host`|PostgreSQL Host for internal or external depending on *postgresql.install* parameter|`"kriten-postgresql"`
|`postgresql.port`|PostgreSQL TCP port|`5432`
|`postgresql.image.registry`|PostgreSQL Docker image registry|`docker.io`
|`postgresql.image.repository`|PostgreSQL Docker image repository|`bitnami/postgresql`
|`postgresql.image.tag`|PostgreSQL image tag|`"16"`
|`postgresql.auth.username`|PostgreSQL username|`kriten`
|`postgresql.auth.password`|PostgreSQL password|`kriten`
|`postgresql.auth.database`|PostgreSQL database name|`kriten`
|`postgresql.persistence.enabled`|PostgreSQL database persistnce storage enabled|`true`
|`ingress.enabled`|Ingress configuration enabled|`false`
|`ingress.className`|Ingress class name|`"nginx"`
|`ingress.hosts[0].host`|Ingress hosts|`"kriten.example.com"`
|`ingress.hosts[0].paths[0].path`|Ingress path|`"/"`
|`ingress.hosts[0].paths[0].pathType`|Ingress pathType|`"Prefix"`
|`frontend.enabled`|Kriten Frontend (UI) enabled|`true`
|`frontend.backendAddress`|Kriten backend address|`"kriten.example.com"`
|`frontend.image.repository`|Kriten Frontend repo|`"kubecodeio/kriten-ui"`
|`frontend.image.tag`|Kriten Frontend image tag|`"latest"`
|`frontend.image.pullPolicy`|Pull policy for Kriten Frontend Docker image|`"Always"`
|`frontend.ingress.enabled`|Ingress configuration enabled|`false`
|`frontend.ingress.className`|Ingress class name|`"nginx"`
|`frontend.ingress.hosts[0].host`|Ingress hosts|`"kriten-ui.example.com"`
|`frontend.ingress.hosts[0].paths[0].path`|Ingress path|`"/"`
|`frontend.ingress.hosts[0].paths[0].pathType`|Ingress pathType|`"Prefix"`

### Update the Helm repo

Clone this repo

```
git clone git@github.com:kriten-io/kriten-charts.git
cd kriten-charts
```

Create the kriten-0.1.0.tgz file

```helm package .```

Create the index.yaml file

```helm repo index --url https://kriten-io.github.io/kriten-charts/ .```

Move index.yaml and kriten-0.1.0.tgz to the gh-pages branch
```
mv index.yaml ../
mv kriten-0.1.0.tgz ../
git checkout gh-pages
mv ../index.yaml .
mv ../kriten-0.1.0.tgz .
```

Commit and push
```
git commit -a -m "Updated Helm repo."
git push origin gh-pages
```
