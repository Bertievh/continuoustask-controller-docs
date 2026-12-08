---
slug: '/'
sidebar_label: 'Installation'
---

# Installation

The information below contains definitions for installing on an Azure Kubernetes cluster. The files server as
an eaxmple for installation and should be customized for your Kubernetes environment.


## Kubernetes ContinuousTask Controller

download image from docker hub 
```
docker pull smatechnologies/continuoustask-controller:n.n.n
```
download deployment files from 
```
https://files.smatechnologies.com/files/OpCon%20Releases/Connectors/KubernetesContinuousController/n.n.n
```

# Installing the ContinuousTask Controller on Azure (AKS)

This guide installs the ContinuousTask Controller on an AKS cluster using the files in this folder.
Apply them in filename order. 

Every value marked **EXAMPLE** in the manifests is a placeholder: replace it before a real deployment.

## What gets installed

| Piece | Where | Purpose |
|---|---|---|
| Namespace `continuous-system` | cluster | Holds everything below |
| StorageClass `st4devaks` + PVC `pvc-continuoustask-controller-certs` | Azure Files | Holds the controller's certificates (`/certs`) |
| CRD `continuoustasks.continuous.com` | cluster-wide | The `ContinuousTask` resource the controller watches |
| ServiceAccount, ClusterRoles, ClusterRoleBinding | cluster | Controller permissions; plus an unbound `continuoustask-author` role |
| Deployment `continuoustask-controller` | `continuous-system` | The controller (image `smatechnologies/continuoustask-controller:latest`) |
| Gateway API CRDs + NGINX Gateway Fabric (NGF) | `nginx-gateway` | Provides the `nginx` GatewayClass |
| Gateway, HTTPRoutes, BackendTLSPolicy, Service, NetworkPolicy | `continuous-system` | mTLS front door for the controller's API |
| Service `continuoustask-controller-direct` (LoadBalancer, 28080) | `continuous-system` | Optional direct path that skips the Gateway |

The controller exposes an HTTPS API (`/continuoustc/api/...`) that OpCon calls. It authenticates callers
by client certificate (`TLSMODE=REQUIRE`) and calls back to OpCon using a token.

## Files, in apply order

| Order | File | What it does |
|---|---|---|
| 1 | `00-namespace.yaml` | Creates `continuous-system` |
| 2 | `05-storage.yaml` | StorageClass `st4devaks` (Azure Files) and the certs PVC |
| 3 | `07-cert-loader.yaml` | Temporary pod used to copy certificates onto the PVC |
| 4 | `08-install-hosttoken.ps1` | Stores the OpCon token as Secret `continuoustask-host-token` |
| 5 | `15-crd.yaml` | The `ContinuousTask` CRD |
| 6 | `20-accounts-roles.yaml` | ServiceAccount and RBAC |
| 7 | `25-deploy.yaml` | The controller Deployment |
| 8 | `27-gateway-prereqs.ps1` | Installs Gateway API CRDs and NGF; creates the Gateway Secrets and ConfigMaps |
| 9 | `30-gateway.yaml` | Service, NetworkPolicy, Gateway, HTTPRoutes, BackendTLSPolicy |
| 10 | `35-loadbalancer.yaml` | Optional direct LoadBalancer on port 28080 |

## Prerequisites

- An AKS cluster and `kubectl` pointed at it. **Check the context first:**
  `kubectl config current-context`. A wrong context installs into the wrong cluster.
- `kubectl` and PowerShell (for the two `.ps1` scripts).
- Outbound access from the nodes to Docker Hub (the controller image and `busybox:1.36`) and from
  your workstation to `github.com` (the NGF install in step 8).
- An Azure storage account named `st4devaks` in `centralus` that the cluster can use, or edit the
  StorageClass in `05-storage.yaml` to match yours.
- A network policy engine (Azure, Calico or Cilium) enabled on the cluster if you want the
  NetworkPolicies enforced. Without one they apply cleanly and do nothing.
