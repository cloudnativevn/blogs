---
layout: post
title: "StatefulSet Storage HA: Assign a Different StorageClass to Each Pod with a Mutating Webhook"
date: 2026-04-27
author: "Vinh Bui Hoang"
tags: [writing-contest-2026-term1, kubernetes, statefulset, storage, mutating-webhook, ha]
excerpt: "StatefulSet only allows one storageClassName for all pods. In on-premise and private cloud environments — Ceph, NetApp, or CSI drivers that expose each backend pool as a separate StorageClass — all PVCs end up on the same pool. We used a Mutating Admission Webhook to assign a different StorageClass per pod at PVC creation time."
---

## 1. The Problem: One StatefulSet, One StorageClass, One Pool

When you run a stateful workload - MySQL, PostgreSQL, Redis Cluster, Kafka - on Kubernetes, the typical setup is a StatefulSet with `volumeClaimTemplates`:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  replicas: 3
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        storageClassName: csi-sc-ssd   # <- only one class allowed
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

Kubernetes will create one PVC per pod: `data-mysql-0`, `data-mysql-1`, `data-mysql-2` - all using **the same StorageClass**.

This looks fine on paper. But in many on-premise or private cloud environments, a StorageClass maps 1-to-1 to a **storage pool** on the backend. All three PVCs land on the same physical pool, so a pool-level failure - controller crash, network partition, disk exhaustion - takes down every replica at once. Three pods, three PVCs, one fate. That is not HA; it is replication within a single failure domain.

**What we want instead:**

```
mysql-0 --> StorageClass: csi-sc-pool-a --> Pool A
mysql-1 --> StorageClass: csi-sc-pool-b --> Pool B
mysql-2 --> StorageClass: csi-sc-pool-c --> Pool C
```

Now a pool failure only takes down one replica - the cluster survives.

### Why can't we just write it in the StatefulSet?

StatefulSet spec does not support per-pod StorageClass. All pods share the same `volumeClaimTemplates`. This is a known limitation - there is no native Kubernetes API today to say "pod-0 gets class A, pod-1 gets class B."

The solution is to intercept PVC creation at the admission layer.

---

## 2. The Solution: Mutating Admission Webhook

Kubernetes has an extension point called **Mutating Admission Webhook**. Before any resource is persisted to etcd, it passes through the admission chain. A mutating webhook can inspect and modify the object - in our case, rewrite the `storageClassName` of a PVC before it is created.

The flow looks like this:

```
StatefulSet controller creates PVC
         │
         ▼
┌────────────────────────────┐
│  Kubernetes API Server     │
│   Admission Control        │
│                            │
│  ┌──────────────────────┐  │
│  │ MutatingWebhook      │  │  ◄── our webhook intercepts here
│  │  /mutate             │  │
│  └──────────────────────┘  │
└────────────────────────────┘
         │
         ▼  (patched storageClassName)
    PVC persisted to etcd
         │
         ▼
    CSI driver provisions volume from correct pool
```

### Design decisions

| Decision | Choice | Reason |
|---|---|---|
| Trigger | PVC `CREATE` only | PVC storageClass is immutable after creation |
| Opt-in mechanism | Label `resilience-pvc: "true"` on PVC | Avoid touching unrelated PVCs |
| Ordinal detection | Parse trailing `-<N>` from PVC name | StatefulSet always names PVCs `<template>-<pod>-<ordinal>` |
| Storage class mapping | Env var list, index = ordinal | Simple, no external dependency |
| TLS | cert-manager self-signed cert | Admission webhooks require HTTPS |

---

## 3. Implementation

### 3.1 The Webhook Server (Python / Flask)

The webhook is a small Flask app that handles `AdmissionReview` requests:

```python
STORAGE_CLASSES = [
    sc.strip() for sc in os.getenv("STORAGE_CLASSES", "").split(",") if sc.strip()
]

LABEL_KEY = "resilience-pvc"

@app.route("/mutate", methods=["POST"])
def mutate():
    review = request.get_json()
    req = review["request"]
    uid = req["uid"]

    pvc = req["object"]
    pvc_name = pvc.get("metadata", {}).get("name", "")
    labels = pvc.get("metadata", {}).get("labels", {})

    if LABEL_KEY not in labels:
        return admission_allow(uid)

    ordinal = get_ordinal(pvc_name)   # data-mysql-2 → 2
    if ordinal is None or ordinal >= len(STORAGE_CLASSES):
        return admission_allow(uid)

    sc_name = STORAGE_CLASSES[ordinal]
    modified = copy.deepcopy(pvc)
    modified.setdefault("spec", {})["storageClassName"] = sc_name

    patch = jsonpatch.JsonPatch.from_diff(pvc, modified)
    return admission_patch(uid, patch)


def get_ordinal(name: str):
    try:
        return int(name.split("-")[-1])
    except ValueError:
        return None
```