- If the cluster uses a **managed Gateway API** (the Istio add-on, Application Gateway for
  Containers), it may own the Gateway API CRDs. Check with
  `kubectl get crd gateways.gateway.networking.k8s.io` before step 8, and use `-SkipNgfInstall` if they
  exist.
- Certificates (see below). The `test-pki` folder next to this one is a throwaway test CA; use real
  certificates for anything else.

### Certificates you need

| File | Used for | Requirements |
|---|---|---|
| Executor serving cert + key (`tls.crt`, `tls.key`) | The controller's own HTTPS listener, on the PVC | SAN includes `continuoustask-controller.continuous-system.svc` |
| Client CA (`ca.crt`) | Validates callers' client certificates, on the PVC and in a ConfigMap | Issues every caller certificate |
| OpCon CA (`opcon-ca.crt`) | Lets the controller trust OpCon's HTTPS certificate | The **issuing CA**, not OpCon's own server certificate. Not needed if OpCon's certificate is publicly trusted |
| Gateway serving cert + key | The Gateway's public HTTPS listener | SAN covers the Gateway hostname |
| Gateway upstream client cert + key | What the Gateway presents to the controller | **CN must be the first entry of `TLSCLIENTSUBJECTS`** in `25-deploy.yaml` |
| Caller certificate | What OpCon (or a test client) presents | CN listed in `TLSCLIENTSUBJECTS` if it connects directly (step 10) |

## Edit these first

| File | Setting | Change to |
|---|---|---|
| `25-deploy.yaml` | `HOSTADDRESS` (`opcon.example.com:443`) | The OpCon address the cluster can reach. The name must match OpCon's certificate |
| `25-deploy.yaml` | `hostAliases` (`10.0.0.10`) | The OpCon IP, or delete the block if DNS resolves the name |
| `25-deploy.yaml` | `nodeSelector` (`agentpool: opconpool`) | Your node pool, or delete the block. The pod stays `Pending` if no such pool exists |
| `25-deploy.yaml` | `TLSCLIENTSUBJECTS` | The upstream client cert's CN first, then each direct caller's CN |
| `25-deploy.yaml` | `HOSTAGENT`, `HOSTPROPERTYPREFIXES` | Your OpCon agent and property prefixes |
| `25-deploy.yaml` | `image` (`:latest`, `imagePullPolicy: Always`) | A pinned version tag for repeatable rollouts |
| `05-storage.yaml` | `location`, `storageAccount`, `skuName` | Your storage account settings. A StorageClass cannot be edited in place once created |
| `30-gateway.yaml` | `continuoustask.example.com` (Gateway, both HTTPRoutes, BackendTLSPolicy) | Your real hostname. Create the DNS record too |
| `35-loadbalancer.yaml` | `loadBalancerSourceRanges` (`10.1.0.0/16`) | The network OpCon connects from |
| `35-loadbalancer.yaml` | NetworkPolicy CIDR (`10.240.0.0/16`) | Your AKS node subnet |

## Install

Run everything from this folder. In Git Bash, set `MSYS_NO_PATHCONV=1` first, or it rewrites `/certs`
into a Windows path. PowerShell has no such problem.

### 1. Namespace

```
kubectl apply -f 00-namespace.yaml
```

### 2. Storage

```
kubectl apply -f 05-storage.yaml
```

The PVC binds when a pod first uses it. The StorageClass uses `reclaimPolicy: Retain`, so the Azure
file share (and the certificates on it) survives deleting the PVC.

### 3. Load the certificates

```
kubectl apply -f 07-cert-loader.yaml
kubectl -n continuous-system wait --for=condition=Ready pod/cert-loader --timeout=120s
kubectl -n continuous-system cp <serving.crt>  cert-loader:/certs/tls.crt
kubectl -n continuous-system cp <serving.key>  cert-loader:/certs/tls.key
kubectl -n continuous-system cp <client-ca.crt> cert-loader:/certs/ca.crt
kubectl -n continuous-system cp <opcon-ca.crt>  cert-loader:/certs/opcon-ca.crt
kubectl -n continuous-system exec cert-loader -- ls -l /certs
kubectl -n continuous-system delete pod cert-loader
```

`opcon-ca.crt` must be the CA that issued OpCon's certificate. If you put OpCon's own server
certificate there instead, the controller fails with `PartialChain`. The controller will not start if
`tls.crt`, `tls.key` or `ca.crt` is missing. The data stays on the PVC after the pod is deleted.

If the pod sits in `ContainerCreating`, the PVC probably cannot be provisioned: check
`kubectl -n continuous-system describe pvc pvc-continuoustask-controller-certs`. If it sits in
`ImagePullBackOff`, mirror `busybox:1.36` into your registry and change the image in the file.

### 4. OpCon token

```
.\08-install-hosttoken.ps1
```

It prompts for the token as a secure string and creates Secret `continuoustask-host-token`. It also
restarts the controller if the Deployment already exists. Without the secret the controller starts but
OpCon rejects its calls. Avoid typing the token into a command line, so that it stays out of shell
history.

### 5. CRD

```
kubectl apply -f 15-crd.yaml
```

Do this before the Deployment. The controller watches `ContinuousTask` resources cluster-wide when it
starts. The CRD is cluster-scoped, so it survives a namespace deletion.

### 6. Service account and roles

```
kubectl apply -f 20-accounts-roles.yaml
```

The `continuoustask-author` ClusterRole is created but bound to nobody. Grant it per namespace with a
RoleBinding, and only to people you trust. Holders can read any OpCon property under the configured
`HOSTPROPERTYPREFIXES`.

### 7. Controller

```
kubectl apply -f 25-deploy.yaml
kubectl -n continuous-system rollout status deploy/continuoustask-controller
kubectl -n continuous-system logs deploy/continuoustask-controller
```

A healthy start logs `Controller configuration: ... HostToken=(set)`, the `Executor TLS configuration`
line, `ContinuousTask watch connected (cluster-wide)` and `Now listening on: https://[::]:8080`.

### 8. Gateway prerequisites

```
.\27-gateway-prereqs.ps1 `
  -ServerCertificate <gateway-serving.crt> -ServerKey <gateway-serving.key> `
  -UpstreamClientCertificate <upstream.crt> -UpstreamClientKey <upstream.key> `
  -ClientCaCertificate <client-ca.crt>
```

This installs the Gateway API standard CRDs, the NGF CRDs and NGF itself (default release `v2.9.1`,
change with `-NgfVersion`), then creates:

- Secret `continuoustask-controller-tls` and Secret `continuoustask-upstream-client` (both type
  `kubernetes.io/tls`)
- ConfigMap `continuoustask-client-ca` and ConfigMap `continuoustask-executor-ca`, each holding a
  `ca.crt`. By default both come from the client CA; pass `-ExecutorCaCertificate` if a different CA
  issued the controller's serving certificate.

The script prints the kubectl context and asks for confirmation (`-Force` skips this). Use
`-SkipNgfInstall` to create only the Secrets and ConfigMaps. Reruns are safe and rotate the values.

### 9. Gateway

```
kubectl apply -f 30-gateway.yaml
kubectl -n continuous-system get gateway,httproute,backendtlspolicy
```

The Gateway should report `Accepted` and `Programmed`, and the routes and policy `Accepted` and
`ResolvedRefs`. NGF then creates a Deployment and a `LoadBalancer` Service named
`continuoustask-gateway-nginx` in `continuous-system`. On AKS that Service gets a **public IP** unless
you configure an internal load balancer through the Gateway's infrastructure annotations
(`service.beta.kubernetes.io/azure-load-balancer-internal: "true"`).

The NetworkPolicy in this file admits only the Gateway's pods (label
`gateway.networking.k8s.io/gateway-name: continuoustask-gateway`) to the controller.

### 10. Direct load balancer (optional)

```
kubectl apply -f 35-loadbalancer.yaml
kubectl -n continuous-system get svc continuoustask-controller-direct
```

Applies a second Service that bypasses the Gateway. With the example settings it is an **internal**
Azure load balancer (private IP) restricted to `loadBalancerSourceRanges`. The only certificate check
on this path is the controller's own, so keep `TLSMODE=REQUIRE`. If you change the Service's port
later, recreate the Service rather than re-applying over it on clusters that publish the port on the
host (Docker Desktop does).

## Verify

1. **Pods:** `kubectl -n continuous-system get pods` shows the controller `1/1 Running` and
   `continuoustask-gateway-nginx-...` `1/1 Running`.
2. **Logs:** `kubectl -n continuous-system logs deploy/continuoustask-controller` has no `fail:` lines.
3. **Heartbeat** with a certificate from the client CA, from a machine that can reach the load balancer.
   In PowerShell:

   ```powershell
   $c = [Security.Cryptography.X509Certificates.X509Certificate2]::new('caller.pfx','<password>')
   $h = [Net.Http.HttpClientHandler]::new(); $h.ClientCertificates.Add($c) | Out-Null
   # Test CA only: skip server validation. Remove this line when the server cert is trusted.
   $h.ServerCertificateCustomValidationCallback = [Net.Http.HttpClientHandler]::DangerousAcceptAnyServerCertificateValidator
   $cl = [Net.Http.HttpClient]::new($h)
   $r = $cl.GetAsync('https://<address>:28080/continuoustc/api/heartbeat').GetAwaiter().GetResult()
   "$([int]$r.StatusCode) $($r.Content.ReadAsStringAsync().GetAwaiter().GetResult())"
   ```

   Expect `200 {"status":"ok","hostSystem":"OPCON","watcherConnected":true,...}`. Without a client
   certificate the controller answers `401`. For the Gateway path, use `https://<hostname>/continuoustc/api/heartbeat`.

   The Windows `curl` (Schannel) cannot present PEM or PFX client certificates, so use .NET or a curl
   build that can.