### 3.2 TLS Certificate via cert-manager

Admission webhooks must be served over HTTPS. We use cert-manager with a self-signed issuer:

```yaml
# certs/issuer.yaml
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: webhook-selfsigned
  namespace: webhook-system
spec:
  selfSigned: {}
```

```yaml
# certs/certificate.yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: webhook-cert
  namespace: webhook-system
spec:
  secretName: webhook-tls
  duration: 8760h
  renewBefore: 720h
  dnsNames:
    - mutate-pvc-webhook.webhook-system.svc
  issuerRef:
    name: webhook-selfsigned
```

cert-manager injects the CA bundle into the `MutatingWebhookConfiguration` automatically via the annotation:

```yaml
annotations:
  cert-manager.io/inject-ca-from: webhook-system/webhook-cert
```

### 3.3 MutatingWebhookConfiguration

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: mutate-pvc-webhook
  annotations:
    cert-manager.io/inject-ca-from: webhook-system/webhook-cert
webhooks:
  - name: pvc.python.example.com
    admissionReviewVersions: ["v1"]
    sideEffects: None
    failurePolicy: Ignore
    clientConfig:
      service:
        name: mutate-pvc-webhook
        namespace: webhook-system
        path: /mutate
    rules:
      - operations: ["CREATE"]
        apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["persistentvolumeclaims"]
```

### 3.4 The StatefulSet

Only one change from the standard StatefulSet: add the opt-in label to `volumeClaimTemplates.metadata.labels`. No `storageClassName` is specified - the webhook sets it at admission time.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
        - name: mysql
          image: mysql:8
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
  volumeClaimTemplates:
    - metadata:
        name: data
        labels:
          resilience-pvc: "true"   # <- opt-in to webhook mutation
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

---

## 4. Deploy and Verify

After the StatefulSet starts, check the PVCs:

```bash
kubectl get pvc -o custom-columns='NAME:.metadata.name,STORAGECLASS:.spec.storageClassName'
```

Expected output:

```
NAME           STORAGECLASS
data-mysql-0   csi-sc-pool-a
data-mysql-1   csi-sc-pool-b
data-mysql-2   csi-sc-pool-c
```

Each pod has its PVC on a different storage pool. A single pool failure now only takes down one replica.

You can also confirm in the webhook logs:

```
INFO Mutating PVC: data-mysql-0
INFO Mutating PVC: data-mysql-1
INFO Mutating PVC: data-mysql-2
```

---

## 5. Extended Scenarios

### 5.1 Map by VolumeClaimTemplate Name (data vs log)

For workloads with multiple volume types, you may want:

| PVC | StorageClass |
|---|---|
| `data-mysql-0` | `csi-sc-ssd` (high IOPS) |
| `log-mysql-0` | `csi-sc-hdd` (cheap, sequential) |

The webhook can be extended to read a JSON mapping from an env var:

```yaml
env:
  - name: STORAGE_CLASS_MAPPING
    value: |
      {
        "data": "csi-sc-ssd",
        "log":  "csi-sc-hdd"
      }
```

The webhook then extracts the template prefix from the PVC name:
- `data-mysql-0` → prefix `data` → `csi-sc-ssd`
- `log-mysql-0` → prefix `log` → `csi-sc-hdd`

### 5.2 Combine Both Dimensions

You can combine ordinal-based pool distribution with prefix-based tier selection - each pod gets a different pool, and each volume type gets the right tier:

```
data-mysql-0 → pool-a (SSD)
data-mysql-1 → pool-b (SSD)
log-mysql-0  → pool-a (HDD)
log-mysql-1  → pool-b (HDD)
```

### 5.3 Other Possibilities

- **Namespace-scoped limits** - restrict which StorageClasses a namespace can use
- **SLO-based selection** - annotate StorageClass with IOPS metadata, webhook selects by workload requirements
- **Role-aware assignment** - label pods as `role: master` / `role: replica`, assign faster storage to master

---

## 6. Key Takeaways

- **StatefulSet has no native per-pod StorageClass support** - if your storage pools are not HA at the infrastructure layer, one StorageClass = one pool = one fate domain for all replicas.
- **Mutating Admission Webhook fills this gap** - it intercepts PVC creation and rewrites the `storageClassName` based on the pod ordinal before the PVC is persisted.
- **Opt-in via label** keeps the webhook safe cluster-wide. Only PVCs explicitly labeled `resilience-pvc: "true"` are mutated.
- **The pattern is general** - the same webhook mechanism can handle tier assignment by volume template name, SLO-based selection, or role-aware storage allocation.

---

## References

- [Kubernetes Admission Controllers](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)
- [Mutating Admission Webhook](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/)
- [StatefulSet volumeClaimTemplates](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#stable-storage)
- [cert-manager](https://cert-manager.io/docs/)