4. **Test task:** create a `ContinuousTask` and confirm the log shows
   `... upserted as OpCon job <namespace>.<name> in schedule <workflow> on agent <HOSTAGENT>`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Controller pod `CrashLoopBackOff`, log mentions a missing file | A cert is missing from the PVC. Redo step 3, then `kubectl -n continuous-system rollout restart deploy/continuoustask-controller` |
| Pod `Pending` | `nodeSelector` names a pool that does not exist, or the PVC is not bound |
| Pod `ImagePullBackOff` | Nodes cannot reach Docker Hub (or its rate limit applies); mirror the image into your registry |
| `PartialChain` when calling OpCon | `/certs/opcon-ca.crt` is not the issuing CA. Replace it with the CA and restart the pod |
| `RemoteCertificateNameMismatch` | `HOSTADDRESS` is an IP. Use the name in OpCon's certificate and map it with `hostAliases` if DNS cannot resolve it |
| OpCon calls rejected, `HostToken=(none)` in the log | Run `08-install-hosttoken.ps1` and restart the pod |
| `401` on every request | No client certificate, or its CN is not in `TLSCLIENTSUBJECTS` |
| Requests through the Gateway refused, direct works | The upstream client cert's CN is not the first `TLSCLIENTSUBJECTS` entry |
| Gateway `ResolvedRefs=False` | A referenced Secret or ConfigMap is missing, or the Secret is not type `kubernetes.io/tls`. Rerun step 8 |
| `no matches for kind "Gateway"` | Gateway API CRDs are not installed. Run step 8 |
| Direct load balancer connects from nowhere | `loadBalancerSourceRanges` or the NetworkPolicy CIDR does not cover the caller. With the default `externalTrafficPolicy` the CIDR must be the node subnet |
| NetworkPolicy seems ignored | The cluster has no network policy engine enabled |

## Remove

```
kubectl delete namespace continuous-system
kubectl delete clusterrole continuoustask-controller continuoustask-author
kubectl delete clusterrolebinding continuoustask-controller
kubectl delete crd continuoustasks.continuous.com
kubectl delete storageclass st4devaks
```

Deleting the CRD also deletes every `ContinuousTask`. The `Retain` policy leaves the Azure file share and
its certificates in the storage account; delete it there if you want it gone. NGF is a separate
cluster-wide install in the `nginx-gateway` namespace (plus the Gateway API CRDs): remove it only if
nothing else uses it.
