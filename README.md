@@PART Exam Blueprint :: What the CKA tests and how the marks are split. Checked on 2026-10-06 against the official CNCF curriculum (v1.35) PDF.

# Exam Blueprint (Domain Weights)

The exam is hands-on, on a real terminal, with about 17 tasks. Each task has its own weight. A question can be one small task or a multi-step task.

| Domain | Weight |
|---|---|
| Troubleshooting | 30% |
| Cluster Architecture, Installation and Configuration | 25% |
| Services and Networking | 20% |
| Workloads and Scheduling | 15% |
| Storage | 10% |

> NOTE: Weights verified from the CNCF curriculum PDF (v1.35) and they match your screenshot. The Linux Foundation page says 2 hours for the exam. The 66% pass score is from the KodeKloud guide only. I could not confirm it on the Linux Foundation page, so re-check before booking.

- Troubleshooting is the biggest slice (30%). Learn to read `describe`, `logs` and `Events` fast.
- Scheduling (Part 2 of these notes) sits inside Workloads and Scheduling (15%), but its ideas (taints, affinity, static pods) show up in troubleshooting too.
- Brutal truth: 55% of the marks are in Troubleshooting + Cluster Architecture + Networking. Do not over-polish scheduling trivia at the cost of those.

@@PART Part 1: Core Concepts :: Setup, imperative commands, pods, ReplicaSets, services, explain, docs search.

# Exam Mindset and Speed Setup

- CKA is a hands-on exam. You work on a real terminal. Speed with `kubectl` matters more than theory.
- Use the exact names given in the task (pod name, service name, file path). A wrong name = lost marks.
- Always verify at the end of each task (`kubectl get ...`, `kubectl describe ...`).
- Do not type full YAML by hand. Generate it with `--dry-run=client -o yaml`, then edit.

## Setup aliases (do this first)

```
alias k=kubectl
export do="--dry-run=client -o yaml"
```

Now you can write: `k run redis --image=redis $do > redis.yaml`

> TIP: `k` and `$do` save a lot of typing across 15-20 tasks.

# Imperative Commands (Quick Workloads)

Imperative = you tell Kubernetes what to do with a command. Declarative = you write a YAML file and apply it. In the exam, imperative is faster for simple objects. Use it to make a YAML file, then edit and apply.

## Imperative or YAML? Which is faster?

- Simple pod, deployment or service: imperative. One line, done.
- Anything with extra fields (affinity, tolerations, volumes, resources): generate the YAML with `$do`, then edit.
- Never write a full YAML from a blank file.

## The 6 lines to remember

```
kubectl run nginx --image=nginx                                  # Pod
kubectl create deployment nginx --image=nginx --replicas=4      # Deployment
kubectl expose pod nginx --port=80 --name=nginx-service          # Service from a pod
kubectl create service nodeport nginx --tcp=80:80 --node-port=30080   # NodePort service
kubectl scale deployment nginx --replicas=3                      # Scale
kubectl create job / configmap / secret ...                      # Other objects
```

## Pods: kubectl run

```
kubectl run nginx --image=nginx
kubectl run nginx --image=nginx --port=80
kubectl run nginx --image=nginx --labels="app=web,tier=fe"
kubectl run busybox --image=busybox --command -- sleep 3600
kubectl run nginx --image=nginx --port=80 --expose
```

- `--command -- sleep 3600` means: run this command inside the container. The space after `--` is important.
- `--port=8080` sets the container port (`containerPort`) in the pod.
- `--labels="tier=db"` sets labels on the pod.
- `--expose` also creates a ClusterIP service with the same name as the pod. It needs `--port`.
- `kubectl create pod` does NOT exist. Pods are made with `kubectl run`.

## Practice questions (this is how the exam asks)

Q1. Deploy a `redis` pod using the `redis:alpine` image with the label `tier=db`.

```
k run redis --image=redis:alpine --labels=tier=db
```

Q2. Create a service `redis-service` to expose the existing `redis` pod inside the cluster on port 6379.

```
k expose pod redis --port=6379 --name=redis-service
```

Q3. Create a pod `custom-nginx` with the `nginx` image and container port 8080.

```
k run custom-nginx --image=nginx --port=8080
```

Q4. Create a pod `httpd` (image `httpd:alpine`) and a ClusterIP service `httpd` on port 80, in as few steps as possible.

```
k run httpd --image=httpd:alpine --port=80 --expose
```

> NOTE: One command makes the pod AND a ClusterIP service with the same name. This is the "fewest steps" answer.

Q5. Scale a deployment from 3 to 2 replicas.

```
k scale deployment <name> --replicas=2
```

> FORGET: Asked 2 times: how to make the service for a pod fast. Answer: `k expose pod <pod> --port=<p> --name=<svc>`, or `k run ... --port=<p> --expose` to create both at once.

## Deployments: kubectl create deployment

```
kubectl create deployment nginx --image=nginx
kubectl create deployment nginx --image=nginx --replicas=4
kubectl create deployment nginx --image=nginx --replicas=4 --port=80
```

## Services: expose vs create service

| | kubectl expose | kubectl create service |
|---|---|---|
| Takes selector from | the pod/deployment you point to | always sets `app=<name>` |
| Has --node-port flag | No (add `nodePort:` by hand) | Yes |
| Best when | the resource already exists | you need a nodePort quickly |

```
kubectl expose pod redis --port=6379 --name=redis-service --dry-run=client -o yaml
kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
kubectl create service clusterip redis-service --tcp=6379:6379 --dry-run=client -o yaml
kubectl create service nodeport nginx-service --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
```

- For `create service`, the type comes FIRST: `create service nodeport <name> ...`.
- `--tcp=PORT:TARGETPORT`. First number is the service port, second is the targetPort (the container port).
- `create service` has no `--selector` flag. It sets `app=<name>`. Edit the YAML if the task gives a different selector.
- With `expose`, the nodePort is not available as a flag. Open the file and add `nodePort: 30080` under the port.
- `expose` copies the labels of the pod as the selector.

## The fastest workflow

1. Generate the file: `kubectl run redis --image=redis --dry-run=client -o yaml > redis.yaml`
2. Edit if needed (`vi redis.yaml`).
3. Apply: `kubectl apply -f redis.yaml`
4. Verify: `kubectl get pods`

> WARNING: `--dry-run=client` only prints. Nothing is created until you run `kubectl apply -f`.

# Pods, Nodes and Namespaces

## Which pod runs on which node?

```
kubectl get pods -o wide
kubectl get pods -A -o wide
kubectl get pods -A -o wide --field-selector spec.nodeName=node01
kubectl get pods -A -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName
```

- `-o wide` adds the NODE and IP columns.
- `-A` means all namespaces.
- `--field-selector spec.nodeName=node01` shows only the pods on that node.

## Which pod is in which namespace?

```
k get pods -A                       # NAMESPACE is the first column
k get pods -A | grep <pod-name>     # find one pod's namespace
k get pods -n kube-system           # one namespace
```

> FORGET: Asked 2 times. `-A` = all namespaces. A pod you cannot find is usually in another namespace.

# kubectl explain and api-resources

## explain: read the YAML fields from the terminal

```
kubectl explain pod
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain pod.spec --recursive
```

- Use a dot path to go deeper: `pod.spec.containers`.
- It shows FIELDS and the TYPE of each field. `containers` is `[]Container`, which means a list of objects.
- `--recursive` prints ALL nested fields at once as a tree (names and types only, no descriptions). Use it to see the whole shape quickly, then pipe to grep: `kubectl explain pod.spec --recursive | grep -i affinity`.

## api-resources: names, short names, API groups

```
kubectl api-resources
kubectl api-resources --namespaced=false
kubectl api-resources | grep -i daemon
```

- Shows the plural name, SHORTNAMES (`po`, `svc`, `ds`, `rs`), the API group (use it for `apiVersion`) and the KIND.
- Use it when you forget a kind or the right `apiVersion`.

## To see inside a specific pod

```
kubectl describe pod httpd         # containers, image, ports, events
kubectl get pod httpd -o yaml      # full YAML
kubectl logs httpd                 # logs
kubectl exec -it httpd -- sh       # go inside the container
```

> FORGET: Asked 3 times about explain / api-resources. Remember: `explain` = field help, `api-resources` = list of object kinds.

# ReplicaSets and Scaling

## What is a ReplicaSet?

A ReplicaSet keeps a fixed number of identical pods running. If a pod dies, it creates a new one. A Deployment manages ReplicaSets for you and adds rolling updates.

## ReplicaSet YAML

```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-1
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: nginx
        image: nginx
```

- `apiVersion` must be `apps/v1`. Older `v1` is a common error in broken exam files.
- `selector.matchLabels` MUST match `template.metadata.labels`.

## Fast way to make a ReplicaSet file (there is no `kubectl create rs`)

```
kubectl create deployment replicaset-1 --image=nginx --replicas=2 --dry-run=client -o yaml > /root/replicaset-definition-1.yaml
```

Then open the file and:

- change `kind: Deployment` to `kind: ReplicaSet`
- delete the line `strategy: {}`
- check the labels and selector match

Then `kubectl apply -f /root/replicaset-definition-1.yaml`.

## Scaling

```
kubectl scale deployment <name> --replicas=3
kubectl scale rs <name> --replicas=3
kubectl scale statefulset <name> --replicas=3
```

- `kubectl scale` changes the LIVE object only. It does NOT edit your YAML file.
- It works on deployment, replicaset and statefulset.
- Scale the Deployment, not the ReplicaSet it owns. The Deployment would change it back.
- `kubectl scale -f file.yaml --replicas=3` only reads the object name from the file. The file is not changed, and the object must already exist.

## Changed the ReplicaSet template? Pods do not update!

If you edit the ReplicaSet and apply, the existing pods stay as they are. Only new pods use the new template. To refresh:

```
kubectl scale rs new-replica-set --replicas=0
kubectl scale rs new-replica-set --replicas=4
```

This was the fastest way in the lab. You can also delete the pods; the ReplicaSet creates new ones.

> A Deployment does this for you: it does a rolling update. Restart with `kubectl rollout restart deployment <name>`.

## Deleting ReplicaSets

```
kubectl delete rs rs1 rs2          # two by name
kubectl delete rs -l tier=frontend  # by label
kubectl delete rs --all             # all in this namespace
kubectl delete rs rs1 --cascade=orphan   # delete the RS but keep the pods
```

# create vs apply vs replace

| Command | What it does |
|---|---|
| `kubectl create -f file.yaml` | Creates the object. Fails if it already exists. |
| `kubectl apply -f file.yaml` | Creates it, or updates it if it exists. Remembers the file in an annotation. |
| `kubectl replace -f file.yaml` | Replaces an existing object. Fails if it does not exist. |
| `kubectl replace --force -f file.yaml` | Deletes and recreates the object. |

## The "last-applied-configuration" warning

```
Warning: resource replicasets/new-replica-set is missing the
kubectl.kubernetes.io/last-applied-configuration annotation ...
```

- Meaning: the object was made with `create` (or similar), and now you ran `apply` on it.
- It is only a warning. The change was applied ("configured"). Ignore it in the exam.
- To avoid it: use `apply` from the start, or `kubectl create --save-config`.

# Services

A Service gives pods a stable address. NodePort opens a port (30000-32767) on every node.

## NodePort service YAML

```
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  type: NodePort
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30080
  selector:
    name: simple-webapp
```

| Field | Meaning |
|---|---|
| port | The port of the Service itself |
| targetPort | The port of the container in the pod |
| nodePort | The port opened on every node (30000-32767) |
| selector | Labels of the pods this service sends traffic to |

## Is it faster to generate and edit? Yes.

```
kubectl create service nodeport webapp-service --tcp=8080:8080 --node-port=30080 --dry-run=client -o yaml > service-definition-1.yaml
```

Then edit the file. The generated selector is `app: webapp-service`. Change it to what the task says, for example `name: simple-webapp`. Then:

```
kubectl apply -f service-definition-1.yaml
kubectl get svc webapp-service
kubectl get endpoints webapp-service
```

> If `get endpoints` shows `<none>`, your selector does not match the pod labels. Fix the selector.

## Mistake seen in the lab

```
k create service webapp-service nodeport --tcp=8080:8080 ...
error: unknown flag: --tcp
```

Wrong word order. Correct: `k create service nodeport webapp-service --tcp=...`

> WARNING: The `>` redirect creates or empties the file BEFORE the command runs. A failed command can leave an empty file. Check with `cat`.

# Kubernetes Docs Search Tips (Exam Allows kubernetes.io)

In the exam you may open kubernetes.io/docs. If you forget a command, first try the terminal: `kubectl <command> --help` or `kubectl explain pods.spec`. Use the docs when you need a YAML example.

## What to type in the docs search box

| If you forgot... | Search for | Page you should land on |
|---|---|---|
| Any kubectl command | `kubectl Quick Reference` | kubectl Quick Reference (NOT "cheat sheet", that finds third-party sites) |
| Run / create commands | `kubectl usage conventions` | Usage Conventions (has `run` and `--dry-run` examples) |
| Pod command | `kubectl run` | kubectl run reference |
| Deployment command | `kubectl create deployment` | kubectl create deployment reference |
| Service from a resource | `kubectl expose` | kubectl expose reference |
| NodePort service command | `kubectl create service nodeport` | kubectl create service nodeport reference |
| Scale command | `kubectl scale` | kubectl scale reference |
| Labels on a node | `Assign Pods to Nodes` | Has `kubectl get nodes --show-labels` and nodeSelector and affinity YAML |
| Taints and tolerations | `Taints and Tolerations` | Has the taint command and toleration YAML |
| Node affinity YAML | `Assign Pods to Nodes` | Copy the affinity block, then edit |
| Static pod | `Static Pods` | Explains staticPodPath |
| LimitRange | `Limit Ranges` | YAML example |
| YAML example | `Deployment`, `Service`, `Pod` | Concept pages with YAML you can copy |

## Terminal helpers (fastest)

```
kubectl create --help
kubectl run --help
kubectl create service nodeport --help
kubectl explain pods
kubectl explain pods.spec.containers
```

> NOTE: I confirmed the reference pages and the flags above. I could not test the docs-site search box itself, so if a search gives odd results, use the page names in the table.

## Source pages

- kubectl Quick Reference: https://kubernetes.io/docs/reference/kubectl/quick-reference/
- Usage Conventions: https://kubernetes.io/docs/reference/kubectl/conventions/
- kubectl run, create deployment, expose, create service nodeport, scale: under https://kubernetes.io/docs/reference/kubectl/generated/

@@PART Part 2: Scheduling :: How pods get placed on nodes. Manual scheduling, labels, taints, affinity, resources, DaemonSets, static pods, multiple schedulers, admission controllers.

# Manual Scheduling and the Binding Object {domain=Workloads and Scheduling}

## How scheduling normally works

The kube-scheduler watches for pods that have no `nodeName`. It picks a node and sets it. If there is no scheduler, nobody sets it and the pod stays Pending.

## Manual scheduling: set nodeName yourself

```
spec:
  nodeName: node01
  containers:
  - name: nginx
    image: nginx
```

- Works only at creation time. You cannot change `nodeName` on a running pod.
- To "move" a pod: delete it and create it again with `nodeName`.
- It skips the scheduler completely, so taints and resources are not checked.

## Binding object (what the scheduler does)

If the pod already exists and has no node, you send a Binding to the API.

```
apiVersion: v1
kind: Binding
metadata:
  name: nginx
target:
  apiVersion: v1
  kind: Node
  name: node01
```

The scheduler does exactly this internally. In the exam, `nodeName` in the YAML is the simple way. For an existing Pending pod: delete and recreate (`k replace --force -f pod.yaml`).

## Pod is Pending. How to find the reason?

```
k get pod nginx -o wide       # NODE column is <none> when not scheduled
k describe pod nginx          # read the Events at the bottom
k get pods -n kube-system     # is kube-scheduler running?
```

- Events show a reason (for example: Insufficient cpu, untolerated taint).
- Events EMPTY and Node `<none>` = no scheduler is running. Check the kube-scheduler pod in `kube-system`.
- Fix path: scheduler broken, so look at its static pod file in `/etc/kubernetes/manifests`, or set `nodeName` by hand.

> NOTE: In the lab the pod `nginx` was Pending with Node `<none>` and no events. That is the exact "no scheduler" signal. Solved by checking and fixing the scheduler.

## Is a lab a single question or a task?

A task can be a whole question or a part of a multi-step question. Both appear in the exam. Treat every step as scored, so verify each one.

# Labels, Selectors and Annotations {domain=Workloads and Scheduling}

Labels are key=value tags on objects. Selectors filter objects by labels.

```
k get pods --show-labels
k get pods --selector env=dev
k get pods -l env=dev
k get pods -l env=dev --no-headers | wc -l       # count pods
k get pods -l env=prod,bu=finance,tier=frontend  # many labels
k get all -l env=prod                            # many object types
```

## The syntax rules (you broke these)

- Many labels: join with a COMMA and NO SPACES. `-l env=prod,bu=finance,tier=frontend`
- A space ends the selector. The next word is read as a pod name, so the command fails.
- `--selector=env` (no value) means: show pods that HAVE the key `env`, any value. It does not filter by `dev`.
- To count: `--no-headers | wc -l`.

> FORGET: Asked 3 times. `k get pods --selector=env=dev`. Many labels: `-l a=1,b=2,c=3` (comma, no spaces). `-l env` means key exists, not a value.

## Label a node

```
k label node node01 color=blue
k label node node01 color-          # remove label (dash at the end)
k get nodes --show-labels
k get node node01 --show-labels
k get nodes -l color=blue
```

- How many labels does a node have? `k describe node node01` and read Labels, or `k get node node01 --show-labels`.
- Value of one label, for example `beta.kubernetes.io/arch` on `node01`: run `k get node node01 --show-labels` and read it, or `k describe node node01 | grep arch`.

> FORGET: Asked 3 times: how to see node labels. `k get node node01 --show-labels`.

# Taints and Tolerations {domain=Workloads and Scheduling}

Taint = a "keep away" sign on a NODE. Toleration = a pass on a POD. Taints keep unwanted pods off a node. They do NOT force a pod onto a node.

## Taint format

```
key=value:effect
```

Example: `spray=mortein:NoSchedule`. Key is `spray`, value is `mortein`, effect is `NoSchedule`.

For `node-role.kubernetes.io/control-plane:NoSchedule`: key = `node-role.kubernetes.io/control-plane`, value = NONE (empty), effect = `NoSchedule`. A taint can exist with no value.

## Commands

```
k taint nodes node01 spray=mortein:NoSchedule        # add
k taint nodes node01 spray=mortein:NoSchedule-       # remove (dash at the end)
k describe node node01 | grep -i taint               # check
k describe node controlplane | grep -i taint
```

## The 3 effects

| Effect | Meaning |
|---|---|
| NoSchedule | New pods without a toleration are NOT placed here. Pods already running stay. |
| PreferNoSchedule | Scheduler tries to avoid the node, but may use it if there is no other. Soft. |
| NoExecute | New pods are not placed AND running pods without a toleration are evicted. |

## Toleration YAML (under spec of the pod)

```
spec:
  tolerations:
  - key: "spray"
    operator: "Equal"
    value: "mortein"
    effect: "NoSchedule"
```

- All values are in quotes in the docs. Key, value and effect must match the taint.
- `operator: Exists` needs no value: it matches any value of that key.
- Taint on a node + toleration on a pod = pod CAN go there. It is allowed, not forced. To force, use node affinity.

## Why the pod did not run: `k run bee --image=nginx --dry-run=client -o yaml > new-pod.yaml`

That command generates a file, nothing else. It does not create the pod. You must then edit the file and run `k apply -f new-pod.yaml`. (Also check that the dry-run flag is spelled `--dry-run=client` exactly.)

## Practice question

Q. Create a pod `bee` with image `nginx` and a toleration for `spray=mortein:NoSchedule`.

```
k run bee --image=nginx $do > bee.yaml
vi bee.yaml          # add tolerations under spec (same level as containers)
k apply -f bee.yaml
```

> NOTE: The control-plane node has the taint `node-role.kubernetes.io/control-plane:NoSchedule`. That is why normal pods go to the worker nodes only.

# Node Selector and Node Affinity {important} {domain=Workloads and Scheduling}

> IMPORTANT: This chapter is difficult. Re-read it twice before the exam. Anti-affinity is part of it.

## The goal

Taints push pods AWAY. nodeSelector and affinity PULL pods TOWARD certain nodes. Both work with node labels.

## Step 1: label the node

```
k label node node01 color=blue
```

## Option A: nodeSelector (simple)

```
spec:
  nodeSelector:
    color: blue
  containers:
  - name: nginx
    image: nginx
```

- Exact match only. One key=value. No OR, no NOT.
- If no node has the label, the pod stays Pending.

## Option B: node affinity (powerful)

```
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

| Type | Meaning |
|---|---|
| requiredDuringSchedulingIgnoredDuringExecution | HARD rule. Pod is placed only on a matching node, otherwise Pending. |
| preferredDuringSchedulingIgnoredDuringExecution | SOFT rule. Scheduler tries, but may place elsewhere. Uses weight 1-100. |

- "IgnoredDuringExecution" = if the label changes later, a running pod is NOT moved.
- Operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.
- `Exists` and `DoesNotExist` take NO `values:` section. Delete it.

## Preferred (soft) shape

```
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

Notice: required uses `nodeSelectorTerms`. Preferred uses `weight` plus `preference`.

## Anti-affinity

- NODE anti-affinity = use the operator `NotIn` (or `DoesNotExist`) to AVOID nodes with a label.

```
          - key: color
            operator: NotIn
            values:
            - blue
```

- POD affinity / anti-affinity = place pods near or away from OTHER PODS (not nodes). It uses `topologyKey`.

```
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
          - key: app
            operator: In
            values:
            - web
        topologyKey: kubernetes.io/hostname
```

Meaning: do not put this pod on a node that already has a pod with `app=web`. `topologyKey: kubernetes.io/hostname` means "per node". Typical use: spread replicas over different nodes.

## Deployment: where does the affinity go?

In a Deployment, affinity goes under `spec.template.spec`, NOT under the top-level `spec`. This is the number 1 mistake.

```
spec:
  template:
    spec:
      affinity:
        nodeAffinity: ...
```

## Practice questions

Q1. Set node affinity on the `blue` deployment so its pods run on `node01` only. Label `color=blue` on node01 if missing. Use `requiredDuringSchedulingIgnoredDuringExecution`, key `color`, value `blue`.

```
k label node node01 color=blue
k get deploy blue -o yaml > blue.yaml     # or: k edit deploy blue
vi blue.yaml                              # add affinity under spec.template.spec
k apply -f blue.yaml                      # or save inside k edit
k get pods -o wide                        # verify NODE column
```

- If you use `k edit deploy blue`, make sure the edit is SAVED. In the lab the pods did not change (same age and same pod hash), so the edit was never saved.
- Old pods on other nodes are replaced by a rolling update when the template changes. Wait, then check `-o wide`.

Q2. Create a deployment `red` (image `nginx`, 2 replicas) that runs on `controlplane` only. Use label key `node-role.kubernetes.io/control-plane`, which is already on the node.

```
k create deployment red --image=nginx --replicas=2 $do > red.yaml
vi red.yaml
```

Use `operator: Exists`. Then REMOVE the whole `values:` section. `Exists` must not have values.

```
          - key: node-role.kubernetes.io/control-plane
            operator: Exists
```

> NOTE: The controlplane has a NoSchedule taint. For `red` to actually run there you also need a toleration for `node-role.kubernetes.io/control-plane` with `operator: Exists` and `effect: NoSchedule`. Affinity alone does not beat a taint. Check `k get pods -o wide` after applying.

## Getting the YAML for an existing deployment

Created with `k create deployment`? Two ways:

```
k get deploy blue -o yaml > blue.yaml     # export the live object, edit, apply
k edit deploy blue                        # edit live, save and exit
```

> FORGET: Asked 4 times (node affinity). Placement fields go under `spec.template.spec`. `Exists` has NO values. Required = hard, preferred = soft. Copy the YAML from docs: search "Assign Pods to Nodes".

> WARNING: Taint + affinity together: the taint lets pods in, the affinity pulls them there. You often need BOTH to land on a tainted node.

# Resource Requests, Limits and LimitRange {domain=Workloads and Scheduling}

## Requests vs limits

- Request = the minimum the container is guaranteed. The scheduler uses it to pick a node.
- Limit = the maximum the container may use.

```
resources:
  requests:
    cpu: "1"
    memory: 1Gi
  limits:
    cpu: "2"
    memory: 2Gi
```

- CPU: `1` = 1 core, `100m` = 0.1 core (m = millicore).
- Memory: `256Mi`, `1Gi` (binary) or `256M`, `1G` (decimal). Do not confuse `m` (milli) in memory.
- Over the CPU limit: the container is THROTTLED (slowed). It is not killed.
- Over the memory limit: the container is OOMKilled (killed, restarted).
- Request bigger than any node has: the pod stays Pending (Insufficient cpu or memory).

## LimitRange (defaults per namespace)

A LimitRange sets default and min/max resources for containers in ONE namespace.

```
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
spec:
  limits:
  - default:
      memory: 512Mi
    defaultRequest:
      memory: 256Mi
    max:
      memory: 1Gi
    min:
      memory: 128Mi
    type: Container
```

| Field | Meaning |
|---|---|
| default | The DEFAULT LIMIT given to a container that has none |
| defaultRequest | The DEFAULT REQUEST given to a container that has none |
| max / min | Containers outside this range are rejected |

- Applies to NEW pods only. Running pods are not changed.
- It is per namespace. Use `-n <ns>`.
- Memory trick: `default` = limit, `defaultRequest` = request. Yes, the name is confusing.

## Changing resources of a RUNNING pod

Many pod fields cannot be edited in a running pod. Only a few can (image, activeDeadlineSeconds, tolerations additions). Resources cannot.

Pod made by `k run`, no controller:

```
k get pod mypod -o yaml > p.yaml
vi p.yaml                       # change resources
k replace --force -f p.yaml     # delete and recreate
```

Shortcut: run `k edit pod mypod`, change resources, save. It is rejected, but the file is saved as `/tmp/kubectl-edit-xxxx.yaml`. Then:

```
k replace --force -f /tmp/kubectl-edit-xxxx.yaml
```

Pod owned by a Deployment: easy, edit the Deployment. Pods are recreated by themselves.

```
k set resources deployment web --limits=cpu=200m,memory=512Mi --requests=cpu=100m,memory=256Mi
k edit deployment web
```

Change an image on a running pod (this one is allowed):

```
k set image pod/mypod nginx=nginx:1.25      # container-name=new-image
k edit pod mypod                            # change the image line
```

> FORGET: Asked 2 times. Running pod, change resources = `k replace --force -f` (pod) or `k set resources` / `k edit` (deployment). Only the image can be edited live on a plain pod.

# DaemonSets {domain=Workloads and Scheduling}

A DaemonSet runs ONE pod on EVERY node (and new nodes automatically). Used for log agents, monitoring, `kube-proxy`, network plugins.

## How to check if something is a DaemonSet

```
k get ds -A                                  # list all daemonsets
k get ds -n kube-system
k get pod <name> -n kube-system -o yaml | grep -A3 ownerReferences    # kind: DaemonSet
```

- The pod name looks like `kube-proxy-x7k2p` (name plus random suffix).
- Pods owned by a DaemonSet show `kind: DaemonSet` under ownerReferences.

## On how many nodes is the DaemonSet pod scheduled?

```
k get ds kube-proxy -n kube-system
```

Read the DESIRED column (also CURRENT, READY). DESIRED = number of nodes the pods are scheduled on.

## Create a DaemonSet (no `kubectl create daemonset`)

```
k create deployment fluentd --image=registry.k8s.io/fluentd-elasticsearch:1.20 -n kube-system $do > ds.yaml
vi ds.yaml
```

In the file:

- change `kind: Deployment` to `kind: DaemonSet`
- delete the `replicas:` line
- delete `strategy: {}`

```
k apply -f ds.yaml
k get ds -n kube-system
```

Names must be lowercase. `FluentD` fails. Use `fluentd`.

> FORGET: Asked 3 times. `kubectl create daemonset` DOES NOT EXIST. Generate a Deployment and change the kind (delete replicas and strategy). Names are lowercase.

# Static Pods {important} {domain=Workloads and Scheduling}

> IMPORTANT: Static pods are hard and often asked. The idea: the kubelet runs pods straight from YAML files on the node, with no API server and no scheduler.

## What is a static pod?

- The kubelet watches a folder on its own node. Every YAML file in it becomes a pod.
- The kubelet creates, restarts and removes the pod based on the file. No API server needed.
- The API server shows a read-only copy called a MIRROR POD. Its name ends with the node name, for example `static-busybox-controlplane`.
- The control-plane components (apiserver, etcd, scheduler, controller-manager) are static pods. That is how a cluster can start with no API server.
- You cannot delete a static pod with `kubectl delete`. The kubelet recreates it. You must remove the file.

## Where is the folder? (staticPodPath)

Default: `/etc/kubernetes/manifests`. But it can be changed. Always check:

```
ps -ef | grep kubelet                    # find --config=/var/lib/kubelet/config.yaml
grep staticPodPath /var/lib/kubelet/config.yaml
```

> NOTE: In the lab the path was `staticPodPath: /etc/just-to-mess-with-you`. Do NOT assume the default. The task can change it on purpose.

## Find static pods

```
k get pods -A -o wide                   # name ends with the node name
k get pod <name> -n <ns> -o yaml | grep -A4 ownerReferences     # kind: Node
```

Static pods have `ownerReferences` with `kind: Node`. Which node? Look at the suffix of the name or the NODE column.

## Create a static pod

Generate the YAML with kubectl, write it straight into the folder:

```
k run static-busybox --image=busybox $do --command -- sleep 1000 > /etc/kubernetes/manifests/static-busybox.yaml
```

- Yes, you can use kubectl to generate the YAML. kubectl needs the API server only for creating objects. `--dry-run=client` does not talk to the cluster.
- Run it on the node that must host the pod (use `ssh node01` first if the task says another node).
- The file name does not matter. The pod name comes from `metadata.name`.
- Wait around 20-60 seconds, then `k get pods`.
- Namespace: the pod is in the namespace written in the file (default if none).

## Edit a static pod (change the image)

```
vi /etc/kubernetes/manifests/static-busybox.yaml     # change the image line, save
```

- `kubectl edit` is useless: the mirror pod is read-only and the kubelet overwrites it.
- The kubelet notices the file change by itself (about a minute). It then recreates the container with the new image.
- The pod is not "terminated" and removed. The container restarts with the same pod name. If it seems stuck, check with `k describe pod` (image field) and `k get pod` (age or restarts).
- If it does not change: check the file really saved, and that you edited the file in the real `staticPodPath`.

## Delete a static pod (remote node)

If the pod runs on `node01`, the file is on `node01`. Doing `rm` on the controlplane will not work. That is why the task says to SSH.

```
k get pods -A -o wide                 # find the node of static-greenbox
ssh node01                            # password if asked: newRootP@ssw0rd (from the task)
ps -ef | grep kubelet                 # find the config
grep staticPodPath /var/lib/kubelet/config.yaml
rm /that/folder/static-greenbox.yaml
exit
k get pods                            # gone after a short wait
```

## How does kubectl work with no API server?

It does not. For static pods the kubelet works alone. Without the API server `kubectl` cannot connect. You use `crictl` on the node:

```
crictl ps                  # running containers on this node
crictl pods                # pods on this node
```

> FORGET: Asked 7+ times (mirror pod, path, edit, delete). Steps: 1) `grep staticPodPath /var/lib/kubelet/config.yaml`  2) the file lives ON THE NODE where the pod runs  3) edit or remove the file, not the pod  4) wait about a minute, then check.

# Priority Classes {domain=Workloads and Scheduling}

Some pods matter more than others. A PriorityClass gives a pod a number. A bigger number means a more important pod.

## What the number does

- Order: the scheduler places pending pods with the bigger number first.
- Preemption: if there is no room on any node, the scheduler can push out (evict) pods with a smaller number to make room for the waiting pod. It does this only when the waiting pod has the higher number.
- The pushed-out pods get their normal shutdown time (default 30 seconds).

## The YAML

```
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "Use for important pods only"
```

Fast way (my knowledge, not on the docs page; check `k create priorityclass -h`):

```
k create priorityclass high-priority --value=1000000 --description="important"
```

A pod uses it with `priorityClassName` under `spec`, next to `containers`:

```
spec:
  priorityClassName: high-priority
  containers:
  - name: nginx
    image: nginx
```

In a Deployment it goes under `spec.template.spec`.

## Rules to remember

| Rule | Detail |
|---|---|
| Namespace | None. A PriorityClass is for the whole cluster |
| `value` | Required. A whole number up to 1,000,000,000. Bigger numbers are kept for built-in classes |
| Name | Cannot start with `system-` |
| Pod with no class | Priority 0 (unless a default class exists) |
| `globalDefault: true` | New pods with no `priorityClassName` get this class. Only ONE class can be the default |
| Class name does not exist | The pod is rejected |
| Built-in classes | `system-cluster-critical` (2000000000) and `system-node-critical` (2000001000) |

> IMPORTANT: You can create MANY PriorityClasses in one cluster (for example low, medium and high). Only ONE of them can have `globalDefault: true`. A PriorityClass is not "one per cluster".

## A class that never pushes anyone out

Add `preemptionPolicy: Never` to the PriorityClass. Its pods go first in the queue, but they never evict other pods. The default is `PreemptLowerPriority`.

```
preemptionPolicy: Never
```

## Traps

> FORGET: A new `globalDefault` class does NOT change pods that already exist. It only affects pods created after it.

> NOTE: Deleting a PriorityClass does not change running pods. But new pods can no longer use it.

> NOTE: You cannot change the priority of a running pod (my knowledge). Delete and recreate it.

> WARNING: A very high number on a normal pod can push out other pods. Use high numbers with care.

## Commands

```
k get priorityclass
k get pc
k describe pod NAME
k get pod NAME -o jsonpath='{.spec.priority}'
```

- `pc` is the short name (my knowledge).
- `k describe pod` shows Priority and Priority Class Name.
- `.spec.priority` is the number the pod really got.

## Exam wording

| Task says | Do |
|---|---|
| "Create a PriorityClass with value X" | PriorityClass YAML or `k create priorityclass` |
| "Make pod P use it" | `priorityClassName` under `spec`. A bare pod must be recreated |
| "Use it by default for new pods" | `globalDefault: true` |
| "It must not evict other pods" | `preemptionPolicy: Never` |
| "Pod is rejected, class not found" | Create the class first, or fix the name |

## Practice questions

1. Is a PriorityClass namespaced?
2. A pod uses a class name that does not exist. What happens?
3. A pod has no class and there is no default class. What is its priority?
4. Where does `priorityClassName` go in a Deployment?
5. How do you make a class that never evicts other pods?

Answers: 1) No, it is for the whole cluster. 2) The pod is rejected. 3) 0. 4) `spec.template.spec`. 5) `preemptionPolicy: Never` on the class.

# Multiple Schedulers {domain=Workloads and Scheduling}

You can run more than one scheduler. A pod chooses which one with `schedulerName`.

## Use a custom scheduler in a pod

```
spec:
  schedulerName: my-scheduler
  containers:
  - name: nginx
    image: nginx
```

- No `schedulerName` = the default scheduler.
- If the named scheduler is not running, the pod stays Pending with no events. Same sign as "no scheduler".
- Check which scheduler took the pod: `k get events -o wide` or `k describe pod` (Events show `Scheduled` from `my-scheduler`).

## How a second scheduler is deployed (concept)

- Run it as a pod (usually in `kube-system`) using the same kube-scheduler image.
- Give it its own name through a KubeSchedulerConfiguration file (`profiles` > `schedulerName: my-scheduler`) passed with `--config`.
- Leader election: only needed if you run several copies of the same scheduler for HA. Set `leaderElect: false` for a single copy, or use a different `lockObjectName`.
- It needs RBAC (a ServiceAccount and bindings) to read pods and nodes.

```
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
leaderElection:
  leaderElect: false
```

> NOTE: In the exam, expect: create the pod with `schedulerName`, or check why a pod is Pending. Writing the whole scheduler setup from scratch is unlikely. I wrote the field names from my own knowledge of the config file, so check the docs page "Configure Multiple Schedulers" if needed.

# Admission Controllers (Concept Only) {domain=Cluster Architecture}

## Where it sits

Every API request goes through three steps:

1. Authentication: who are you?
2. Authorization (RBAC): are you allowed?
3. Admission: should this object be changed or rejected? Then it is saved in etcd.

- Mutating admission runs first (it can CHANGE the object, for example add defaults).
- Validating admission runs after (it can only accept or REJECT).
- Examples: `LimitRanger` (applies LimitRange defaults), `ResourceQuota`, `NamespaceLifecycle` (blocks creating objects in a namespace being deleted), `DefaultStorageClass`, `ServiceAccount`, `NodeRestriction`.

> NOTE: The list of default plug-ins is from my own knowledge and changes between versions. To check the real list on the cluster, use the commands below.

## Check and change plug-ins

They are flags of the kube-apiserver, which is a static pod.

```
grep enable-admission-plugins /etc/kubernetes/manifests/kube-apiserver.yaml
grep disable-admission-plugins /etc/kubernetes/manifests/kube-apiserver.yaml
```

To enable one, edit the file and add it to the flag:

```
- --enable-admission-plugins=NodeRestriction,LimitRanger
- --disable-admission-plugins=DefaultStorageClass
```

- The kubelet restarts the API server by itself when the manifest changes. It usually takes about 1-2 minutes. During it `kubectl` gives "connection refused". Watch with `crictl ps | grep kube-apiserver` (on the controlplane).
- Before editing, copy a backup OUTSIDE the manifest folder: `cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/apiserver.bak`. A backup inside the folder is read as a second static pod.
- A typo or a bad plug-in = the API server will not start, and you lose kubectl. Restore the backup file to fix it.

> WARNING: `ImagePolicyWebhook` needs a configuration file and flag (`--admission-control-config-file`). If you enable it with no configuration, the API server will most likely fail to start. Do not enable plug-ins that need extra config unless the task gives the config.

## Webhooks: do I need to learn the setup?

- Mutating and Validating admission WEBHOOKS let an outside service change or reject objects. Know the idea (the two types and the order). That is enough.
- Skip the full setup (certificates, a webhook server, `MutatingWebhookConfiguration`). It is low value for the CKA, so the time is better spent on Troubleshooting (30%).
- Correction (2026-10-08): the v1.35 curriculum says only "Configure Pod admission and scheduling (limits, node affinity, etc.)". That means LimitRange, resource limits and affinity, covered above. Admission plug-in flags are NOT listed, so keep the apiserver flag editing at concept level. The commands above are for reference only.

@@PART Part 3: Logging and Monitoring :: Resource usage with kubectl top and container logs with kubectl logs. Part of the Troubleshooting domain (30%).

# Monitoring Resource Usage (kubectl top) {domain=Troubleshooting}

`kubectl top` shows live CPU and memory use of nodes and pods. The data comes from the Metrics Server, a small add-on that collects usage from every kubelet.

```
k top node
k top pod
k top pod -A
k top pod -A --sort-by=cpu
k top pod -A --sort-by=memory
k top pod mypod --containers
k top pod -l app=web
k top pod -A --sort-by=cpu --no-headers | head -1
```

| Flag | Meaning |
|---|---|
| -A | All namespaces. Without it only the default namespace is shown |
| --sort-by=cpu | Highest CPU first. Also `--sort-by=memory` |
| --containers | One line per container inside the pod (for multi-container pods) |
| -l app=web | Only pods with this label |
| --no-headers | Hide the title row. Handy with `head -1` to get the top one |

## How to read the output

- CPU is in millicores: `250m` = 0.25 of one core. `1` = a full core.
- Memory is in Mi: `128Mi`.
- `k top node` also shows CPU% and MEMORY%, which is usage against what the node has.

## Practice questions

Q1. Which node uses the most CPU?  `k top node` and read the CPU column.

Q2. Which pod uses the most memory? Write its name to a file.

```
k top pod -A --sort-by=memory --no-headers | head -1
```

> NOTE: In exam answers the pod name is column 2 (column 1 is the namespace when you use `-A`).

## If `k top` fails

```
error: Metrics API not available
```

- Meaning: the Metrics Server is not installed or not ready. It is not a problem with your command.
- Check: `k get pods -n kube-system | grep metrics`
- Data is not instant. A new Metrics Server needs about a minute before the first numbers appear.
- Metrics Server shows only the current moment. It does not keep history and is not a full monitoring tool like Prometheus.

# Container Logs (kubectl logs) {domain=Troubleshooting}

Logs are what the container wrote to its standard output. `kubectl logs` reads them.

```
k logs mypod
k logs mypod -f
k logs mypod --tail=20
k logs mypod --since=1h
k logs mypod --timestamps
k logs mypod --previous
k logs mypod -c sidecar
k logs mypod --all-containers=true
k logs -l app=web
k logs deployment/web
k logs mypod -n dev
```

| Flag | Meaning |
|---|---|
| -f | Follow. Keeps streaming new lines. Stop with Ctrl+C |
| --tail=20 | Only the last 20 lines |
| --since=1h | Only lines from the last hour. Also `30m`, `10s` |
| --timestamps | Adds the time before each line |
| --previous | Logs of the LAST run of a container that crashed and restarted |
| -c NAME | Pick one container in a multi-container pod |
| --all-containers=true | Logs from every container in the pod |
| -l app=web | Logs from all pods with this label |
| -n dev | The pod is in the namespace `dev` |

## Pod with more than one container

```
k logs <pod-name> -c <container-name>
```

Example: `k logs webapp -c sidecar`

Do not know the container names? Check:

```
k get pod webapp -o jsonpath='{.spec.containers[*].name}'
k describe pod webapp          # read the Containers section
```

- Without `-c`, newer kubectl may pick a default container and print `Defaulted container X out of: X, Y`. You can read the wrong container without noticing.
- Init containers use the same flag: `k logs mypod -c <init-container-name>`. Use it when the pod is stuck in `Init:0/1`.
- `k exec -it mypod -c sidecar -- sh` uses the same `-c` flag.

> FORGET: Asked 1 time (so far). Multi-container pod logs: `k logs <pod> -c <container>`. Find the names with `k describe pod <pod>`.

## Crashing pod: the debug order

1. `k get pods` shows the STATUS (CrashLoopBackOff, Error, ImagePullBackOff).
2. `k describe pod <pod>` and read the Events at the bottom. This usually gives the reason.
3. `k logs <pod>` shows what the app printed.
4. `k logs <pod> --previous` shows the last crashed run. A restarting container often has empty current logs.

> NOTE: `logs` says what the app said. `describe` says what Kubernetes did. In the exam you need both. Image pull errors and scheduling problems show only in `describe`, never in `logs`.

@@PART Part 4: Application Lifecycle Management :: Rolling updates, commands and args, ConfigMaps and Secrets, multi-container pods, autoscaling. Part of Workloads and Scheduling (15%).

# Rolling Updates and Rollbacks {domain=Workloads and Scheduling}

Rollouts apply to Deployments (also StatefulSets and DaemonSets). A bare pod or a ReplicaSet gets no rollout.

## What a rollout is

When the pod template of a Deployment changes (image, env, resources), Kubernetes creates a NEW ReplicaSet and moves pods over to it. The old ReplicaSet stays at 0 pods. That is what makes a rollback possible.

- Only changes under `spec.template` start a rollout.
- `k scale` changes only the replica count. It does NOT create a new revision.

## Strategies

| Strategy | Behaviour |
|---|---|
| RollingUpdate (default) | Replaces pods a few at a time. No downtime |
| Recreate | Kills ALL old pods first, then starts new ones. Downtime |

```
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

- `maxSurge`: how many EXTRA pods may exist above `replicas` during the update.
- `maxUnavailable`: how many pods may be missing during the update.
- Both default to 25%. A plain number such as `1` also works.

## Change the strategy to Recreate

Two edits, both needed:

1. Change `type: RollingUpdate` to `type: Recreate`.
2. DELETE the whole `rollingUpdate:` block (that line and the `maxSurge` and `maxUnavailable` lines under it).

```
spec:
  strategy:
    type: Recreate
```

If you leave the `rollingUpdate` block, the API rejects it: `rollingUpdate: Forbidden: may not be specified when strategy type is 'Recreate'`.

```
k edit deployment frontend
k get deploy frontend -o jsonpath='{.spec.strategy.type}'      # check: Recreate
```

Going back to RollingUpdate needs no deletions. Set the type and the defaults apply.

## Commands to memorise

```
k set image deployment/web nginx=nginx:1.25      # start an update
k rollout status deployment/web                  # watch it finish
k rollout history deployment/web                 # list revisions
k rollout history deployment/web --revision=2    # look at one revision
k rollout undo deployment/web                    # back one revision
k rollout undo deployment/web --to-revision=1    # back to a chosen one
k rollout restart deployment/web                 # restart all pods, same image
k rollout pause deployment/web                   # batch several edits
k rollout resume deployment/web
```

> IMPORTANT: In `set image`, the part before `=` is the CONTAINER name inside the deployment, not the deployment name and not a name from some other file. Run `k describe deploy web` first and read the Containers section.

```
k get deploy web -o jsonpath='{.spec.template.spec.containers[*].name}'
k set image deployment/web '*=nginx:1.25'        # all containers (single-container only)
```

> FORGET: Asked 2 times. `k set image deployment/frontend alpine-curl=...` failed with `unable to find container named "alpine-curl"`. The name came from a DIFFERENT file (a curl pod). Always `describe` the deployment you are changing and copy the container name from there.

## Record why a change happened

```
k annotate deployment web kubernetes.io/change-cause="update to 1.25"
```

- This fills the CHANGE-CAUSE column of `rollout history` (otherwise `<none>`).
- The old `--record` flag is deprecated. Use the annotation, after the change.

## Practice questions

Q1. Update `frontend` to `nginx:1.25` and make sure the rollout finishes.

```
k set image deployment/frontend nginx=nginx:1.25
k rollout status deployment/frontend
```

Q2. The update broke the app. Roll back.

```
k rollout undo deployment/frontend
```

Q3. A bad tag (`nginx:9.9`) leaves new pods in ImagePullBackOff. What happens?

- `rollout status` hangs on "Waiting for deployment rollout to finish".
- With the default 25% settings the old pods keep running, so the app stays up.
- Fix: `k rollout undo deployment/frontend`. Press Ctrl+C to stop waiting.

> WARNING: `rollout undo` fixes the live object only. If your YAML file still has the bad image, a later `k apply -f` brings the bad version back.

# Commands and Arguments {domain=Workloads and Scheduling}

## Docker to Kubernetes

| Docker | Kubernetes YAML |
|---|---|
| ENTRYPOINT | `command` |
| CMD | `args` |

```
containers:
- name: ubuntu
  image: ubuntu
  command: ["sleep"]
  args: ["2000"]
```

- `command` replaces the image's ENTRYPOINT. `args` replaces its CMD.
- Only `args` set: the image's ENTRYPOINT stays and receives your args.
- `command` set: the image's CMD is ignored unless you also set `args`.
- One word per list item. `["sleep", "2000"]` is right. `["sleep 2000"]` fails because no program has that name.
- Numbers in `args` must be quoted: `"2000"`.

## `--` versus `--command` in `k run`

| | What it is | What it does |
|---|---|---|
| `--` | A separator, not a pod setting | Tells kubectl: stop reading flags, the rest goes to the container |
| `--command` | A real kubectl flag | Tells kubectl: put those words in `command`, not `args` |

```
k run web --image=kodekloud/webapp-color -- --color=green          # args only
k run web --image=ubuntu --command -- sleep 2000                   # command
```

- No `--command`: everything after `--` becomes `args`.
- With `--command`: everything after `--` becomes `command`.
- `--` is always needed when words follow, so kubectl does not read `--color=green` as its own flag.
- Never write `--command` without `--` after it.

## Practice question

Q. Create pod `webapp-green` with image `kodekloud/webapp-color` and pass `--color=green` as ARGS, not as a command.

```
k run webapp-green --image=kodekloud/webapp-color -- --color=green
k get pod webapp-green -o jsonpath='{.spec.containers[0].args}'
```

> FORGET: Asked 2 times. "As args, not as a command" means leave `--command` OUT. The only difference between the two forms is the word `--command`.

## Changing command or args on a running pod

You cannot. A running pod accepts live changes only to: image, `activeDeadlineSeconds`, added tolerations, `terminationGracePeriodSeconds`. Error: `pod updates may not change fields other than ...`.

```
k replace --force -f ubuntu-sleeper-3.yaml     # delete and recreate from the file
```

> FORGET: Asked 4 times (resources, args, env, envFrom). A bare pod (made with `k run`) NEVER takes `k apply` for these. Use `k replace --force -f file.yaml`. `apply` gives the Forbidden error and the last-applied warning.

| What you change | On a running bare pod |
|---|---|
| image | `k set image` or `k edit` |
| command, args, resources, env, envFrom | `k replace --force -f` |
| Same change on a Deployment | `k edit deploy` (pods are replaced for you) |

# ConfigMaps and Secrets {important} {domain=Workloads and Scheduling}

> IMPORTANT: This chapter is hard for me. Learn ONE method (steps below) and use it every time. The other ways are extras.

## What they are

- ConfigMap: normal settings (key and value pairs). Secret: sensitive values, stored base64-encoded. They work almost the same way.
- Secret values are encoded, NOT encrypted. Anyone who can read the Secret can decode it.
- Encryption at rest is not in the CKA curriculum (v1.35, checked 2026-10-07). Skip it.

## The ONE method: 5 steps

Step 1. Create the object (one line, no YAML).

```
k create cm app-config --from-literal=APP_COLOR=blue --from-literal=APP_MODE=prod
k create secret generic db-secret --from-literal=DB_User=root --from-literal=DB_Password=P@ssw0rd
```

- `generic` is required for a Secret.
- `--from-literal=KEY=value`: one flag per key. `--from-file=FILE`: the file name is the key and the file content is ONE value. `--from-env-file=FILE`: each KEY=value line is its own key.
- Check: `k get cm`, `k get secret`, `k describe cm app-config`.

Step 2. Get the pod YAML.

```
k get pod mypod -o yaml > pod.yaml                 # existing pod
k run mypod --image=nginx $do > pod.yaml           # new pod
```

Step 3. Add ONE block inside the container, at the same level as `image:`. Decide with the task wording:

| Task says | Use |
|---|---|
| "all keys", "envFrom", "load from" | `envFrom` |
| "only the X key", "one key" | `env` with a KeyRef |

All keys:

```
    envFrom:
    - configMapRef:           # secretRef for a Secret
        name: app-config      # the OBJECT name from k get cm
```

One key only:

```
    env:
    - name: APP_COLOR             # env var the APP reads
      valueFrom:
        configMapKeyRef:          # secretKeyRef for a Secret
          name: app-config        # the OBJECT name
          key: APP_COLOR          # a key inside it
```

Step 4. Check syntax, then recreate the pod.

```
k apply -f pod.yaml --dry-run=client
k replace --force -f pod.yaml
```

Step 5. Verify.

```
k exec mypod -- env | grep APP_COLOR
```

For a Deployment, use `k edit deploy <name>` instead of Steps 2 and 4, and put the same block under `spec.template.spec.containers`.

## Which name is which?

```
env:
- name: APP_COLOR                   # 1) env var name the app reads
  valueFrom:
    configMapKeyRef:
      name: webapp-config-map       # 2) the ConfigMap object name
      key: APP_COLOR                # 3) the key inside that ConfigMap
```

| Field | Where the value comes from |
|---|---|
| First `name:` (env var) | The task text, or the existing pod env. What the app expects |
| `name:` under the Ref | `k get cm` or `k get secret` |
| `key:` | `k describe cm NAME` |

With `envFrom` there is only the object name. Every key becomes an env var with the same name.

> FORGET: Asked 3 times ("what do I put as name?"). Say it as a sentence: "The app reads APP_COLOR. Its value comes from key APP_COLOR of the ConfigMap webapp-config-map." The first name is for the app. The second name is for Kubernetes.

## Spelling table (do not mix)

| Place | ConfigMap | Secret |
|---|---|---|
| One key as env | `configMapKeyRef` | `secretKeyRef` |
| All keys as env | `configMapRef` | `secretRef` |
| Volume | `configMap:` with `name:` | `secret:` with `secretName:` |

## Worked example: webapp-pod loads ALL keys of db-secret

Task: configure `webapp-pod` to load env from `db-secret` using `envFrom` with `secretRef`.

```
spec:
  containers:
  - image: kodekloud/simple-webapp-mysql
    name: webapp-pod
    envFrom:
    - secretRef:
        name: db-secret
```

- Remove any half-written `env:` block with an empty `name:`.
- Keep the container `name:`. It is required.
- Then `k replace --force -f pod.yaml` and `k exec webapp-pod -- env | grep DB_`.
- Keys keep their exact spelling and case (`DB_Host`, `DB_Password`, `DB_User`).

## Worked example: only the APP_COLOR key

Task: the pod must use only the `APP_COLOR` key of ConfigMap `webapp-config-map`. The map also has `APP_OTHER`.

- `envFrom` would load `APP_OTHER` too, so it is WRONG here.
- Use `env` with `configMapKeyRef` (Step 3, second block).

## Secrets in YAML: base64, stringData, or just use the command

| Way | What you write |
|---|---|
| `data:` | Base64 text. You encode it first (command below the table) |
| `stringData:` | Plain text. The API server encodes it. `stringData` is write-only and never shown when you fetch the Secret |
| `k create secret generic ...` | Plain text on the command line. kubectl encodes it. BEST in the exam |

```
echo -n 'P@ssw0rd' | base64                                               # encode
k get secret db-secret -o jsonpath='{.data.DB_Password}' | base64 -d      # read a value
```

- Always `echo -n`. Without `-n` a newline is added and the password stops working.
- Plain text under `data:` is rejected or stored wrong.

## Count and read

```
k get secrets --no-headers | wc -l            # how many Secrets
k describe secret dashboard-token             # the Data section lists keys and sizes
```

A Secret with `ca.crt`, `namespace` and `token` under Data has 3 keys. The question may ask for keys in one Secret, or the number of Secrets, so read it twice.

## Behaviour on change

- Env vars from a ConfigMap or Secret do NOT update in a running pod. Recreate the pod, or `k rollout restart deployment X`.
- Volume files do update after a short delay (not with `subPath`).
- Pod in `CreateContainerConfigError`: the object or key is missing. `k describe pod` names it in Events.

## YAML errors I hit (how to read them)

| Error | Meaning and fix |
|---|---|
| `cannot restore slice from map` | A list item lost its `-`. `containers:` needs `- ` before the first field |
| `did not find expected key` | Bad indentation. Lines at the wrong depth, or `- env:` and `- name:` joined on one line |
| `pod updates may not change fields other than ...` | You used `apply` on a running pod. Use `k replace --force -f` |
| `spec.containers[0].name: Required value` | The container has no `name:` |

Check any file before applying: `k apply -f pod.yaml --dry-run=client`. In vi, `:set list` shows tabs.

> FORGET: YAML indentation errors x3 in one lab. Rules: one space after a dash (`- env:`); a list inside a key can start at the same column as the key; never put two `-` items on one line.

## If you see volumes (extra, not the main way)

```
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: cfg
      mountPath: /etc/config
  volumes:
  - name: cfg
    configMap:
      name: app-config
```

Each key becomes a file. For a Secret use `secret:` with `secretName:`.

# Multi-Container Pods and Init Containers {domain=Workloads and Scheduling}

## Two containers side by side

Both go in the same `containers:` list. This is NOT `initContainers`.

```
spec:
  containers:
  - name: <first-name>
    image: <first-image>
    command: ["<cmd>", "<arg>"]      # only if this container needs it
  - name: <second-name>
    image: <second-image>
```

- One dash per container. Every container needs its own `name:` and `image:`.
- `command` sits inside the container it belongs to, at the same level as `image:`.
- Start with `k run NAME --image=IMG $do > pod.yaml`, then add the second item.
- `READY 2/2` means both containers run. `1/2` means one is exiting. A `busybox` container with no command exits at once, so give it `sleep 1000`.
- Logs and shell need the container name: `k logs POD -c NAME`, `k exec -it POD -c NAME -- sh`.

## Init containers

| Field | Used for |
|---|---|
| `containers:` | Containers that run together for the whole life of the pod |
| `initContainers:` | Setup steps. Run first, ONE AFTER ANOTHER, each must finish before the next |

- The main containers start only after ALL init containers finish.
- Status shows `Init:0/2`, then `Init:1/2`, then `PodInitializing`, then `Running`.
- A pod stuck in `Init:0/1`: `k logs POD -c <init-container-name>`.

## Find the pod that has an init container

```
k get pods -o custom-columns=POD:.metadata.name,INIT:.spec.initContainers[*].name
k describe pod POD | grep -A5 "Init Containers"
k get pod POD -o jsonpath='{.spec.initContainers[*].name}'
```

Pods with no init container show `<none>` in the INIT column. Add `-A` for all namespaces.

## How long until the application is available?

Init containers run in sequence, so the wait is the SUM of their run times.

```
k describe pod purple          # read the command of each init container
k get pod purple -w            # watch Init:0/2 change
```

- Example only: `sleep 600` plus `sleep 1200` = 1800 seconds = 30 minutes. Use your own pod's numbers.
- Add them. Do not take the longest.
- `sleep 600` is seconds. A suffix such as `5m` means minutes. Convert to the unit the question asks for.

> FORGET: Asked 2 times (init container detection, wait time). Detect with `.spec.initContainers`. Wait time = add the sleeps.

# Autoscaling: HPA and VPA {domain=Workloads and Scheduling}

| | HPA | VPA |
|---|---|---|
| Changes | The NUMBER of pods | The CPU and memory requests of each pod |
| Built into Kubernetes | Yes | No. A separate add-on |
| Exam priority | High. Likely hands-on | Concept only |

## HPA (Horizontal Pod Autoscaler)

It watches average CPU (or memory) of a workload's pods and adds or removes pods to stay near a target. It never changes nodes.

Three requirements:

1. Metrics Server is running (the same one `k top` needs).
2. The pods have a CPU `requests` value.
3. The target is a Deployment, ReplicaSet or StatefulSet.

> IMPORTANT: For HPA to show data, the Deployment YAML must have `resources.requests.cpu` on EVERY container. HPA percentages are percent of the REQUEST. No CPU request means TARGETS shows `<unknown>`.

```
k set resources deployment web --requests=cpu=100m
```

```
spec:
  template:
    spec:
      containers:
      - name: web
        image: nginx
        resources:
          requests:
            cpu: 100m
```

- Changing resources changes the pod template, so a rollout happens. Wait for the new pods.
- A memory target needs `requests.memory`.
- A CPU `limits` with no `requests` makes Kubernetes copy the limit into the request. Do not rely on it. Write `requests`.

## Create an HPA

```
k autoscale deployment web --cpu-percent=50 --min=2 --max=6
k get hpa
```

| Flag | Meaning |
|---|---|
| --cpu-percent=50 | Target average CPU, as a percent of the request |
| --min=2 | Never fewer than 2 pods |
| --max=6 | Never more than 6 pods |

> NOTE: Newer kubectl versions are moving from `--cpu-percent` to `--cpu=50%`. If one is rejected, check `k autoscale --help` and use the other.

YAML form (autoscaling/v2):

```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

- `scaleTargetRef.name` must match the Deployment name exactly.
- Memory target: change `name: cpu` to `name: memory`.
- Docs search: "Horizontal Pod Autoscaling".

## How it decides

```
desired pods = ceil( current pods x current usage / target )
```

Example: 2 pods at 100% with a 50% target gives ceil(2 x 100 / 50) = 4. Scale-up is quick. Scale-down waits about 5 minutes (stabilization).

## Check and debug

```
k get hpa -w
k describe hpa web               # Events and Conditions explain problems
k top pod
```

`TARGETS` of `<unknown>/50%`, in order of likelihood: 1) no CPU requests on the pods, 2) Metrics Server missing or not ready, 3) pods just created, wait a minute.

Practice: Q1. Autoscale `web` between 2 and 6 replicas at 50% CPU: `k autoscale deployment web --cpu-percent=50 --min=2 --max=6`. Q2. HPA shows `<unknown>`: `k describe hpa`, `k top pod`, check `resources` in the Deployment.

> FORGET: Noted on request (1 time). HPA needs CPU requests in the Deployment YAML, or TARGETS stays `<unknown>`.

## VPA (Vertical Pod Autoscaler) - concept

It looks at what pods really use and recommends or sets better CPU and memory requests. It is not part of core Kubernetes. Do not use HPA and VPA on the same metric for the same workload.

| Mode | What VPA does | Status |
|---|---|---|
| Off | Only writes recommendations | Current |
| Initial | Sets resources only when a pod is created | Current |
| Recreate | Sets at creation and evicts and recreates running pods | Current |
| InPlaceOrRecreate | Tries to resize the running pod in place, falls back to recreate | New. GA from VPA 1.6.0 |
| InPlace | Resizes in place only. Never evicts. Retries if it cannot | New. Alpha (VPA 1.7.0) |
| Auto | Currently the same as Recreate | DEPRECATED |

```
spec:
  updatePolicy:
    updateMode: "InPlaceOrRecreate"
```

- In-place modes need Kubernetes 1.33 or newer with the `InPlacePodVerticalScaling` feature gate.
- `InPlace` also needs the VPA feature gate `InPlace`.
- `describe vpa NAME` shows the recommendation.

> NOTE: Verified 2026-10-08 against the VPA project source (kubernetes/autoscaler: features.md and API types). I could not read the kubernetes.io VPA page body, so this comes from the VPA repository. VPA is not named in the CKA curriculum (only "workload autoscaling"), so keep it at concept level.

@@PART Part 5: Cluster Maintenance :: OS upgrades with drain, the cluster upgrade process (concepts only), and etcd backup and restore. Part of Cluster Architecture (25%).

# OS Upgrades (cordon, drain, uncordon) {domain=Cluster Architecture}

When you patch or reboot a node, the pods on it must go somewhere else first. Three commands do this.

| Command | What it does | Existing pods |
|---|---|---|
| `k cordon node01` | Marks the node unschedulable | Stay running |
| `k drain node01 --ignore-daemonsets` | Cordons AND evicts the pods | Removed and recreated on other nodes |
| `k uncordon node01` | Makes the node schedulable again | Nothing moves back |

```
k drain node01 --ignore-daemonsets
k get nodes
k uncordon node01
```

## Which command for which task wording

| The task says | Use |
|---|---|
| "Empty the node of all applications and mark it unschedulable" | `drain` (it does both) |
| "Mark the node unschedulable, keep pods running" | `cordon` |
| "Make the node schedulable again" | `uncordon` |

> NOTE: `drain` already cordons the node. You do not need to run `cordon` first.

## Why pods come back on other nodes

Pods owned by a Deployment or ReplicaSet are recreated on another node. A bare pod (created with `k run`, no owner) is deleted for good. That is why drain refuses to touch it without `--force`.

## Drain errors and the flag that fixes each

| Error says | Cause | Flag |
|---|---|---|
| cannot delete DaemonSet-managed Pods | DaemonSet pods would just come back | `--ignore-daemonsets` |
| cannot delete Pods not managed by a controller | Bare pod. It will be lost | `--force` |
| cannot delete Pods with local storage | Pod uses emptyDir. Data is lost | `--delete-emptydir-data` |

- A PodDisruptionBudget (PDB) can block a drain. Drain waits and keeps retrying.
- `--force` on a bare pod deletes it permanently. Say this to yourself before you press enter.

## Things to remember

- Uncordon does NOT move pods back. Only new pods can land on the node.
- If a node goes down without a drain, the controller waits about 5 minutes before it evicts the pods. This comes from the `tolerationSeconds: 300` that Kubernetes adds to pods.
- After a drain, check `k get pods -o wide` to see where the pods went.

## Practice questions

1. Take node01 out for maintenance: empty it and make it unschedulable. Which command?
2. Drain fails with "cannot delete DaemonSet-managed Pods". What do you add?
3. The maintenance is done. You uncordon, but the pods are still on the other nodes. Is something broken?

> FORGET: Task wording "empty the node and mark it unschedulable" means `drain`, not `cordon`. Drain does both.

# Cluster Upgrade Process (Concepts Only) {domain=Cluster Architecture}

> NOTE: This chapter has NO command blocks on purpose. In the exam, copy the commands from the docs page. Learn the order, the node rules and the traps below.

> NOTE: Docs page: https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ . Search for "upgrade kubeadm clusters". Do not use the generic "Upgrade A Cluster" page.

## The big rules

1. Upgrade ONE minor version at a time. 1.33 to 1.34 to 1.35. Never skip a minor version.
2. Control plane first. Then the worker nodes.
3. Drain the node before you upgrade it, uncordon it after.
4. kubeadm upgrades the cluster components. It does NOT upgrade kubelet, kubectl or the network plug-in (CNI). You do those yourself.

## Which node runs what

| Where | What you do there |
|---|---|
| First control plane node | Upgrade the kubeadm package, then run `upgrade plan`, then `upgrade apply` |
| Other control plane nodes and workers | Upgrade the kubeadm package, then run `upgrade node` |
| Every node | Upgrade the kubelet and kubectl packages, then restart the kubelet |
| Control plane (kubectl is configured here) | Run the drain and uncordon for ANY node, including workers |

- `upgrade apply` is only for the first control plane node. Everyone else uses `upgrade node`.
- You run drain and uncordon from the control plane, but the package work is done by ssh into the node itself.

## Order for one node (in words)

1. Drain the node (from the control plane).
2. ssh to the node.
3. Change the apt repository to the next minor version. This is the step people forget.
4. Upgrade the kubeadm package.
5. Run the kubeadm upgrade step for that node type (see the table above).
6. Upgrade the kubelet and kubectl packages.
7. Restart the kubelet.
8. Go back to the control plane and uncordon the node.

> IMPORTANT: The VERSION column in `k get nodes` only changes after the kubelet is upgraded AND restarted. If the version still looks old, you forgot the kubelet.

## Version skew (what is allowed)

| Component | Rule |
|---|---|
| kube-apiserver | The newest piece. Everything else is measured against it |
| kubelet, kube-proxy | Never newer than the API server. Up to 3 minor versions older |
| controller-manager, scheduler | Never newer than the API server. Up to 1 minor version older |
| kubectl | 1 minor version newer or older |

This is why control plane first works. The workers are allowed to lag behind.

## Common mistakes

- Skipping a minor version.
- Forgetting to change the apt repo to the next minor version, so the new package is not found.
- Running `upgrade apply` on a worker. Use `upgrade node`.
- Forgetting to restart the kubelet.
- Forgetting to uncordon, so the node stays SchedulingDisabled.
- Spending 20 minutes on this. The upgrade is long. Move on if it is stuck, and come back at the end.

## Practice questions

1. The cluster is 1.33 and the target is 1.35. How many upgrade rounds?
2. Which command runs on the first control plane node and which on workers?
3. The upgrade finished but `k get nodes` shows the old version. Why?
4. Which page do you open in the docs?

# Backup and Restore (etcd) {domain=Cluster Architecture}

etcd is the database that holds all cluster state. Backup means a snapshot file. Restore means turning that file back into a data folder and telling etcd to use it.

> NOTE: etcd is not named in the v1.35 curriculum bullets I checked (2026-10-06). It is a classic task and likely sits under "Manage the lifecycle of Kubernetes clusters". Treat it as likely, not guaranteed.

> NOTE: Docs page: "Operating etcd clusters for Kubernetes". Verified against its source in the kubernetes/website repository.

## Backup (snapshot save)

The command is `etcdctl snapshot save <file>` plus 4 flags:

| Flag | Meaning |
|---|---|
| `--endpoints` | Where etcd listens. Usually https://127.0.0.1:2379 |
| `--cacert` | The CA certificate |
| `--cert` | The certificate |
| `--key` | The private key |

You never memorise the cert paths. Read them from the etcd static pod manifest:

```
cat /etc/kubernetes/manifests/etcd.yaml
```

| Look for this line in the file | Use it for |
|---|---|
| `--listen-client-urls` | `--endpoints` |
| `--cert-file` | `--cert` |
| `--key-file` | `--key` |
| `--trusted-ca-file` | `--cacert` |
| `--data-dir` | The current data folder, usually /var/lib/etcd |

Check the snapshot after saving it:

```
etcdutl --write-out=table snapshot status <file>
```

- `etcdctl snapshot status` is deprecated. Use `etcdutl`.
- Typing `ETCDCTL_API=3` in front is harmless. The docs example does it.
- Run this on the control plane node that the task names.

## Restore

```
etcdutl --data-dir <new-folder> snapshot restore <file>
```

- `etcdutl` is the tool the docs recommend. `etcdctl snapshot restore` is deprecated, but older labs still use it. Run `which etcdutl` to see what the node has.
- Restore needs NO endpoint or cert flags. It works on a file and a folder, not on the live server.
- The restore only creates a folder. etcd keeps using the old folder until you change the manifest.

Then point etcd at the new folder:

1. Open `/etc/kubernetes/manifests/etcd.yaml`.
2. Go to the `volumes:` section, find `name: etcd-data`.
3. Change its `hostPath.path` to the new folder.
4. Save. The kubelet recreates the static pod. Wait a minute or two. kubectl may not answer for a short time.

> WARNING: Change the `hostPath` under `volumes:` ONLY. Do not change the `--data-dir` flag or the `volumeMounts` path. The container still sees its own path. Only the folder on the host changes.

If etcd does not restart on its own, the docs say to delete the etcd pod in kube-system or restart the kubelet.

## Other things to know

- Stacked etcd runs as a static pod on the control plane (the etcd.yaml file exists). External etcd runs on its own servers, and the API server manifest shows its address in `--etcd-servers`.
- `k get all -A -o yaml > backup.yaml` is a simple resource backup. It is NOT complete. It misses CRDs and more.
- Velero is a third-party backup tool. Concept only.

## One way to remember

Backup: read the manifest, then save, then check status.
Restore: restore to a new folder, then edit hostPath of etcd-data, then wait and check pods.

## Practice questions

1. Take a snapshot to /opt/snapshot-pre-boot.db. Where do you find the cert paths?
2. After the restore, which line in which file do you edit?
3. Which tool does the current doc recommend for restore, and which is deprecated?

> FORGET: Edit the hostPath under volumes in etcd.yaml. Not the --data-dir flag, not volumeMounts.

@@PART Part 6: Security :: TLS and certificates, CSR, KubeConfig, RBAC, ServiceAccounts, image security, security contexts, NetworkPolicies, CRDs and operators. RBAC and NetworkPolicies are named in the curriculum. Most of the rest is likely but not guaranteed.

# TLS Basics and TLS in Kubernetes {domain=Cluster Architecture}

> NOTE: TLS is not named in the v1.35 curriculum bullets (checked 2026-10-06). It shows up in labs and in troubleshooting, so treat it as likely, not guaranteed. Learn the file locations and the few commands. Skip the theory beyond this page.

## Part A: TLS basics

Two computers talk over a network and anyone in between can read or change the messages. TLS gives two things:

1. Privacy. The data is encrypted.
2. Identity. You know you are talking to the real server, not an imposter.

| Word | Plain meaning |
|---|---|
| Private key (`.key`) | Secret file. Only the owner has it. Never share it |
| Certificate (`.crt` or `.pem`) | Public ID card: "this public key belongs to this name". Safe to share |
| CA (Certificate Authority) | The trusted issuer that signs certificates, like a passport office |
| CA certificate (`ca.crt`) | The CA's public ID. Anyone who trusts it trusts what it signed |
| CSR (`.csr`) | A request: "please sign my certificate" |

A key and its certificate are a pair. The certificate is the padlock you hand out. The private key is the only thing that opens it.

When a client connects, the server shows its certificate. The client checks three things: was it signed by a CA I trust, does the name match, and is it still valid. If all pass, both sides encrypt everything from then on.

| Type | Who has it | Proves |
|---|---|---|
| Server certificate | The side being connected to | "I am really the API server" |
| Client certificate | The side connecting | "I am really the scheduler" or "I am the admin" |
| CA certificate | Both sides | Used to check the other side's certificate |

A website needs only a server certificate. Kubernetes uses mutual TLS: both sides show a certificate.

## Part B: TLS in Kubernetes

All components talk to the kube-apiserver over TLS. The cluster has its own CA, and that CA signs the certificates of everything inside the cluster.

| Component | Server certificate | Client certificate |
|---|---|---|
| kube-apiserver | Yes (for everyone who connects) | Yes: to etcd and to the kubelets |
| etcd | Yes (plus peer certificates between etcd members) | n/a |
| kubelet | Yes (the API server connects to it) | Yes (it connects to the API server) |
| kube-scheduler, kube-controller-manager, kube-proxy | No | Yes (to the API server) |
| Admin or kubectl | No | Yes (to the API server) |

> IMPORTANT: The API server is both a server and a client. So is the kubelet.

## The CAs and the files

A kubeadm cluster has more than one CA. All files are under `/etc/kubernetes/pki/` on the control plane node.

| CA | Signs | File |
|---|---|---|
| Cluster CA | Most cluster certificates, including the API server's | `/etc/kubernetes/pki/ca.crt` |
| etcd CA | etcd's certificates | `/etc/kubernetes/pki/etcd/ca.crt` |
| Front-proxy CA | API aggregation layer only. Ignore | `front-proxy-ca.crt` |

| File | What it is |
|---|---|
| `apiserver.crt`, `apiserver.key` | API server's own server certificate |
| `apiserver-kubelet-client.crt/.key` | API server as a client of the kubelets |
| `apiserver-etcd-client.crt/.key` | API server as a client of etcd |
| `etcd/server.crt/.key` | etcd's server certificate |
| `etcd/peer.crt/.key` | etcd members talking to each other |
| `sa.key`, `sa.pub` | ServiceAccount signing keys (not TLS) |

> FORGET: The etcd CA and the cluster CA are DIFFERENT files. Anything about etcd uses `pki/etcd/ca.crt`. The wrong one gives "certificate signed by unknown authority".

## Find which certificate a component uses

Never guess a path. Read the static pod manifest.

```
cat /etc/kubernetes/manifests/kube-apiserver.yaml
cat /etc/kubernetes/manifests/etcd.yaml
```

| kube-apiserver flag | Meaning |
|---|---|
| `--tls-cert-file`, `--tls-private-key-file` | Its own server certificate and key |
| `--client-ca-file` | CA used to check clients. The cluster CA |
| `--etcd-cafile`, `--etcd-certfile`, `--etcd-keyfile` | Its client certificate for etcd. CA must be the ETCD CA |
| `--kubelet-client-certificate`, `--kubelet-client-key` | Its client certificate for the kubelets |

| etcd flag | Meaning |
|---|---|
| `--cert-file`, `--key-file` | etcd's server certificate and key |
| `--trusted-ca-file` | CA etcd uses to check clients |

These map to `etcdctl --cert`, `--key` and `--cacert` in the backup chapter.

## Read a certificate and check expiry

```
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout
kubeadm certs check-expiration
```

| Field in the output | What it tells you |
|---|---|
| Subject (CN) | Who the certificate belongs to |
| Issuer | Which CA signed it |
| Not After | The expiry date |
| Subject Alternative Name | Every name and IP it is valid for |

- `openssl x509` reads certificates only, never a `.key` file.
- kubeadm certificates last 1 year. The CA certificates last 10 years.
- `kubeadm certs renew all` renews them. The control plane pods then need a restart. A kubeadm upgrade also renews them.
- `openssl x509 -text -noout` is not on the docs pages I fetched. Memorise it or run `openssl x509 -help`.

## Worked example: API server down, "certificate signed by unknown authority"

The API server is down, so `kubectl` does not work. Use the container runtime tools:

```
crictl ps -a | grep kube-apiserver
crictl logs <container-id>
```

Port 2379 in the log line means the failed connection is to etcd.

1. `ca.crt` and `apiserver.crt` having different content is NORMAL. You do not check that they "match". You check which CA signed which certificate.
2. "Unknown authority" means the checker was given a CA file that did not sign the certificate. The cause is a wrong path in a manifest, not a bad certificate.
3. The lab fault: `--etcd-cafile=/etc/kubernetes/pki/ca.crt` in kube-apiserver.yaml. etcd's certificate is signed by the etcd CA, so it must be:

```
--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
```

4. Back up the manifest OUTSIDE the manifests folder, edit, save, wait one or two minutes:

```
cp /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver.yaml.bak
```

5. Check with `k get nodes` and `k get pods -n kube-system`. Still failing? `crictl ps -a` and `crictl logs`.

Optional proof before editing: `openssl verify -CAfile <ca> <cert>` prints OK when that CA signed that certificate (my knowledge, not in the docs pages).

> WARNING: A backup file left INSIDE `/etc/kubernetes/manifests/` can be loaded by the kubelet as a second pod. Keep backups in /tmp.

> FORGET: In this lab etcd was fine. The API server was told to trust the wrong CA when it checks etcd. Fix the path, never replace the certificate.

## Exam task types (likely, not guaranteed)

| Task says | Do |
|---|---|
| "When does the apiserver certificate expire?" | `openssl x509 ... -text -noout`, read Not After. Or `kubeadm certs check-expiration` |
| "Which CA issued this certificate?" | Issuer field |
| "Which certificate does the API server use for etcd?" | Read the manifest, find `--etcd-certfile` |
| "API server will not start, cert error" | Compare manifest paths with the real files in /etc/kubernetes/pki/ |

## Practice questions

1. What two things does TLS give you?
2. Private key versus certificate: which one is secret?
3. What is mutual TLS and why does Kubernetes use it?
4. Name two things the API server is a client of.
5. Which CA file belongs with `--etcd-cafile`?
6. Which field shows when a certificate expires?

# Certificates API (CSR) {domain=Cluster Architecture}

> NOTE: Not named in the curriculum bullets. A classic lab, so likely but not guaranteed. In the exam, copy the YAML from the docs: search "certificate signing requests".

The Certificates API gets a certificate signed by the cluster CA without ever touching the CA key. The user makes a key and a request, the admin approves it, and the kube-controller-manager signs it using the cluster CA. If the controller manager is down or has no CA files, an approved CSR never gets a certificate.

## The six steps (memorise the order)

| # | Step |
|---|---|
| 1 | Make a private key |
| 2 | Make the request file (CN is the username) |
| 3 | Base64 it on ONE line |
| 4 | Create the CSR object (YAML) and apply it |
| 5 | List it and approve it |
| 6 | Pull the signed certificate out and base64-decode it |

```
openssl genrsa -out jane.key 3072
openssl req -new -key jane.key -out jane.csr -subj "/CN=jane"
cat jane.csr | base64 | tr -d "\n"
k apply -f csr.yaml
k get csr
k certificate approve jane
k get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
```

> FORGET: Two things share the name CSR. The `.csr` FILE (step 2) goes inside the Kubernetes CSR OBJECT (step 4).

## The YAML

```
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: <base64 of jane.csr, ONE line>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages:
  - client auth
```

| Field | Rule |
|---|---|
| `request` | Base64 of the `.csr` file, one line. NOT `requests` |
| `signerName` | Required. A user certificate uses `kubernetes.io/kube-apiserver-client` |
| `usages` | Must include `client auth` |
| `expirationSeconds` | Optional. Minimum 600 seconds |

Change only three things from the docs YAML: the name, the `request` value, and optionally `expirationSeconds`.

> FORGET: The field is `request`, not `requests`. The apply error names the unknown field. Read the error and look at the field it names.

## Approve, deny, delete

```
k get csr
k certificate approve NAME
k certificate deny NAME
k delete csr NAME
```

- A new CSR shows Pending. After approval and signing it shows Approved,Issued.
- `status.certificate` stays empty until the CSR is approved AND signed.
- Approved, denied and failed CSRs are deleted by the cluster after 1 hour. Pending ones after 24 hours.
- Deleting a CSR is the normal delete command. No special docs page is needed.

## Check what a CSR asks for

```
k get csr NAME -o jsonpath='{.spec.request}' | base64 -d | openssl req -noout -text
```

Read Subject: CN is the user and O is the group. A request for group `system:masters` (cluster-admin) is a DENY.

## A certificate gives no permissions

The user can prove who she is, but cannot do anything until RBAC allows it.

```
k create role developer --verb=create,get,list,update,delete --resource=pods
k create rolebinding developer-binding-jane --role=developer --user=jane
```

"Forbidden" after a good login is an RBAC problem, not a certificate problem.

To put the new user in a kubeconfig:

```
k config set-credentials jane --client-key=jane.key --client-certificate=jane.crt --embed-certs=true
k config set-context jane --cluster=kubernetes --user=jane
```

## Exam task types (likely, not guaranteed)

| Task says | Do |
|---|---|
| "Create a CSR for user akshay and approve it" | The six steps |
| "Inspect CSR agent-smith, deny it, delete it" | `k get csr agent-smith -o yaml`, `k certificate deny agent-smith`, `k delete csr agent-smith` |
| "Approve the pending request" | `k get csr`, then `k certificate approve NAME` |
| "CSR stays Pending" | You have not approved it |
| "Approved but no certificate" | The controller manager is not signing. Check its logs |
| "User has a cert but gets Forbidden" | Create a Role and RoleBinding |

## Practice questions

1. Name the six steps in order.
2. Which component signs the CSR?
3. Which `signerName` and `usages` does a user certificate need?
4. The certificate is issued but the user gets Forbidden. Why?
5. A CSR asks for group `system:masters`. What do you do?

# KubeConfig {important} {domain=Cluster Architecture}

> IMPORTANT: Learn the context switching routine and the "make it the default" routine by heart. Working on the wrong cluster scores zero.

A YAML file that tells `kubectl` where the cluster is and who you are. The default location is `$HOME/.kube/config`.

| Section | Holds | Remember as |
|---|---|---|
| `clusters` | API server address and its CA | Where |
| `users` | Credentials (certificate and key, or token) | Who |
| `contexts` | cluster + user + namespace under one name | Where + who + namespace |
| `current-context` | The context kubectl uses now | The active choice |

- A context is a TRIPLE: cluster, user, namespace.
- A key without a suffix is a file path (`client-certificate`). A key ending in `-data` holds the base64 content (`client-certificate-data`).

## LEARN BY HEART: switching context

```
k config current-context
k config get-contexts
k config use-context NAME
k config current-context
```

Say it as a chant: current, get, use, current.

> FORGET: Run `k config current-context` BEFORE every exam question. The question usually gives the exact `use-context` command. Copy it, do not retype it, then confirm with `current-context`.

## Other commands

| Command | Does |
|---|---|
| `k config view` | Whole effective config (secrets redacted) |
| `k config view --minify` | Only the current context's cluster, user, namespace |
| `k config set-cluster NAME --server=URL --certificate-authority=FILE` | Add or edit a cluster |
| `k config set-credentials NAME --client-certificate=FILE --client-key=FILE` | Add or edit a user |
| `k config set-context NAME --cluster=C --user=U --namespace=NS` | Add or edit a context |
| `k config set-context --current --namespace=NS` | Change the namespace of the current context |
| `k config unset users.NAME` | Remove one (also `clusters.NAME`, `contexts.NAME`) |

`k config current-context`, `get-contexts` and `set-context --current` are not on the docs pages I read. `k config --help` lists every subcommand on the node.

## Using a different kubeconfig file

Order of precedence:

1. `--kubeconfig=FILE`: use only this file, NO merging.
2. Otherwise the `KUBECONFIG` variable: a colon-separated list, MERGED. The first file to set a value wins.
3. Otherwise `$HOME/.kube/config`.

For the context: the `--context` flag first, otherwise `current-context`.

| Task says | Do |
|---|---|
| "Use the config at /path/file" (one command) | `k --kubeconfig=/path/file get nodes` |
| "Run this once as another context" | `k --context NAME get pods` (does not switch) |

The docs command to set the current context inside another file:

```
k config --kubeconfig=/root/my-kube-config use-context research
```

> WARNING: This edits `current-context` INSIDE /root/my-kube-config only. It does NOT make kubectl use that file. A plain `k get pods` after it still reads the default file.

> NOTE: "Set the current context in the file" and "use this file for the rest of the task" are two different jobs. Read the wording.

> IMPORTANT: VERY IMPORTANT. Make a kubeconfig the default WITHOUT typing --kubeconfig each time, and without overwriting ~/.kube/config. Three steps: append, source, check.

```
echo 'export KUBECONFIG=/root/my-kube-config' >> ~/.bashrc
source ~/.bashrc
echo $KUBECONFIG
```

- `>>` appends. A single `>` OVERWRITES .bashrc and wipes your other settings.
- Use the full path and keep `export`. Keep the quotes around the line.
- `.bashrc` keeps it for every new shell, and across reboots.
- Check: `echo $KUBECONFIG` prints the path, and `k config view --minify` shows its cluster and user.
- To keep both files: `export KUBECONFIG=/root/my-kube-config:$HOME/.kube/config`.

## Exam wording

| Task says | Do |
|---|---|
| "Switch to cluster X" | `k config use-context X`, then confirm |
| "Which context is active?" | `k config current-context` |
| "How many contexts?" | `k config get-contexts` |
| "Which user does context X use?" | `k config view`, read the context entry |
| "Kubeconfig is broken" | Check `server:` and the CA path in `clusters`, and the paths in `users` |

## Practice questions

1. Say the four-step switching routine.
2. Name the four parts of a kubeconfig.
3. Which three things make a context?
4. Which flag uses one file with no merging? Which variable merges several?
5. What does `k config --kubeconfig=F use-context X` change?
6. Write the three steps that make /root/my-kube-config the default.

# Authorization and RBAC {domain=Cluster Architecture}

> NOTE: "Manage role based access control (RBAC)" is a named curriculum bullet (Cluster Architecture, 25%). Drill this one. The commands are short and the marks are quick.

## Where it sits

Every request to the API server goes through three checks in order:

| Order | Check | Question |
|---|---|---|
| 1 | Authentication | Who are you? (certificate, token) |
| 2 | Authorization | Are you allowed to do this? |
| 3 | Admission control | Is the request itself acceptable? |

Access is DENIED by default. A denial gives HTTP 403 Forbidden.

| Authorization mode | What it does |
|---|---|
| Node | Lets kubelets reach what their own pods need |
| RBAC | Permissions through Roles and bindings. The exam topic |
| Webhook | Asks an outside service |
| ABAC | Old policy file |
| AlwaysAllow, AlwaysDeny | Allow or deny everything |

The modes are set by `--authorization-mode` on the API server (for example `Node,RBAC`). They are checked in order and the first decision wins. See the active mode with:

```
grep authorization-mode /etc/kubernetes/manifests/kube-apiserver.yaml
```

## The four RBAC objects

| Object | Scope | Job |
|---|---|---|
| Role | One namespace | Defines WHAT is allowed |
| ClusterRole | Whole cluster | Defines what is allowed (cluster-wide resources, or all namespaces) |
| RoleBinding | One namespace | Gives a Role or ClusterRole to a WHO |
| ClusterRoleBinding | Whole cluster | Gives a ClusterRole to a WHO, everywhere |

Role = what. Binding = who gets it. You need both. A Role alone does nothing.

- Permissions are purely ADDITIVE. There is no deny rule.
- `roleRef` in a binding cannot be changed. Delete and recreate the binding.
- A rule has `verbs` (get, list, watch, create, update, delete), `resources` (plural names) and optional `resourceNames` (specific objects only).
- A resource outside the core group is written `resource.group`, for example `replicasets.apps`.

## Commands (learn these)

```
k create role pod-reader --verb=get,list,watch --resource=pods
k create role pod-reader --verb=get --resource=pods --resource-name=readablepod
k create rolebinding read-pods --role=pod-reader --user=jane -n dev
k create rolebinding bob-admin --clusterrole=admin --user=bob -n acme
k create rolebinding app-view --clusterrole=view --serviceaccount=acme:myapp -n acme
```

| Subject | Flag | Format |
|---|---|---|
| User | `--user=NAME` | `bob` |
| Group | `--group=NAME` | `developers` |
| ServiceAccount | `--serviceaccount=NAMESPACE:NAME` | `acme:myapp` |

> NOTE: `--role=` on `create rolebinding` and `--group=` are from memory, not on the docs page I read. `k create rolebinding --help` confirms them.

> FORGET: ServiceAccount format is NAMESPACE:NAME. Colon, namespace first.

## Check permissions with can-i

```
k auth can-i create deployments -n dev
k auth can-i list secrets -n dev --as dave
k auth can-i list pods -n target --as system:serviceaccount:dev:dev-sa
```

The answer is `yes` or `no`. `--as` tests ANOTHER identity. Run this after every RBAC task.

## Inspect

```
k get roles,rolebindings -A
k describe role NAME -n NS
k describe rolebinding NAME -n NS
```

`describe` shows the rules and who is bound. It is the quickest way to read an RBAC setup.

## Built-in ClusterRoles

`cluster-admin` (everything), `admin`, `edit`, `view` (read-only). Bind these instead of writing your own. Look at one with `k get clusterrole view -o yaml`.

## One method for any RBAC task

| Step | Question | Do |
|---|---|---|
| 1 | Which namespace? | Read the task |
| 2 | WHAT is allowed? | `k create role ...` |
| 3 | WHO gets it? | `k create rolebinding ...` |
| 4 | Verify | `k auth can-i VERB RESOURCE --as USER -n NS` |

"In namespace X" means Role + RoleBinding. "Cluster-wide" or "all namespaces" means ClusterRole + ClusterRoleBinding.

## YAML

Role:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "watch", "list"]
```

RoleBinding:

```
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

ServiceAccount as a subject has a `namespace` and NO `apiGroup`:

```
subjects:
- kind: ServiceAccount
  name: myapp
  namespace: acme
```

> FORGET: `subjects` HAS a dash (it is a list). `roleRef` has NO dash.

- Each dash under `rules` is one rule. All three keys inside a rule are lists, written with `[...]`.
- A Role must have `metadata.namespace`. That is what makes it a Role.
- `roleRef.kind` is `Role` or `ClusterRole` and must match the real object.

| apiGroups | Resources |
|---|---|
| `[""]` (core) | pods, secrets, configmaps, services, nodes, namespaces, persistentvolumes |
| `["apps"]` | deployments, replicasets, daemonsets, statefulsets |
| `["batch"]` | jobs |
| `["storage.k8s.io"]` | storageclasses |

Find any group with `k api-resources`: the APIVERSION column shows `v1` for core or `apps/v1` for the apps group.

Generate YAML instead of typing it:

```
k create role pod-reader --verb=get,list,watch --resource=pods $do > role.yaml
k create rolebinding read-pods --role=pod-reader --user=jane $do > rb.yaml
```

## Exam wording

| Task says | Do |
|---|---|
| "Allow user X to get, list pods in namespace Y" | Role + RoleBinding in Y |
| "Give ServiceAccount SA the view role in namespace N" | RoleBinding with `--clusterrole=view --serviceaccount=N:SA -n N` |
| "Can user X do Y?" | `k auth can-i ... --as X` |
| "Fix the Role, user gets Forbidden" | Compare the verbs and resources with what the user does, and check the binding's subject name |
| "Which role is bound to X?" | `k get rolebindings -A`, then `k describe rolebinding NAME` |

## Mistakes

- Creating a Role and forgetting the binding.
- Wrong namespace, forgetting `-n`.
- Wrong `apiGroups` (`[""]` for deployments gives nothing).
- Trying to write a deny rule. It does not exist.
- Not verifying with `can-i`.

## Practice questions

1. In one sentence: Role versus RoleBinding?
2. Command: Role `dev-role` in `dev` allowing get, list, create on pods.
3. Bind it to user `jane` in `dev`, then verify she can create pods and cannot delete them.
4. Does `roleRef` have a dash? Does `subjects`?
5. What `apiGroups` value does a Deployment rule need? How do you check?

# ClusterRoles and Cluster-Wide Access {domain=Cluster Architecture}

A Role is tied to one namespace. A ClusterRole is not (an object is either namespaced or not, never both). Use a ClusterRole when the task says: nodes, persistent volumes, storage classes, "all namespaces" or "cluster-wide".

Same YAML as a Role with TWO changes: `kind: ClusterRole`, and NO `namespace` in metadata. A ClusterRoleBinding also has no namespace.

```
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
```

```
k create clusterrole nodes-reader --verb=get,list,watch --resource=nodes
k create clusterrolebinding nodes-reader-binding --clusterrole=nodes-reader --user=jane
```

## The cheat table (memorise)

| Role kind | Binding kind | Result |
|---|---|---|
| Role | RoleBinding | One namespace |
| ClusterRole | RoleBinding | One namespace (the BINDING's) |
| ClusterRole | ClusterRoleBinding | All namespaces and cluster-scoped resources |
| Role | ClusterRoleBinding | Not allowed |

The surprise is the second row: a RoleBinding that points to a ClusterRole still only reaches the binding's namespace. The binding's kind decides the reach.

- A ClusterRoleBinding can bind a single `kind: User`. It does not have to be a group.
- A ClusterRole can also grant non-resource URLs such as `/healthz`: `k create clusterrole foo --verb=get --non-resource-url=/logs/*`
- To add a verb to an existing ClusterRole: `k edit clusterrole NAME` and add it under `verbs`.

## Counting objects

```
k get clusterroles --no-headers | wc -l
k get clusterrolebindings --no-headers | wc -l
k get roles -A --no-headers | wc -l
```

- `--no-headers` removes the header line. Without it the count is one too high.
- `-A` is needed for Roles and RoleBindings, otherwise you only count the current namespace.
- Built-in ClusterRoles count too. To exclude them: `k get clusterroles --no-headers | grep -v '^system:' | wc -l`.
- Another exact count: `k get clusterroles -o name | wc -l`.

## Worked lab: storage-admin

Task: create a ClusterRole `storage-admin` for persistentvolumes and storageclasses, and a ClusterRoleBinding `michelle-storage-admin` for user `michelle`.

```
k create clusterrole storage-admin --verb=get,list,watch,create,delete --resource=persistentvolumes,storageclasses.storage.k8s.io
k create clusterrolebinding michelle-storage-admin --clusterrole=storage-admin --user=michelle
k auth can-i list persistentvolumes --as michelle
k auth can-i create storageclasses --as michelle
```

- The lab gave no verbs. If the full question has a verb list, use it exactly. Otherwise `get,list,watch,create,delete` is the usual choice.
- `persistentvolumes` is in the core group. `storageclasses` needs the group suffix `.storage.k8s.io`.
- If the short form is rejected, write two rules in YAML with `apiGroups: [""]` and `apiGroups: ["storage.k8s.io"]`.
- `k describe clusterrole storage-admin` shows both resources with their groups.

## Exam wording

| Task says | Do |
|---|---|
| "User X can list nodes" | ClusterRole + ClusterRoleBinding. No `-n` |
| "Group Y reads secrets in all namespaces" | ClusterRole + ClusterRoleBinding |
| "Give Z the view ClusterRole only in namespace N" | RoleBinding with `--clusterrole=view -n N` |
| "How many ClusterRoles exist?" | `--no-headers` and `wc -l` |

## Mistakes

- A Role for nodes or PVs. They are cluster-scoped, so a Role cannot grant them.
- Adding `namespace` to a ClusterRole or ClusterRoleBinding.
- Forgetting that a RoleBinding to a ClusterRole is still one namespace.

## Practice questions

1. Which two things differ between a Role YAML and a ClusterRole YAML?
2. A RoleBinding in `dev` points to a ClusterRole that reads secrets. Where can the user read secrets?
3. A user must list nodes. Write the two commands.
4. How do you count the ClusterRoles?

> FORGET: Counting with a header line gives one too many. Use `--no-headers | wc -l`.

# ServiceAccounts {domain=Cluster Architecture}

A ServiceAccount is an identity for programs (pods and automation). Users are for people.

| | ServiceAccount | User |
|---|---|---|
| Is a Kubernetes object? | Yes | No (external, for example a certificate) |
| Namespaced? | Yes | n/a |

- Every namespace gets a `default` ServiceAccount. A pod with no `serviceAccountName` uses it.
- The `default` account has no permissions beyond basic API discovery.
- A pod can only use a ServiceAccount from its OWN namespace.

## The three-step flow

| Step | What | Command |
|---|---|---|
| 1 | Create the ServiceAccount | `k create serviceaccount NAME` |
| 2 | Give it permissions | Role + RoleBinding with `--serviceaccount=NS:NAME` |
| 3 | Make a pod use it | `serviceAccountName: NAME` in the pod spec |

```
k create serviceaccount build-robot
k create role pod-reader --verb=get,list --resource=pods
k create rolebinding build-robot-binding --role=pod-reader --serviceaccount=default:build-robot
k auth can-i list pods --as system:serviceaccount:default:build-robot
```

`sa` is the short name, so `k create sa build-robot` also works. The `--as` name for a ServiceAccount is `system:serviceaccount:NAMESPACE:NAME`.

Pod YAML. `serviceAccountName` sits under `spec`, next to `containers`, NOT inside a container. In a Deployment it goes under `spec.template.spec`.

```
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: build-robot
  containers:
  - name: app
    image: nginx
```

> FORGET: `serviceAccountName` can only be set when the pod is CREATED, or in a pod template. A running bare pod must be recreated (`k replace --force -f`). A Deployment can be edited.

See which account a pod uses with `k get pod NAME -o yaml` and read `spec.serviceAccountName`.

## Credentials inside the pod

They are mounted automatically in every container at:

```
/var/run/secrets/kubernetes.io/serviceaccount/
```

| File | Holds |
|---|---|
| `token` | The ServiceAccount's bearer token |
| `ca.crt` | The cluster CA, so the pod can verify the API server |
| `namespace` | The pod's own namespace |

Look inside with `k exec POD -- ls /var/run/secrets/kubernetes.io/serviceaccount`. Remember the path as "var, run, secrets, kubernetes.io, serviceaccount".

## Tokens (the part that changed)

- Before 1.22, Kubernetes auto-created a long-lived token Secret. Now it does not. A pod gets a short-lived, auto-rotated token through a projected volume.
- Do not look for a token Secret in a modern cluster.
- Get a token yourself: `k create token build-robot` (add `--duration=1h` to set a lifetime).
- Stop the automatic mount with `automountServiceAccountToken: false` in the pod spec.

> NOTE: Concept only. A pod can also request its own custom token through a projected volume. Remember the keywords `projected`, `serviceAccountToken`, `audience`, `expirationSeconds`. If a task needs it, search the docs for "configure service accounts for pods" and copy the example.

## Exam wording

| Task says | Do |
|---|---|
| "Create ServiceAccount X in namespace N" | `k create sa X -n N` |
| "Make pod or deployment P use X" | Add `serviceAccountName: X`. A bare pod must be recreated |
| "Give X read access to pods in N" | Role + RoleBinding with `--serviceaccount=N:X` |
| "Which ServiceAccount does pod P use?" | `k get pod P -o yaml` |
| "Pod gets Forbidden when listing pods" | Its ServiceAccount has no Role, or the binding's subject namespace is wrong |
| "Get a token for X" | `k create token X` |

## Practice questions

1. Is a ServiceAccount a Kubernetes object? Is a User?
2. What does a pod use if `serviceAccountName` is not set?
3. Write the `--serviceaccount` value for account `app` in namespace `prod`.
4. Where does `serviceAccountName` go in a Deployment?
5. Where are the credentials inside the pod? Name the three files.
6. Which command gives a short-lived token?

# Image Security {domain=Cluster Architecture}

> NOTE: Not named in the curriculum bullets. Low to medium priority. Learn the registry Secret command and the two YAML lines, the rest is concept.

An image name is `registry/user-or-project/image:tag`. With no registry hostname, Kubernetes assumes the Docker public registry (`nginx` means `docker.io/library/nginx:latest`).

> IMPORTANT: An image name containing a registry hostname (`registry.example.com/team/app:v1`) is usually a PRIVATE registry. The pod needs credentials.

Without credentials the pod fails with `ErrImagePull`, then `ImagePullBackOff`. That status also appears for a typo in the image name or tag, so read `k describe pod`.

## The fix: three steps

```
k create secret docker-registry regcred --docker-server=<registry> --docker-username=<user> --docker-password=<password> --docker-email=<email>
```

Then reference the Secret in the pod:

```
spec:
  containers:
  - name: private-reg-container
    image: <your-private-image>
  imagePullSecrets:
  - name: regcred
```

Then check with `k get pod` and `k describe pod`.

- `docker-registry` is the Secret TYPE. It is not `generic`. The result is type `kubernetes.io/dockerconfigjson`.
- `imagePullSecrets` is under `spec`, next to `containers`, NOT inside a container. It is a list (dash) of `name`.
- The Secret must be in the SAME namespace as the pod.
- In a Deployment it goes under `spec.template.spec`.
- A pod that already exists does not pick up a changed Secret. Delete and recreate it.
- Attach it to a ServiceAccount so every pod using it gets it: `k patch serviceaccount default -p '{"imagePullSecrets": [{"name": "regcred"}]}'`

> FORGET: It is `k create secret docker-registry`, not `generic`. And `imagePullSecrets` goes in the pod spec, not in the container.

## Tags, digests and imagePullPolicy

| Form | Meaning |
|---|---|
| `nginx:1.25` | A tag. Tags can be moved to a different image |
| `nginx@sha256:...` | A digest. A fixed hash of the content. If both are given only the digest is used |

| Image written as | Default imagePullPolicy |
|---|---|
| `nginx` (no tag) | `Always` |
| `nginx:latest` | `Always` |
| `nginx:1.25` (a specific tag) | `IfNotPresent` |
| With a digest | `IfNotPresent` |

`IfNotPresent` pulls only if the node lacks the image. `Always` checks the registry on every start. `Never` uses only a local image. The default is set when the object is created and is not updated if you change the tag later.

## Exam wording

| Task says | Do |
|---|---|
| "Pod cannot pull from the private registry" | Create a `docker-registry` Secret, add `imagePullSecrets` |
| "Pod shows ImagePullBackOff" | `k describe pod`, read the events: wrong name, wrong tag or missing secret |
| "Which image does the pod use?" | `k get pod NAME -o yaml`, read `image:` |

## Practice questions

1. What does the part before the first `/` tell you?
2. Write the command that creates a registry Secret named `regcred`.
3. Where does `imagePullSecrets` go? Does it have a dash?
4. What `imagePullPolicy` does `nginx:latest` get?
5. Tag versus digest?

# Security Contexts {domain=Cluster Architecture}

> NOTE: Not named in the curriculum bullets. A classic lab with short YAML, so low to medium priority.

A security context says what a container may do on the node: which user it runs as, whether it gets extra Linux powers, whether it can write to its filesystem. By default containers run as root (user 0) unless the image says otherwise.

| Level | Where | Applies to |
|---|---|---|
| Pod | `spec.securityContext` | ALL containers in the pod |
| Container | `spec.containers[].securityContext` | That one container only |

> IMPORTANT: The container setting OVERRIDES the pod setting when they overlap.

| Field | Level | Meaning |
|---|---|---|
| `runAsUser` | Pod or container | Run as this user ID (a number) |
| `runAsGroup` | Pod or container | Primary group ID |
| `fsGroup` | Pod | Group ID that owns mounted volumes |
| `allowPrivilegeEscalation` | Container | Defaults to true |
| `readOnlyRootFilesystem` | Container | Makes the root filesystem read-only |
| `capabilities` | Container ONLY | Add or drop Linux capabilities |

`privileged` and `runAsNonRoot` also exist (my knowledge, concept only).

Pod level:

```
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
  containers:
  - name: sec-ctx-demo
    image: busybox:1.28
    command: [ "sh", "-c", "sleep 1h" ]
```

Container level, overriding the pod (this container runs as 2000):

```
spec:
  securityContext:
    runAsUser: 1000
  containers:
  - name: sec-ctx-demo-2
    image: gcr.io/google-samples/hello-app:2.0
    securityContext:
      runAsUser: 2000
      allowPrivilegeEscalation: false
```

Capabilities (container level only):

```
  containers:
  - name: sec-ctx-4
    image: gcr.io/google-samples/hello-app:2.0
    securityContext:
      capabilities:
        add: ["NET_ADMIN", "SYS_TIME"]
```

> FORGET: `capabilities` goes in the CONTAINER's securityContext, and you write `NET_ADMIN`, not `CAP_NET_ADMIN`. `drop` also exists.

## Check what a pod runs as

```
k exec POD -- whoami
k exec POD -- id
k exec POD -- ps
```

Add `-c CONTAINER` for a multi-container pod.

## Change a running pod

A bare pod's `securityContext` cannot be changed with `k edit` or `k apply`. Delete and recreate it, which is what `--force` does with a new UID:

```
k get pod NAME -o yaml > pod.yaml
vi pod.yaml
k replace --force -f pod.yaml
```

For a Deployment, edit the pod template and it rolls out.

## Exam wording

| Task says | Do |
|---|---|
| "Which user runs the process in pod X?" | `k exec X -- whoami` |
| "Run the pod as user ID 1010" | `runAsUser: 1010` under `securityContext` |
| "Add the NET_ADMIN capability" | `capabilities: add: ["NET_ADMIN"]` in the container |
| "Only container X runs as 2000" | Container-level securityContext |
| "All containers run as 1000" | Pod-level securityContext |

## Mistakes

- `capabilities` at the pod level.
- Writing `CAP_NET_ADMIN`.
- `securityContext` not indented under the container item.
- Quoting `runAsUser`. It is a number.
- Editing a running bare pod with `edit` or `apply`.

## Practice questions

1. Where does each of the two securityContext levels go?
2. The pod says `runAsUser: 1000` and the container says `2000`. Which user runs?
3. Write the capability setting for `CAP_SYS_TIME`.
4. Which field makes the root filesystem read-only?
5. How do you change `runAsUser` on a running bare pod?

# Network Policies {domain=Services and Networking}

> NOTE: "Define and enforce Network Policies" is a named curriculum bullet (Services and Networking, 20%). Hard to get right. Learn the METHOD, copy the YAML from the docs (search "network policies") and change the labels.

A NetworkPolicy is a firewall for pods. By default every pod can talk to every other pod in any namespace.

- It is enforced by the network plugin (CNI). If the CNI does not support policies, the object is created and does nothing. Calico and Cilium support them, plain Flannel does not (my knowledge).
- It is a namespaced object. It protects only pods in its OWN namespace.
- There is no `kubectl create` shortcut. Write YAML.

## The isolation rule

| State | Meaning |
|---|---|
| Non-isolated (default) | All traffic in that direction is allowed |
| Isolated | ONLY what a policy explicitly allows |

A pod becomes isolated for ingress (incoming) when a policy selects it and lists `Ingress` in `policyTypes`. Same for egress (outgoing) with `Egress`.

- Policies are ADDITIVE. There are no deny rules. Allowed traffic is the union of all matching policies.
- Ingress and egress are SEPARATE. A policy listing only `Ingress` leaves egress untouched.
- If `policyTypes` is omitted, only `Ingress` applies. An egress-only policy must list `Egress`.

> FORGET: A policy does not "block X". It ISOLATES the selected pods, then ALLOWS what you list. Everything not listed is blocked.

## The YAML skeleton

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-network-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - ipBlock:
        cidr: 172.17.0.0/16
        except:
        - 172.17.1.0/24
    - namespaceSelector:
        matchLabels:
          project: myproject
    - podSelector:
        matchLabels:
          role: frontend
    ports:
    - protocol: TCP
      port: 6379
  egress:
  - to:
    - ipBlock:
        cidr: 10.0.0.0/24
    ports:
    - protocol: TCP
      port: 5978
```

| Part | Meaning |
|---|---|
| `spec.podSelector` | The pods this policy PROTECTS (the target). Empty `{}` means all pods in the namespace |
| `policyTypes` | `Ingress`, `Egress` or both |
| `ingress` then `from` | WHO may connect in |
| `egress` then `to` | WHERE the pod may connect out |
| `ports` | Port and protocol the rule covers. Traffic must match both the from/to part AND the ports part |

> FORGET: The top-level `podSelector` is the TARGET (who is protected), not who is allowed in. People swap them.

## The selectors inside from / to

| Selector | Selects |
|---|---|
| `podSelector` | Pods in the SAME namespace as the policy |
| `namespaceSelector` | ALL pods in namespaces with that label |
| `ipBlock` | An IP range (CIDR), with optional `except` |

Select a namespace by name using the label every namespace has:

```
namespaceSelector:
  matchLabels:
    kubernetes.io/metadata.name: prod
```

## THE trap: AND versus OR

One list item holding both selectors is AND:

```
  - from:
    - namespaceSelector:
        matchLabels:
          user: alice
      podSelector:
        matchLabels:
          role: client
```

Pods labelled `role=client` that are IN namespaces labelled `user=alice`.

Two list items (two dashes) is OR:

```
  - from:
    - namespaceSelector:
        matchLabels:
          user: alice
    - podSelector:
        matchLabels:
          role: client
```

Pods labelled `role=client` in the policy's own namespace, OR any pod in namespaces labelled `user=alice`.

> IMPORTANT: One dash = AND. Two dashes = OR. The only difference is a dash before `podSelector`. If in doubt, run `k describe netpol NAME` and read how Kubernetes understood it.

## Default policies

Deny all ingress in a namespace. Deny all ingress AND egress is the same with both types listed.

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

An empty `podSelector: {}` plus a policy type and NO rules means "isolate everything and allow nothing".

> WARNING: A deny-all EGRESS policy also blocks DNS. Pods then cannot resolve names. Add an egress rule allowing port 53, TCP and UDP.

`endPort` allows a port range (`endPort` is at least `port`, both numeric):

```
ports:
- protocol: TCP
  port: 32000
  endPort: 32768
```

## Reply traffic is automatic

For a connection that a rule allows, the reply traffic is implicitly allowed. Policies control who may START a connection, not each packet.

So if the API pod calls the DB pod and the DB is isolated: the DB needs only an INGRESS rule allowing the API pod on the DB port. The DB needs no egress rule for the answers. The API pod needs no ingress rule for the answers either.

| Pod | Needs |
|---|---|
| DB (isolated) | Ingress rule: allow the API pod on 3306 |
| API pod | An egress rule to the DB on 3306 ONLY IF a policy also isolates the API pod for egress (plus DNS if it uses a name) |

Egress is for connections a pod STARTS itself: calling the DB, calling a backup service, DNS lookups. If A must reach B and BOTH are isolated, A needs an egress rule and B needs an ingress rule.

> FORGET: Reply traffic is automatic. Egress is for connections a pod initiates, not for answers.

## Commands

```
k get netpol
k describe netpol NAME
k get pods --show-labels
k get ns --show-labels
```

## One method for any NetworkPolicy task

| Step | Question | Where in YAML |
|---|---|---|
| 1 | Which pods are protected? (the target) | `spec.podSelector` |
| 2 | Which direction? | `policyTypes` |
| 3 | Who is allowed? | `from` or `to` |
| 4 | Which port? | `ports` |
| 5 | Apply and describe | `k apply -f`, `k describe netpol` |

Read the real labels first with `k get pods --show-labels`. One typo and the policy selects nothing.

Example: "allow frontend pods to reach db pods on 3306" means target = db, direction = Ingress, from = frontend, TCP 3306.

## Worked lab: egress to two different pods

Task: allow egress from the Internal application ONLY to payroll (TCP 8080) and mysql (TCP 3306), plus DNS on port 53 TCP and UDP.

```
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: internal-policy
  namespace: default
spec:
  podSelector:
    matchLabels:
      name: internal
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          name: mysql
    ports:
    - protocol: TCP
      port: 3306
  - to:
    - podSelector:
        matchLabels:
          name: payroll
    ports:
    - protocol: TCP
      port: 8080
  - ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

Use the real label keys from `k get pods --show-labels`. `name: internal` is a guess.

My first attempt had three mistakes:

- One `ports` list under one `to` list. The ports apply to EVERY destination in that item, so mysql also got 8080 and payroll also got 3306. Use ONE egress item per destination.
- `- protocol: UDP` with no `port`. A port entry with no number matches all ports of that protocol. DNS needs `port: 53`.
- DNS was not allowed at all. DNS goes to the cluster DNS pods, not to mysql or payroll, so it needs its OWN egress item. An item with no `to` allows port 53 to any destination.

> FORGET: Two destinations with different ports need two egress items. DNS needs its own item with port 53 for both UDP and TCP.

## Exam wording

| Task says | Do |
|---|---|
| "Allow only pods X to access Y" | Target Y, Ingress, from X |
| "Deny all traffic to pods in this namespace" | `podSelector: {}`, Ingress, no rules |
| "Allow traffic only from namespace N" | `namespaceSelector` with N's label |
| "Pod can only talk out to the db" | Egress policy, plus DNS if names are used |
| "Which policy affects pod P?" | `k describe netpol` on each, compare the target selector with P's labels |
| "Why can't pod A reach pod B?" | Check labels, policyTypes, namespace, AND versus OR |

## Mistakes

- Wrong or mistyped label. Always check `--show-labels`.
- Swapping the target selector with the allowed selector.
- The AND/OR dash trap.
- Forgetting DNS under a deny-all egress.
- Expecting `podSelector` under `from` to match other namespaces. It matches only the policy's own namespace.
- Writing the policy in the wrong namespace.

## Practice questions

1. What does an empty `spec.podSelector: {}` select?
2. What makes a pod isolated for ingress?
3. Two policies select the same pod, one allows frontend and one allows monitoring. What gets through?
4. One dash versus two dashes before `podSelector` under `from`?
5. How do you select a namespace `prod` that has no custom labels?
6. What does a deny-all egress policy break?
7. Does the DB need an egress rule to send replies to the API pod?

# CRDs, Custom Controllers and Operators {domain=Cluster Architecture}

> NOTE: "Understand CRDs, install and configure operators" is in the v1.35 curriculum text (checked 2026-10-24). I believe it sits under Cluster Architecture. Learn the CRD in detail. Controllers and operators need only short context.

A CRD (CustomResourceDefinition) teaches the API server a NEW object type, for example `CronTab`. After that, `kubectl` handles it like a built-in.

| Term | Meaning |
|---|---|
| CRD | The definition of the new type. The blueprint |
| CR (custom resource) | One object made from that type |
| Custom controller | A program that watches the CRs and acts on them |
| Operator | A CRD plus a controller |

A CRD alone only stores data. Nothing happens until a controller acts on the objects.

## The CRD YAML

```
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: crontabs.stable.example.com
spec:
  group: stable.example.com
  scope: Namespaced
  names:
    plural: crontabs
    singular: crontab
    kind: CronTab
    shortNames:
    - ct
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              cronSpec:
                type: string
              image:
                type: string
              replicas:
                type: integer
```

| Field | Rule |
|---|---|
| `apiVersion` | `apiextensions.k8s.io/v1`. Not `v1`, not `apps/v1` |
| `metadata.name` | Must be `<plural>.<group>` exactly |
| `spec.scope` | `Namespaced` or `Cluster` (case-sensitive) |
| `names.kind` | CamelCase. The CR manifests use it |
| `versions[].served` | Whether the API serves this version |
| `versions[].storage` | Exactly ONE version is `true` |
| `schema.openAPIV3Schema` | The field types. Unknown fields are pruned |

## The custom object (CR)

```
apiVersion: stable.example.com/v1
kind: CronTab
metadata:
  name: my-new-cron-object
spec:
  cronSpec: "* * * * */5"
  image: my-awesome-cron-image
```

The CR's `apiVersion` is `group/version`. Its `kind` is the CRD's `names.kind`.

## Commands

```
k apply -f crd.yaml
k get crd
k get crontab
k get ct -o yaml
k describe crd crontabs.stable.example.com
k explain crontab.spec
k api-resources | grep -i cron
```

- Singular, plural and short names all work, and are not case-sensitive.
- `k get crd` lists the CRDs. CRDs themselves are not namespaced.
- The CRD creates the REST path `/apis/<group>/<version>/namespaces/*/<plural>`. It can take a few seconds to be established.

## Behaviour to know

- Deleting a CRD deletes ALL its custom objects. Recreating it starts empty.
- Deleting a namespace deletes the namespaced CRs inside it.
- RBAC for a CR uses the CRD's group in `apiGroups`:

```
rules:
- apiGroups: ["stable.example.com"]
  resources: ["crontabs"]
  verbs: ["get","list","create"]
```

## Controllers and operators (short context)

A controller is a loop that never stops: watch the desired state, compare it with the actual state, act to make reality match. Deployment and ReplicaSet controllers do this inside kube-controller-manager. A custom controller does the same for your own CRs. It runs as a normal Pod, usually a Deployment, OUTSIDE the control plane.

An operator is a CRD plus a controller that automates what a human operator would do: deploy an app, back it up, upgrade it. Example: a `SampleDB` CR makes the operator create PVCs and a StatefulSet. Operator Framework (Operator SDK and OLM) and kubebuilder are tools for WRITING and managing operators. Ready-made operators are listed on OperatorHub.io. You will not write controller code in the exam. Only recognise the names.

## Install and use an operator

```
k apply -f operator.yaml
k get crd
k get pods -A
k api-resources | grep -i <kind>
k apply -f my-cr.yaml
k get <kind>
```

The manifest normally holds the CRD, a ServiceAccount, RBAC and the controller Deployment. Steps: apply it, wait for the controller Pod to be Running, confirm the new type with `k get crd`, create the CR, then check the objects it creates.

| Symptom | First check |
|---|---|
| `no matches for kind` | CRD not installed. `k get crd` |
| CR created, nothing happens | Controller Pod not running. `k get pods -A`, then `k logs` |
| Controller logs show `forbidden` | Its ClusterRole is missing a permission. Fix RBAC, not the CRD |
| CR rejected on apply | A field breaks the schema. `k explain <kind>.spec` |

> FORGET: The CRD name must be `plural.group`. The CR apiVersion is `group/version`, but the CRD's own apiVersion is `apiextensions.k8s.io/v1`. Only one version has `storage: true`.

> FORGET: A CRD alone does nothing. If a CR is ignored, the controller is not running.

## Practice questions

1. A CRD has `plural: widgets` and `group: acme.io`. What must `metadata.name` be?
2. `kind: Widget` fails with "no matches for kind". First command?
3. You delete a CRD. What happens to its 20 CRs?
4. Write the RBAC rule that lets a user list `widgets`.
5. What two things make an operator?
6. Where does a custom controller run?

@@PART Part 7: Storage :: Volumes, PersistentVolumes and Claims, StorageClasses and dynamic provisioning, CSI (concept only) and a short StatefulSet primer. Storage is 10% of the exam.

# Volumes {domain=Storage}

Files written inside a container are lost when the container restarts, and containers in a pod cannot easily share files. A volume fixes both problems: data persistence and shared storage.

## The two-block rule (memorise)

| Block | Where | What it does |
|---|---|---|
| `volumes:` | Under pod `spec`, next to `containers` | DEFINES the volume (name and type) |
| `volumeMounts:` | Inside each container | MOUNTS it at a path in that container |

The `name` in `volumeMounts` must match the `name` in `volumes`.

```
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir: {}
```

> FORGET: `volumes` is at pod level (next to `containers`). `volumeMounts` is inside the container. Do not put both in the same place.

## Types to know

| Type | Lifetime | Use |
|---|---|---|
| `emptyDir` | As long as the POD is on the node | Scratch space, sharing files between containers |
| `hostPath` | Lives on the NODE, outlives the pod | Reading node files, logs |
| `configMap`, `secret` | Managed by Kubernetes | Config files (see ConfigMaps and Secrets) |
| `persistentVolumeClaim` | Lives beyond the pod | Durable storage (see next chapter) |

## emptyDir

- Created EMPTY when the pod is assigned to a node.
- ALL containers in the pod can read and write it, mounted at the same or different paths.
- Deleted permanently when the pod is removed from the node.
- A container crash does NOT delete it. The pod stays on the node.

```
volumes:
- name: cache-volume
  emptyDir:
    sizeLimit: 500Mi
    medium: Memory
```

`medium: Memory` uses RAM (tmpfs). Those files count against the container's memory limit.

> IMPORTANT: Exam pattern: TWO containers sharing ONE emptyDir. One `volumes` entry, two `volumeMounts` entries, one in each container.

## hostPath

Mounts a file or folder from the node's filesystem into the pod.

```
volumes:
- name: example-volume
  hostPath:
    path: /data/foo
    type: Directory
```

| `type` | Behaviour |
|---|---|
| (empty, default) | No check before mounting |
| `Directory` | Must already exist |
| `DirectoryOrCreate` | Created if missing |
| `File` | File must exist |
| `FileOrCreate` | File created if missing. The parent folder is NOT created |
| `Socket` | A Unix socket must exist |

- The docs warn of security risks: it can expose the kubelet's credentials or the container runtime socket. Avoid it unless the task needs it.
- Pods from one template can behave differently on different nodes, because the host files differ.
- A static pod can read a host config file this way, because static pods cannot use ConfigMaps.

> WARNING: With hostPath, if the pod moves to another node the data is NOT there. The data lives on one specific node.

## Other mount settings

| Setting | Where | Meaning |
|---|---|---|
| `readOnly: true` | In `volumeMounts` | The container cannot write to it |
| `subPath` | In `volumeMounts` | Mount a FOLDER inside the volume, not its root. One volume can serve several uses |

`subPath` and `subPathExpr` cannot be used together.

## Method: add a volume to a pod

1. Generate the YAML: `k run mypod --image=nginx $do > pod.yaml`
2. Add `volumes:` under `spec`.
3. Add `volumeMounts:` inside the container. The names must match.
4. `k apply -f pod.yaml --dry-run=client`, then apply.
5. Verify: `k exec mypod -- ls /cache` and `k describe pod mypod`.

There is no `kubectl run` flag for volumes. A running bare pod cannot get a volume with `edit` or `apply`: use `k replace --force -f pod.yaml`. For a Deployment, edit the pod template.

## Exam wording

| Task says | Do |
|---|---|
| "Share files between two containers in a pod" | `emptyDir` mounted in both |
| "Mount /var/log from the node into the pod" | `hostPath` with `path: /var/log`, plus `readOnly: true` if asked |
| "Data must survive a container restart" | `emptyDir` is enough |
| "Data must survive pod deletion" | PV and PVC, not emptyDir |
| "Scratch space in RAM" | `emptyDir` with `medium: Memory` |
| "Pod fails to start with a hostPath" | Check `type`. `Directory` needs the folder to exist on that node |

## Practice questions

1. Where does `volumes:` go, and where does `volumeMounts:`?
2. Does emptyDir data survive a container crash? A pod deletion?
3. Two containers must share /data. Which volume type?
4. What does `type: DirectoryOrCreate` do?
5. What does `subPath` do?

# PersistentVolumes and PersistentVolumeClaims {domain=Storage}

> NOTE: "Manage persistent volumes and persistent volume claims" and "Configure volume types, access modes and reclaim policies" are named curriculum bullets (Storage, 10%). The most likely task is: PV, PVC and a pod that mounts it. Type that chain three times in a lab.

| Object | What it is | Made by | Namespaced? |
|---|---|---|---|
| PV | The actual storage (disk, NFS share, node folder) | Admin, or auto-created | NO (cluster-wide) |
| PVC | A REQUEST for storage ("I need 5Gi, ReadWriteOnce") | User | YES |
| Pod | Uses the PVC as a volume | User | Yes |

```
Pod  ->  PVC  ->  PV  ->  real storage
```

The pod never names the PV. It names the PVC.

## How a PVC binds to a PV

The PV must satisfy ALL of these:

| Check | Rule |
|---|---|
| Capacity | PV size is EQUAL TO OR BIGGER than the request |
| Access mode | The PV supports the mode the PVC asks for |
| StorageClass | The PV's `storageClassName` equals the PVC's `storageClassName` |
| Selector | If the PVC has a `selector`, the PV's labels must match |
| `volumeName` | If the PVC sets it, it binds to that exact PV |

- Binding is ONE-TO-ONE and exclusive. A 100Gi PV bound to a 10Gi claim wastes the rest.
- With no match, the claim stays Pending until a matching PV appears.
- The claim must be in the SAME namespace as the pod.

> FORGET: PVC stuck Pending? Check four things in order: StorageClass name, access mode, size (is any PV big enough), selector labels. Then `k describe pvc`.

## The YAML

PV (static, hostPath, the usual lab version):

```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-log
spec:
  capacity:
    storage: 100Mi
  accessModes:
  - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /pv/log
```

PVC:

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: claim-log-1
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 50Mi
```

Pod using the claim:

```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: myfrontend
    image: nginx
    volumeMounts:
    - mountPath: "/var/www/html"
      name: mypd
  volumes:
  - name: mypd
    persistentVolumeClaim:
      claimName: claim-log-1
```

- PVC nesting: `resources`, then `requests`, then `storage`.
- `accessModes` is a list (dash).
- In the pod the volume type is `persistentVolumeClaim` with `claimName`. The `claimName` is the PVC's name, NOT the PV's.

## Access modes

| Mode | Short | Meaning |
|---|---|---|
| `ReadWriteOnce` | RWO | Read-write by ONE NODE. Several pods on that node may still use it |
| `ReadOnlyMany` | ROX | Read-only by many nodes |
| `ReadWriteMany` | RWX | Read-write by many nodes |
| `ReadWriteOncePod` | RWOP | Read-write by ONE POD in the cluster. CSI volumes only |

- A volume is mounted with one mode at a time.
- Access modes are used to MATCH claims and volumes. They are NOT write protection.
- `hostPath` supports only RWO. NFS supports RWO, ROX and RWX.
- ROX and RWX can only be used by pods in one namespace, because PVCs are namespaced.

## Reclaim policy (what happens to the PV after the PVC is deleted)

| Policy | Result |
|---|---|
| Retain | PV stays, status `Released`. Data stays. NOT reusable until an admin cleans it up |
| Delete | PV and the real storage are removed. Default for dynamically provisioned PVs |
| Recycle | Basic scrub. Deprecated |

To reuse a Retained volume: delete the PV, clean the data, create a new PV with the same storage definition. Change the policy of a PV:

```
k patch pv <pv-name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

## PV phases

| Phase | Meaning |
|---|---|
| `Available` | Free, not yet bound |
| `Bound` | Bound to a claim |
| `Released` | The claim was deleted, but the storage is not yet reclaimed |
| `Failed` | Automatic reclaim failed |

## The StorageClass binding trap

- A PV with NO `storageClassName` binds only to a PVC that requests no class.
- A PVC with `storageClassName: ""` (empty string) requests a PV with no class.
- A PVC with the field MISSING gets the cluster's DEFAULT StorageClass, if one exists. It then will NOT bind to a class-less PV.

| You want | Do |
|---|---|
| Bind to a static PV that has a class | Same `storageClassName` on both |
| Bind to a static PV with no class, while a default class exists | `storageClassName: ""` on the PVC |
| A volume created automatically | Use a StorageClass (next chapter) |

> WARNING: A PVC that requests class `""`, or has a `selector`, cannot get a dynamically provisioned PV.

## Other facts

- Protection: delete a PVC that a pod is using, and it shows `Terminating` with the finalizer `kubernetes.io/pvc-protection` until the pod is gone. Same for a PV bound to a PVC.
- Expanding: edit the PVC to a bigger size. It needs `allowVolumeExpansion: true` on the StorageClass. The existing volume is resized, no new PV is created. You can grow, never shrink.

## Commands

```
k get pv
k get pvc
k get pv,pvc
k describe pvc NAME
k describe pv NAME
```

There is no `k create pv` or `k create pvc`. Copy the YAML from the docs (search "persistent volumes"). `k get pv` shows STATUS, CLAIM, STORAGECLASS and RECLAIM POLICY. `k describe pvc` shows the Events when it is Pending.

## Method for a PV, PVC and pod task

1. Read the numbers: sizes, access mode, path, StorageClass, names, namespace.
2. Create the PV (if asked).
3. Create the PVC with the same `storageClassName` and a compatible mode. Size no bigger than the PV.
4. `k get pv,pvc`. Both must show Bound.
5. Create or edit the pod: `volumes` with `persistentVolumeClaim.claimName`, and `volumeMounts`.
6. Verify: `k exec POD -- ls /mount/path` and `k describe pod POD`.

A bare pod cannot get a new volume with `apply` or `edit`. Use `k replace --force -f`. For a Deployment, edit the pod template.

## Exam wording

| Task says | Do |
|---|---|
| "Create a PV of 1Gi, hostPath /mnt/data, RWO" | PV YAML with `hostPath` |
| "Create a PVC requesting 500Mi" | PVC YAML. Check the access mode matches the PV |
| "Mount the PVC in the pod at /var/log" | `claimName` in `volumes`, `mountPath` in `volumeMounts` |
| "PVC is Pending" | Check class, mode, size, selector with `k describe pvc` |
| "Keep the PV data after the PVC is deleted" | `persistentVolumeReclaimPolicy: Retain` |
| "Which PV is the PVC bound to?" | `k get pvc`, VOLUME column |
| "Resize the PVC" | Edit the PVC size. Needs `allowVolumeExpansion` |

## Mistakes

- A PVC bigger than every PV, or a different `storageClassName`.
- A PVC asking for RWX when the PV offers only RWO.
- Forgetting `storageClassName: ""` for a class-less PV while a default class exists.
- Wrong namespace. The PVC must be in the pod's namespace.
- Using the PV's name in `claimName`.
- Expecting a Retained PV to be reusable straight away. It is `Released`, not `Available`.

## Practice questions

1. Which of PV and PVC is namespaced?
2. A PVC asks for 5Gi and the only PV is 10Gi with the same class and mode. Does it bind? How much does the claim get?
3. What does `ReadWriteOnce` limit: one pod or one node?
4. After the PVC is deleted the PV shows `Released`. Which reclaim policy?
5. Which name goes in `claimName`?
6. A PVC with no `storageClassName` is Pending in a cluster with a default class. The only PV has no class. What do you change?
7. Write the command that sets a PV's reclaim policy to Retain.

# StorageClasses and Dynamic Provisioning {domain=Storage}

> NOTE: "Implement storage classes and dynamic volume provisioning" is a named curriculum bullet.

With static provisioning an admin creates every PV by hand. A StorageClass (SC) lets the cluster create the PV AUTOMATICALLY when a PVC asks for it.

```
PVC (names a class)  ->  StorageClass  ->  provisioner creates the disk and a PV  ->  PV binds to the PVC
```

## The YAML

```
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-latency
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi-driver.example-vendor.example
reclaimPolicy: Retain
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
parameters:
  guaranteedReadWriteLatency: "true"
```

| Field | Meaning |
|---|---|
| `apiVersion` | `storage.k8s.io/v1` |
| `metadata.name` | The class name. A PVC requests the class by this name |
| `provisioner` | The driver that creates the volumes (a CSI driver name). Required |
| `parameters` | Driver-specific settings |
| `reclaimPolicy` | `Delete` or `Retain`. DEFAULT is `Delete` |
| `allowVolumeExpansion` | `true` lets you grow a PVC later |
| `volumeBindingMode` | `Immediate` (default) or `WaitForFirstConsumer` |

> FORGET: A StorageClass has NO `spec:`. `provisioner`, `reclaimPolicy` and the rest are top-level fields next to `metadata`.

## Use a class from a PVC

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myclaim
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: low-latency
  resources:
    requests:
      storage: 5Gi
```

You do NOT create a PV. The provisioner creates it. The pod then uses the PVC with `claimName`, as before.

## Default StorageClass

- A PVC with NO `storageClassName` gets the DEFAULT class.
- The default is marked by the annotation `storageclass.kubernetes.io/is-default-class: "true"`.
- With more than one default, the NEWEST is used. Keep only one.
- `storageClassName: ""` means "no class, never use the default".

Change the default: turn the old one off, turn the new one on, check.

```
k get storageclass
k patch storageclass standard -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
k patch storageclass gold -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

## Binding modes

| `volumeBindingMode` | When the PV is created and bound |
|---|---|
| `Immediate` (default) | As soon as the PVC is created |
| `WaitForFirstConsumer` | Only when a POD using the PVC is created |

Some storage is tied to a zone or node. Waiting lets the scheduler choose the node first.

> IMPORTANT: With `WaitForFirstConsumer` a PVC shows Pending until a pod uses it. This is NORMAL, not a fault. The fix is to create the pod. Do not use `nodeName` in that pod, it bypasses the scheduler and the PVC stays Pending. Use a node selector on `kubernetes.io/hostname`.

## Reclaim and expansion

- Dynamically created PVs get the class's `reclaimPolicy`. Default `Delete`: delete the PVC and the PV plus the real disk go with it.
- Hand-made PVs keep the policy they were given.
- To grow a volume, edit the PVC. It needs `allowVolumeExpansion: true`. Grow only, never shrink.

| | Static | Dynamic |
|---|---|---|
| Who creates the PV | Admin, by hand | The provisioner, automatically |
| The PVC needs | A matching PV to exist | A StorageClass |
| Typical lab | PV, PVC, pod | SC, PVC, pod (no PV) |

Local storage (my knowledge, concept only): it has no provisioner, so the class uses `provisioner: kubernetes.io/no-provisioner` and `WaitForFirstConsumer`. You still create the PVs by hand.

## Commands

```
k get sc
k describe sc NAME
k get pvc,pv
k describe pvc NAME
```

`k get sc` shows PROVISIONER, RECLAIMPOLICY, VOLUMEBINDINGMODE and ALLOWVOLUMEEXPANSION in one table. There is no `k create sc`. Copy the YAML from the docs (search "storage classes").

## Method for a dynamic provisioning task

1. `k get sc`. Read the class names, provisioners, the default and the binding mode.
2. Create the StorageClass if the task asks for one.
3. Create the PVC with `storageClassName`, an access mode and a size.
4. Create the pod with `claimName`.
5. `k get pvc,pv`. The PVC is Bound and a PV now exists that you did not create. With `WaitForFirstConsumer` the PVC stays Pending until the pod exists.
6. Still Pending? `k describe pvc` and read the Events.

## Exam wording

| Task says | Do |
|---|---|
| "Create a StorageClass X with provisioner Y" | SC YAML, top-level `provisioner` |
| "Make X the default" | `k patch` the annotation to `"true"`, and the old default to `"false"` |
| "Keep the data after the PVC is deleted" | `reclaimPolicy: Retain` on the class |
| "Allow PVCs of this class to be resized" | `allowVolumeExpansion: true` |
| "Delay volume creation until a pod uses it" | `volumeBindingMode: WaitForFirstConsumer` |
| "PVC is Pending" | `k describe pvc`: wrong class name, no driver pods, or `WaitForFirstConsumer` with no pod yet |
| "Which class is the default?" | `k get sc`, the one marked `(default)` |

## Mistakes

- Putting the SC fields under `spec:`.
- A misspelled class name in the PVC. It never binds.
- Writing the annotation value without quotes. It is a string: `"true"`.
- Two default classes. Turn the old one off first.
- Forgetting `Delete` is the default policy, so a dynamic PV loses its data with the PVC.
- Treating Pending under `WaitForFirstConsumer` as a fault.
- Creating a PV by hand for a dynamic PVC.

## Practice questions

1. Which field names the CSI driver in a StorageClass?
2. A PVC has no `storageClassName`. Which class does it get?
3. What is the default `reclaimPolicy` of a StorageClass?
4. A PVC on a `WaitForFirstConsumer` class is Pending and no pod exists. Is that a fault?
5. Write the commands that make `gold` the default and `standard` not the default.
6. What must be true to grow a PVC from 5Gi to 10Gi?

# Container Storage Interface (Concept Only) {domain=Cluster Architecture}

> NOTE: The curriculum line is "Understand extension interfaces (CNI, CSI, CRI, etc.)". There is nothing to type, so keep it to this box. The only practical part is the PVC-Pending rule at the end.

- CRI = containers. CNI = network. CSI = storage.
- CSI is a standard plug-in interface. It lets storage vendors connect their storage to Kubernetes WITHOUT changing Kubernetes code. The driver is an app you install, not part of Kubernetes itself.
- The link to what you know: PVC, then StorageClass, then `provisioner` (the driver name), then PV. The `provisioner` must match the installed driver's name.
- Older plug-ins were built into Kubernetes ("in-tree") or used FlexVolume (deprecated since 1.23). CSI drivers are out-of-tree.
- In a PV, the CSI source has `driver`, `volumeHandle`, `fsType`. You almost never write it by hand, dynamic provisioning creates it.
- Expansion, snapshots and some access modes depend on the driver supporting them.

> FORGET: PVC stuck Pending and no driver pods running? The CSI driver for that StorageClass is missing. Check `k get sc` for the provisioner and `k get pods -A` for the driver.

```
k get sc
k get csidrivers
k get pods -A
```

`k get csidrivers` is from my knowledge, not the docs pages I read.

# StatefulSets (Context Only) {domain=Workloads and Scheduling}

> NOTE: Not in the course and not named in the curriculum bullets. This is only a primer so the word means something. A StatefulSet is a workload like a Deployment, but for apps that need a stable identity and their own storage, such as databases.

## Deployment versus StatefulSet

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random (`web-7d9f-x2k`) | Stable and ordered (`web-0`, `web-1`, `web-2`) |
| Start order | All at once | One at a time, in order 0, 1, 2 |
| Delete and scale-down order | Any | Reverse order (2, 1, 0) |
| Storage | Shared, or none | Each pod gets its OWN PVC |
| Pod comes back as | A new pod | The SAME name, same storage |
| Needs a Service | Optional | A HEADLESS Service (you create it) |

The docs list the four reasons to use one: stable unique network identifiers, stable persistent storage, ordered deployment and scaling, and ordered rolling updates. If the app needs none of them, use a Deployment.

## The YAML (docs example)

```
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  ports:
  - port: 80
    name: web
  clusterIP: None
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: "nginx"
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: registry.k8s.io/nginx-slim:0.21
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

| Part | Meaning |
|---|---|
| `clusterIP: None` | Makes the Service HEADLESS: no cluster IP, DNS returns the pod addresses |
| `serviceName` | Names that headless Service. Required. You must create the Service yourself |
| `selector.matchLabels` | Must match the template labels (same as a Deployment) |
| `template` | The pod template (same as a Deployment) |
| `volumeClaimTemplates` | A PVC TEMPLATE. Each pod gets its own PVC made from it |
| `volumeMounts` name | Must match the name in `volumeClaimTemplates` (`www`) |

Only two things differ from a Deployment: `serviceName`, and `volumeClaimTemplates` in place of a `volumes` entry for storage.

## Identity and storage rules

- Pod names are `<statefulset name>-<ordinal>`: `web-0`, `web-1`. Ordinals start at 0.
- Each pod gets a DNS name through the headless Service: `web-0.nginx.default.svc.cluster.local`. The pattern is `<pod>.<service>.<namespace>.svc.cluster.local`.
- Each pod gets one PVC per template. The PVC is named `<template name>-<pod name>`, so `www-web-0` and `www-web-1` (my knowledge for the naming).
- The storage comes from dynamic provisioning (the default StorageClass or one named in the template), or from pre-made PVs.
- Deleting a StatefulSet or scaling it down does NOT delete its PVCs and PVs. This protects the data. Delete them by hand.
- Create order is 0, 1, 2. Pod 1 waits until pod 0 is Running and Ready. Delete order is reverse.
- A faster option, `podManagementPolicy: Parallel`, starts all pods at once. The default is `OrderedReady`.
- To end a StatefulSet cleanly, scale it to 0 before deleting it.

## Commands (my knowledge for `sts`)

```
k get sts
k get pods
k get pvc
k scale sts web --replicas=3
k describe sts web
```

`sts` is the short name. A StatefulSet has no `kubectl create` shortcut: generate a Deployment with `k create deploy ... $do`, change `kind` to `StatefulSet`, delete the `strategy` line, and add `serviceName` and `volumeClaimTemplates`. That is the same trick as the DaemonSet.

## Practice questions

1. Name two differences between a Deployment and a StatefulSet.
2. What is a headless Service, and which field makes it?
3. What are the pod names of a StatefulSet `db` with 3 replicas?
4. What does `volumeClaimTemplates` do?
5. You delete a StatefulSet. What happens to its PVCs?

@@PART Part 8: Networking :: Linux networking basics, DNS and CoreDNS, CNI and the pod network, Services, Ingress, Gateway API. Services and Networking is 20% of the exam. Kubernetes facts were checked against the docs. Linux commands and plugin file paths are from the course and my own knowledge.

# Networking Basics: ip Commands and Namespaces {domain=Services and Networking}

These are Linux tools, not Kubernetes. You need them to answer "which interface or route does this node use?".

## The ip commands

| Command | What it does |
|---|---|
| `ip link` | List the network interfaces and their state (UP or DOWN) |
| `ip addr` (or `ip a`) | Show the IP address on each interface |
| `ip addr add 192.168.1.10/24 dev eth0` | Give an interface an address |
| `ip route` (or `ip r`) | Show the routing table: where traffic to each network is sent |
| `ip route add 192.168.2.0/24 via 192.168.1.1` | Add a route: to reach 192.168.2.0/24, go through the router 192.168.1.1 |
| `cat /proc/sys/net/ipv4/ip_forward` | `1` = this machine passes packets between networks, `0` = it does not |

- Addresses and routes added with `ip` are lost on reboot. To keep them, they must go in the OS network config. Same for `ip_forward`: set `net.ipv4.ip_forward=1` in `/etc/sysctl.conf` to keep it.
- A machine only acts as a router between two networks if `ip_forward` is 1.

## Exam pattern: which interface carries node-to-node traffic?

1. `k get nodes -o wide` and read the `INTERNAL-IP` of the node.
2. SSH to that node and run `ip a`.
3. The interface that holds that exact IP is the answer (often `eth0`). Check with `ip a | grep -B2 <IP>`.

> FORGET: Do not guess from the interface name. Match the node's INTERNAL-IP to the interface that holds it. `cni0`, `flannel.1`, `weave` and `docker0` carry POD traffic, not the node address.

## Network namespaces (concept only)

- A network namespace is a private copy of the network stack: its own interfaces, its own IP, its own routes.
- Every pod gets one network namespace. All containers in the pod share it. That is why they share one IP and talk over `localhost`.
- A virtual cable (a veth pair) joins the pod namespace to the node. On the node, the cable's other end plugs into a bridge, so pods on the same node can reach each other.
- The tool is `ip netns` (`add`, `list`, `exec`). It is not on the curriculum. Know only the idea.

## Practice questions

1. Which command shows the routing table?
2. What does `ip_forward = 0` mean?
3. Two containers in one pod: how many IPs and why?
4. How do you find the interface used for node-to-node traffic?

Answers: 1) `ip route`. 2) The machine will not pass packets between networks. 3) One IP, because they share the pod's network namespace. 4) Take INTERNAL-IP from `k get nodes -o wide`, then find it in `ip a` on that node.

# DNS and CoreDNS {domain=Services and Networking}

## DNS on a Linux machine (short)

| File | Role |
|---|---|
| `/etc/hosts` | Fixed name to IP list, checked first |
| `/etc/resolv.conf` | Which DNS server to ask (`nameserver`) and which `search` suffixes to add to short names |
| `/etc/nsswitch.conf` | The order of lookup: `files` (hosts) then `dns` |

- `nslookup` and `dig` ask the DNS server directly and ignore `/etc/hosts`. `ping` uses the full order.

## Names inside Kubernetes

Every Service gets a DNS name. The full form is `<service>.<namespace>.svc.cluster.local`.

| You write | Works from |
|---|---|
| `web-svc` | A pod in the SAME namespace |
| `web-svc.dev` | Any namespace |
| `web-svc.dev.svc` | Any namespace |
| `web-svc.dev.svc.cluster.local` | Anywhere (full name) |

- A pod's `/etc/resolv.conf` is written by Kubernetes. It points `nameserver` to the cluster DNS Service and has `search <ns>.svc.cluster.local svc.cluster.local cluster.local` and `options ndots:5`. The search list is why short names work.
- Default `dnsPolicy` is `ClusterFirst`: names that are not in the cluster domain go to the node's upstream DNS.
- `dnsPolicy: ClusterFirstWithHostNet` is needed for pods with `hostNetwork: true`.

## CoreDNS

| Fact | Value |
|---|---|
| Runs as | A Deployment in the `kube-system` namespace (pods have label `k8s-app=kube-dns`) |
| Reached through | The Service named `kube-dns` in `kube-system` (the legacy name is kept on purpose) |
| Its config | A file called the Corefile, stored in the ConfigMap `coredns` in `kube-system` |
| Cluster plugin | `kubernetes cluster.local in-addr.arpa ip6.arpa { ... }` answers cluster names |
| Everything else | `forward . /etc/resolv.conf` sends other names to the node's DNS |

```
k get pods -n kube-system -l k8s-app=kube-dns
k get svc -n kube-system kube-dns
k -n kube-system get cm coredns -o yaml
```

## Debug a DNS problem (in this order)

1. From a pod: `k exec POD -- nslookup kubernetes.default`. If this fails, it is a DNS problem, not your app.
2. `k exec POD -- cat /etc/resolv.conf`. The nameserver must be the `kube-dns` Service IP.
3. `k get pods -n kube-system -l k8s-app=kube-dns`. Are they Running?
4. `k logs -n kube-system -l k8s-app=kube-dns`. Look for errors (a bad Corefile shows here).
5. `k get svc,endpointslice -n kube-system`. Does `kube-dns` have endpoints?
6. Check the ConfigMap `coredns` for a typo.

> FORGET: Short name `web-svc` fails from another namespace. Use `web-svc.<namespace>`.

> NOTE: CoreDNS needs a working pod network to start. If the CNI is missing, CoreDNS pods stay Pending or ContainerCreating (see next chapter).

## Practice questions

1. What is the full DNS name of Service `db` in namespace `prod`?
2. Where does the CoreDNS configuration live?
3. A pod cannot resolve a Service name. What is your first test?
4. Why does `web-svc` fail from another namespace?

Answers: 1) `db.prod.svc.cluster.local`. 2) The Corefile inside the ConfigMap `coredns` in `kube-system`. 3) `nslookup kubernetes.default` from the pod. 4) The search list only adds the pod's own namespace. Add `.<namespace>`.

# CNI, the Pod Network and IPAM {domain=Services and Networking}

## The network model (verified in the docs)

- Every pod gets its own cluster-wide IP.
- All pods can reach all other pods, on any node, WITHOUT NAT.
- Agents on a node (like the kubelet) can reach all pods on that node.
- Kubernetes itself does NOT build this network. A plugin does.

## CNI (Container Network Interface)

- CNI is a standard that says how the container runtime asks a network plugin to give a pod its network. When a pod starts, the runtime calls the plugin. When it stops, the plugin cleans up.
- Plugin config is in `/etc/cni/net.d/` and plugin binaries are in `/opt/cni/bin/` (usual defaults; not from the K8s docs).
- Common plugins: Calico, Cilium, Flannel, Weave. NetworkPolicy only works if the plugin enforces it. Flannel alone does not (my knowledge).
- `kubeadm` does NOT install a CNI. Without one, nodes are NotReady and CoreDNS cannot start. Install one with `k apply -f <plugin manifest>`.
- One pod network per cluster.

```
ls /etc/cni/net.d/
ls /opt/cni/bin/
k get pods -n kube-system
```

The file name in `/etc/cni/net.d/` (for example `10-weave.conflist`) tells you which plugin is configured.

## Three ranges that must not overlap

| Range | Used for | Where it is set |
|---|---|---|
| Node network | Node IPs | Your infrastructure |
| Pod CIDR | Pod IPs | The CNI plugin or `kubeadm --pod-network-cidr` |
| Service CIDR | Service ClusterIPs | `--service-cluster-ip-range` on kube-apiserver |

## How pods reach each other (concept)

- Same node: both pods plug into a bridge on the node (often `cni0`) and talk through it.
- Different nodes: the plugin sends the traffic between nodes through an overlay tunnel (for example `flannel.1`) or by routing.

## IPAM

- IPAM = IP Address Management. It is the part of the plugin that hands each pod a unique IP and makes sure no IP is given twice.
- Weave (course lab): the default range is 10.32.0.0/12. Weave splits it between the nodes. It runs as the DaemonSet `weave-net` in `kube-system`.
- Find the pod range for Weave: `k logs -n kube-system <weave-net-pod> -c weave | grep ipalloc-range`.

> FORGET: Pod range, Service range and node range are three different things. The Service range is in the API server manifest. The Weave pod range is in the weave pod log.

## Practice questions

1. Name the rule about NAT for pod-to-pod traffic.
2. How do you see which CNI plugin is configured on a node?
3. Nodes are NotReady right after `kubeadm init`. Likely cause?
4. What does IPAM do?

Answers: 1) Pods reach each other without NAT. 2) Look in `/etc/cni/net.d/`. 3) No CNI plugin is installed yet. 4) Gives each pod a unique IP.

# Service Networking {domain=Services and Networking}

Service YAML and NodePort were covered in Part 1. This chapter is how a Service works and what to check when it breaks.

## How a Service works

A Service is an IP address plus a rule. Three parts make it work:

| Part | Job |
|---|---|
| Service | Holds the stable ClusterIP, port and `selector` |
| EndpointSlice | The live list of pod IPs that match the selector. Kubernetes updates it |
| kube-proxy | Runs on EVERY node. Watches Services and EndpointSlices and writes rules that send traffic aimed at the ClusterIP to one of the pod IPs |

- The ClusterIP is virtual: no interface owns it.
- kube-proxy modes: `iptables` (default today), `ipvs`, `nftables`. See the pod's logs: `k logs -n kube-system <kube-proxy-pod>`.

> FORGET: Endpoints show `<none>`: the selector does not match the pod labels, or the pods are not Ready.

## Service types

| Type | Reached from | Notes |
|---|---|---|
| `ClusterIP` (default) | Inside the cluster | Virtual IP from the service range |
| `NodePort` | `<any node IP>:<nodePort>` | Default range 30000-32767. Includes a ClusterIP |
| `LoadBalancer` | Cloud load balancer | Needs a cloud provider. Without one, EXTERNAL-IP stays `<pending>` |
| `ExternalName` | Inside | Only a DNS alias (CNAME). No proxying |

- Headless: `clusterIP: None`. No virtual IP and no kube-proxy. DNS returns the pod IPs. Used with StatefulSets.

## The two ranges

| Range | Flag on kube-apiserver |
|---|---|
| Service ClusterIPs | `--service-cluster-ip-range` |
| NodePort ports | `--service-node-port-range` (default 30000-32767) |

```
grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml
```

This is NOT the pod range and NOT the node range. `k get svc kubernetes` shows one IP from the service range, as a sanity check.

## Commands

```
k expose deploy web --port=80
k expose deploy web --port=80 --type=NodePort
k create service clusterip web-svc --tcp=80:8080
k get svc
k get endpoints web-svc
k get endpointslice
k describe svc web-svc
```

## Troubleshoot a Service in this order

1. `k get svc NAME`: type, port, ClusterIP right?
2. `k get endpoints NAME`: empty means selector mismatch or pods not Ready.
3. `k get pods --show-labels`: compare with the Service selector.
4. `targetPort` equals the container's real port?
5. `k exec POD -- curl SERVICE:PORT` (if it works by IP but not by name, it is DNS).
6. A NetworkPolicy blocking it? `k get netpol -A`
7. kube-proxy pods running? `k get pods -n kube-system`

## Practice questions

1. What does kube-proxy do and where does it run?
2. Where is the Service IP range set?
3. `k get endpoints web-svc` shows `<none>`. First check?
4. What does `clusterIP: None` do?

Answers: 1) Writes the rules that turn a Service IP into a pod IP, on every node. 2) `--service-cluster-ip-range` on kube-apiserver. 3) Compare the Service selector with the pod labels. 4) Makes it headless: DNS returns pod IPs.

# Ingress {domain=Services and Networking}

Ingress is a routing table for HTTP and HTTPS traffic. The Ingress API is frozen: it still works but gets no new features, and Kubernetes now recommends Gateway API (next chapter).

## The pieces

| Piece | What it is |
|---|---|
| Ingress resource | Your YAML with the rules. Only data, it does nothing alone |
| Ingress controller | A reverse proxy (for example NGINX) running as pods. It reads the rules and routes the traffic |
| Service | The stable address of each app. The Ingress points at Services, never at pods |
| IngressClass | Says which controller handles which Ingress |

Path of a request: user, then the controller's Service (NodePort or LoadBalancer), then the controller pod (applies the rules), then the app's Service, then a pod.

> FORGET: An Ingress without a controller does nothing. Check for controller pods first. Kubernetes does not install one by default.

> NOTE: The ingress-nginx README says that project is retired (best-effort maintenance only until March 2026) and recommends a Gateway API implementation. The course still uses NGINX.

## Order of creation

1. Apps (Deployments).
2. A Service for each app.
3. The Ingress controller, a Service in front of it, and the IngressClass (in the exam usually already installed).
4. The Ingress resource (it refers to the Services and the class).

## YAML

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
  namespace: shop
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: shop.example.com
    http:
      paths:
      - path: /watch
        pathType: Prefix
        backend:
          service:
            name: watch-svc
            port:
              number: 80
      - path: /wear
        pathType: Prefix
        backend:
          service:
            name: wear-svc
            port:
              number: 80
```

| Field | Meaning |
|---|---|
| `ingressClassName` | Which controller handles this Ingress. If omitted, a default IngressClass must exist |
| `host` | Optional. Without it the rule matches all hosts |
| `path` + `pathType` | `pathType` is REQUIRED |
| `backend.service` | `name` plus `port.number` or `port.name` |

| pathType | Meaning |
|---|---|
| `Prefix` | Matches by `/`-separated pieces. `/foo` matches `/foo`, `/foo/`, `/foo/x`. Not `/foobar` |
| `Exact` | Only that exact path, case-sensitive. `/foo` does not match `/foo/` |
| `ImplementationSpecific` | The controller decides |

When several paths match, the longest wins. A tie goes to `Exact`.

## TLS

The certificate is in a Secret of type `kubernetes.io/tls` (keys `tls.crt` and `tls.key`). The `hosts` under `tls` must match a `host` in the rules.

```
spec:
  tls:
  - hosts:
    - shop.example.com
    secretName: shop-tls
```

Make the Secret: `k create secret tls shop-tls --cert=... --key=...`

## rewrite-target (NGINX only)

- The apps serve their page at `/`. They have no `/watch` page. Without help the app receives `/watch` and answers 404.
- The annotation `nginx.ingress.kubernetes.io/rewrite-target: /` changes the path to `/` before forwarding. It is a search and replace on the matched path.
- It replaces the whole path, so `/watch/page2` also loses `page2`. To keep the rest you need capture groups (the docs example also needs `use-regex: "true"` and `pathType: ImplementationSpecific`). Treat that as an idea only.
- Annotations are controller-specific. Another controller ignores this one.

## Commands

```
k get ingress -A
k describe ingress shop-ingress -n shop
k get ingressclass
k create ingress shop-ingress -n shop --class=nginx --rule="shop.example.com/watch*=watch-svc:80" $do
```

- In `--rule`, a trailing `*` means `Prefix` (my knowledge). Check with `k create ingress -h`. The command does not add the rewrite annotation, so add it by hand.
- `k describe ingress` showing `<error: endpoints not found>` means the Service name or port is wrong.

## Traps

> FORGET: The Ingress and its Services must be in the SAME namespace. The controller can be elsewhere.

> FORGET: App answers 404 through the Ingress but works through its Service: add `rewrite-target: /`.

## Troubleshoot in this order

1. Controller pods running?
2. `ingressClassName` matches a real IngressClass?
3. `k describe ingress`: backend errors?
4. The Service has endpoints?
5. Same namespace?
6. `path`, `pathType` and rewrite correct?

## Practice questions

1. Which two things are needed for Ingress to work?
2. You created only the Ingress. What happens?
3. Which field links an Ingress to a controller?
4. App gives 404 through the Ingress but works directly. Fix?
5. Can an Ingress point to a Service in another namespace?

Answers: 1) The Ingress resource and an Ingress controller. 2) Nothing, there is no controller to act on it. 3) `ingressClassName`. 4) Add the `rewrite-target: /` annotation. 5) No.

# Gateway API {domain=Services and Networking}

Gateway API is the newer replacement for Ingress. It is NOT built into Kubernetes: it is a set of CRDs that you install, plus a controller. It has no Ingress kind, so old Ingresses are converted once by hand. It does things Ingress needed annotations for (header matching, traffic weights, redirects, rewrites).

## The four kinds

| Kind | What it is | Ingress equivalent |
|---|---|---|
| GatewayClass | Names the controller that handles Gateways of this class. Cluster-wide | IngressClass |
| Gateway | The entry point: ports, protocols, hostnames, TLS (called listeners) | The controller's front door |
| HTTPRoute | The HTTP rules: host, path, header, to Service | The `rules:` of an Ingress |
| GRPCRoute | Same as HTTPRoute for gRPC | none |

Chain: `HTTPRoute` (parentRefs) to `Gateway` (gatewayClassName) to `GatewayClass` to controller.

## Order of creation

1. Gateway API CRDs (check: `k get crd | grep gateway`).
2. A Gateway controller (usually pre-installed).
3. GatewayClass (check: `k get gatewayclass`).
4. Apps and Services.
5. Gateway (you write it).
6. HTTPRoute (you write it).

Install the standard CRDs: `kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml`

## YAML

```
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: example-gateway
  namespace: shop
spec:
  gatewayClassName: example-class
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: "www.example.com"
```

```
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-route
  namespace: shop
spec:
  parentRefs:
  - name: example-gateway
  hostnames:
  - "www.example.com"
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /watch
    backendRefs:
    - name: watch-svc
      port: 80
```

| Field | Meaning |
|---|---|
| `gatewayClassName` | Links the Gateway to its GatewayClass |
| `listeners` | Port, protocol, optional hostname, TLS |
| `parentRefs` | Which Gateway the Route attaches to. `sectionName` picks one listener |
| `hostnames` | Host header to match (checked before anything else) |
| `matches` | Path and header conditions |
| `filters` | Changes to the request: header edit, redirect, rewrite |
| `backendRefs` | The Services to send traffic to. `name` and `port` are flat |

Matching rules:
- Several `matches` in one rule are OR. The path and headers inside ONE match are AND.
- No `matches` at all means prefix `/`, so everything.
- The most specific match wins.
- Path types: `PathPrefix`, `Exact`.
- By default a Gateway only accepts Routes from its OWN namespace. Other namespaces need `allowedRoutes`.

## Tasks you may get

Header match: add `headers` to a match (`type: Exact`, `name: env`, `value: canary`) and send it to a canary Service. The rule without `matches` is the default.

Traffic split (90 to v1, 10 to v2):

```
rules:
- backendRefs:
  - name: foo-v1
    port: 8080
    weight: 90
  - name: foo-v2
    port: 8080
    weight: 10
```

- `weight` is a proportion, not a percent. The sum is the denominator. Default weight is 1. A single backend gets 100%. `weight: 0` means no traffic.

HTTP to HTTPS redirect: needs a Gateway with an HTTP and an HTTPS listener, and a Route on the HTTP listener (`sectionName: http`) with this filter:

```
filters:
- type: RequestRedirect
  requestRedirect:
    scheme: https
    statusCode: 301
```

URL rewrite (replaces the Ingress rewrite-target annotation):

```
filters:
- type: URLRewrite
  urlRewrite:
    path:
      type: ReplacePrefixMatch
      replacePrefixMatch: /fennel
```

- `ReplacePrefixMatch` swaps only the matching prefix. `ReplaceFullPath` (with `replaceFullPath`) swaps the whole path.
- Redirect and rewrite filters cannot be used together in one rule.

Add a request header:

```
filters:
- type: RequestHeaderModifier
  requestHeaderModifier:
    add:
    - name: my-header-name
      value: my-header-value
```

TLS goes on the GATEWAY listener, not the Route:

```
listeners:
- name: https
  protocol: HTTPS
  port: 443
  hostname: foo.example.com
  tls:
    certificateRefs:
    - kind: Secret
      group: ""
      name: foo-example-com-cert
```

## Commands

```
k get gatewayclass
k get gateway,httproute -A
k describe gateway example-gateway -n shop
k describe httproute shop-route -n shop
```

- Healthy status shows `Accepted: True` and `Programmed: True` (my knowledge).
- I know of no `kubectl create` for these kinds. Copy the YAML from the docs and edit it. Which doc sites the exam allows was not verified, so check the candidate handbook.

## Traps

> FORGET: HTTPRoute needs `parentRefs`. Without it the Route attaches to nothing.

> FORGET: Gateway and Route must share a namespace unless `allowedRoutes` is set.

> FORGET: `weight` is a proportion. 3 and 1 give 75 and 25. No weight means 1.

> FORGET: CRDs missing gives `no matches for kind "Gateway"`. Controller missing means the objects exist but nothing is served.

## Troubleshoot in this order

1. CRDs installed?
2. Controller running, and the GatewayClass exists and matches `gatewayClassName`?
3. `k describe gateway`: Accepted and Programmed?
4. Route `parentRefs` name and namespace correct?
5. Same namespace or `allowedRoutes`?
6. `backendRefs` Service name and port right? The Service has endpoints?
7. Path, host and header match what you send?

## Practice questions

1. Name the four kinds and say what each does.
2. How does an HTTPRoute know which Gateway to use?
3. Where does TLS go in Gateway API?
4. Send 80% to v1 and 20% to v2. Which weights?
5. The Route is in namespace `b`, the Gateway in `a`, nothing works. Why?

Answers: 1) GatewayClass picks the controller, Gateway is the entry point, HTTPRoute holds HTTP rules, GRPCRoute holds gRPC rules. 2) `parentRefs`. 3) On the Gateway listener (`tls.certificateRefs`). 4) 80 and 20 (or 4 and 1). 5) The default `allowedRoutes` allows only the Gateway's own namespace.

# Migrate an Ingress to Gateway API {domain=Services and Networking}

A worked example. If the exam gives you an Ingress and asks for a Gateway and an HTTPRoute, do this.

## The existing Ingress

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-ingress
  namespace: shop
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - shop.example.com
    secretName: shop-tls
  rules:
  - host: shop.example.com
    http:
      paths:
      - path: /watch
        pathType: Prefix
        backend:
          service:
            name: watch-svc
            port:
              number: 80
      - path: /wear
        pathType: Prefix
        backend:
          service:
            name: wear-svc
            port:
              number: 80
```

## Task

GatewayClass `nginx-gw` exists. In namespace `shop` create Gateway `shop-gateway` and HTTPRoute `shop-route`: HTTPS on 443 for `shop.example.com` with Secret `shop-tls`, `/watch` to `watch-svc:80`, `/wear` to `wear-svc:80`, and the apps still receive `/`. Do not delete the Ingress.

## Side-by-side map

| Ingress | Gateway API |
|---|---|
| `ingressClassName` | Gateway `gatewayClassName` |
| `tls` / `secretName` | Gateway listener `tls.certificateRefs` |
| `host` | Listener `hostname` and Route `hostnames` |
| Port 443 (implied) | Listener `port: 443`, written out |
| `path` + `pathType: Prefix` | `matches[].path` with `PathPrefix` |
| `backend.service.name` and `port.number` | `backendRefs[].name` and `port` |
| `rewrite-target` annotation | `URLRewrite` filter, one per rule |
| nothing | Route `parentRefs` |

## Steps

1. Read the Ingress and write down five facts: class, host, TLS secret, paths with Services, annotations. `k get ingress shop-ingress -n shop -o yaml`
2. Check `k get crd | grep gateway` and `k get gatewayclass`. Use the class name the task gives, or the one the cluster shows.
3. Write the Gateway (class, listener with port, protocol, hostname and TLS):

```
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shop-gateway
  namespace: shop
spec:
  gatewayClassName: nginx-gw
  listeners:
  - name: https
    protocol: HTTPS
    port: 443
    hostname: shop.example.com
    tls:
      certificateRefs:
      - kind: Secret
        group: ""
        name: shop-tls
```

4. Write the HTTPRoute (parentRefs, hostnames, one rule per path with its rewrite filter):

```
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: shop-route
  namespace: shop
spec:
  parentRefs:
  - name: shop-gateway
  hostnames:
  - shop.example.com
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /watch
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: watch-svc
      port: 80
  - matches:
    - path:
        type: PathPrefix
        value: /wear
    filters:
    - type: URLRewrite
      urlRewrite:
        path:
          type: ReplacePrefixMatch
          replacePrefixMatch: /
    backendRefs:
    - name: wear-svc
      port: 80
```

5. Apply and check: `k apply -f ...`, then `k get gateway,httproute -n shop` and `k describe` both. Look for Accepted and Programmed.
6. Leave the Ingress alone unless the task says delete it. If it does, delete it only after the Gateway works.

> NOTE: `ReplacePrefixMatch: /` keeps the rest of the path (`/watch/x` becomes `/x`). If the task says the app must receive exactly `/`, use `type: ReplaceFullPath` with `replaceFullPath: /`. Read the wording.

> FORGET: The NGINX controller redirects HTTP to HTTPS by default when TLS is set. Gateway API does not. If the task asks for it, add an HTTP listener on port 80 and a Route with a `RequestRedirect` filter.

> FORGET: Do not forget `parentRefs`. Port 443 is not written in the Ingress, but the Gateway needs it spelled out. The TLS Secret must be in the Gateway's namespace.

## Practice questions

1. Which Ingress field has no equivalent and becomes `parentRefs`?
2. Where does the TLS Secret go in Gateway API?
3. The Ingress has two paths and one rewrite annotation. How many `URLRewrite` filters?
4. The Route shows not Accepted. Two likely causes?
5. The app must receive exactly `/` for any `/watch/...` URL. Which rewrite type?

Answers: 1) None. `parentRefs` is new. 2) Gateway listener `tls.certificateRefs`. 3) Two, because filters are per rule. 4) Wrong `parentRefs` name or namespace, or hostnames that do not fit the listener. 5) `ReplaceFullPath` with `replaceFullPath: /`.

@@PART Part 9: Helm :: What Helm is, its components, the main commands, and the release lifecycle (upgrade, rollback, uninstall). The curriculum line is "Use Helm and Kustomize to install cluster components" (Cluster Architecture). Kustomize is not covered yet. Checked against the Helm docs; items marked "my knowledge" are not from them.

# Helm: What It Is and Its Components {domain=Cluster Architecture}

Helm is a tool for managing charts. A chart is a package of pre-configured Kubernetes resources. The Helm README compares it to apt, yum or homebrew, but for Kubernetes.

## Why it exists

Installing a real app means many YAML files (Deployment, Service, ConfigMap, ServiceAccount, Roles...).

| Problem with plain `kubectl apply` | How Helm fixes it |
|---|---|
| Many files to keep together and apply in order | They are bundled into one chart |
| Editing files by hand for every environment | The YAML are templates. You change a few values |
| Kubernetes does not know the files are one app | Helm records each install as a release with a history |
| Upgrade and removal mean touching every file | Upgrade, rollback and uninstall act on the whole release |

## The components

| Component | What it is |
|---|---|
| Helm client (`helm`) | The tool you run. It fills in the templates and talks to the API server. It does not run inside the cluster (Helm 3 and later) |
| Chart | The package: templates plus a description |
| Values | The settings you can change. Defaults are in the chart |
| Repository | A place charts are published and downloaded from |
| Release | One installed copy of a chart in the cluster, with a name you choose |
| Revision | The version number in a release's history |

Artifact Hub is the public search site for charts. Helm does not need it to work.

## The chart folder

| Path | Purpose |
|---|---|
| `Chart.yaml` | Information about the chart. Required |
| `values.yaml` | The default values |
| `templates/` | The YAML templates. Helm combines them with values to make real manifests |
| `templates/NOTES.txt` | Optional notes printed after install |
| `charts/` | Charts this chart depends on |
| `crds/` | Custom Resource Definitions |
| `values.schema.json` | Optional check that the values are valid |

`Chart.yaml` has three required fields: `apiVersion` (`v2` for Helm 3 and later), `name` and `version`.

> FORGET: `version` is the version of the CHART. `appVersion` is the version of the APP inside it. They are unrelated, and `appVersion` is optional and informational only.

## Values and how Helm runs

A template reads a value like `{{ .Values.replicaCount }}`. The default comes from `values.yaml`. You override it when you install, and the template file is never changed.

| Way to override | Example |
|---|---|
| One value on the command line | `--set replicaCount=3` |
| Your own file | `-f my-values.yaml` (can be given several times, the right-most file wins) |

If a value is set twice, `--set` beats `-f`, which beats the chart's `values.yaml` (my knowledge for the full order). Overrides are merged into the defaults, so only the fields you give change.

How a run works: Helm reads the chart, merges your values, fills in the templates, sends the resulting YAML to the API server, and records a release (revision 1).

When you install from a repository, Helm downloads the chart as one `.tgz` into its cache. Nothing appears in your folder. `helm pull CHART --untar` unpacks it so you can read the files.

## Where to install Helm

- Install it on the controlplane only. It is a client tool like `kubectl`, and it uses your kubeconfig.
- The worker nodes do not need it. Helm on the controlplane can still install apps that run on the workers, because the scheduler places the pods.
- In the exam the tools are normally already installed.

Install with the official script (the page covers Helm 4):

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

The docs only name `helm help` as a check. `helm version` is my knowledge. Helm v3 is still supported: use `get-helm-3` for it. The basic commands are the same.

## Practice questions

1. Which file in a chart is required?
2. `version` or `appVersion`: which is the chart's own?
3. Name two ways to override a value.
4. Do you normally edit the template files?
5. Where does the `helm` client run?

Answers: 1) `Chart.yaml`. 2) `version`. 3) `--set` and `-f`. 4) No. You change the values. 5) On your machine (the controlplane), not inside the cluster.

# Helm Commands {domain=Cluster Architecture}

## Repositories and searching

| Task | Command |
|---|---|
| Add a repo | `helm repo add NAME URL` |
| List repos | `helm repo list` |
| Refresh repo info | `helm repo update` |
| Remove a repo | `helm repo remove NAME` |
| Search the repos you added | `helm search repo KEYWORD` |
| Search Artifact Hub | `helm search hub KEYWORD` |
| All versions of a chart | `helm search repo NAME/CHART --versions` (my knowledge) |

## Install

```
helm install RELEASE CHART
helm install RELEASE CHART -n NAMESPACE --create-namespace
helm install RELEASE CHART --set key=value
helm install RELEASE CHART -f my-values.yaml
helm install RELEASE CHART --version 1.2.3
helm install RELEASE CHART --dry-run --debug
```

| Flag | Meaning |
|---|---|
| `-n` | The namespace for the release |
| `--create-namespace` | Creates the namespace if it does not exist |
| `--set` | A value on the command line. Repeat it for more |
| `-f` | A values file |
| `--version` | A chart version (exact or a range). Omitted means the latest |
| `--dry-run` | Simulates the install without changing the cluster |

`CHART` is `REPO/CHART` for a repo chart, or a folder like `./demo`.

## See what is installed

| Task | Command |
|---|---|
| Releases in the current namespace | `helm list` |
| Releases in all namespaces | `helm list -A` |
| Releases in one namespace | `helm list -n NS` |
| Failed or deployed only | `helm list --failed` or `--deployed` |
| Uninstalled releases kept with history | `helm list --uninstalled` |
| Release state and notes | `helm status RELEASE -n NS` |
| Revision history | `helm history RELEASE -n NS` |
| Values the release was installed with | `helm get values RELEASE -n NS` |
| The YAML Helm sent | `helm get manifest RELEASE -n NS` |
| Default values of a chart | `helm show values CHART` |
| Unpack a chart to read it | `helm pull CHART --untar` |
| Print the filled-in YAML, install nothing | `helm template RELEASE CHART` (my knowledge) |

> FORGET: `helm list` shows only the CURRENT namespace. If a release seems missing, use `-A` or `-n NS`.

> FORGET: Do not guess a value's name. Run `helm show values CHART` and read the real key before using `--set`.

## Exam wording

| Task says | Do |
|---|---|
| Add the repo and install chart X as release Y in namespace Z | `repo add`, `repo update`, then `install Y repo/X -n Z --create-namespace` |
| Install with 3 replicas | `--set replicaCount=3` (use the chart's real key) |
| Which releases exist? | `helm list -A` |
| What values did the release use? | `helm get values Y -n Z` |

## Practice questions

1. Which command adds a repository, and which refreshes it?
2. `helm list` shows nothing but you know a release exists. First fix?
3. What is the difference between `helm search repo` and `helm search hub`?

Answers: 1) `helm repo add NAME URL` and `helm repo update`. 2) Add `-A` or `-n NAMESPACE`. 3) `repo` searches repos you added. `hub` searches Artifact Hub.

# Helm Lifecycle: Upgrade, Rollback, Uninstall {domain=Cluster Architecture}

Lifecycle: install, check, upgrade, check, roll back if it breaks, uninstall. Every install, upgrade and rollback creates a new revision (+1). The first revision is always 1.

## A worked example

```
helm install web ./demo -f values.yaml
helm upgrade web ./demo -f values.yaml
helm history web
helm rollback web 1
helm uninstall web
```

After the rollback, `helm history web` shows:

| REVISION | STATUS | DESCRIPTION |
|---|---|---|
| 1 | superseded | Install complete |
| 2 | superseded | Upgrade complete |
| 3 | deployed | Rollback to 1 |

> FORGET: Rollback does NOT go back to the old revision number. It makes a NEW revision that copies the old one. History only grows.

## The stages

| Stage | Command | What happens |
|---|---|---|
| Install | `helm install REL CHART` | Creates the release, revision 1 |
| Check | `helm status REL -n NS` | Shows state, revision, namespace, resources and notes |
| Upgrade | `helm upgrade REL CHART ...` | Changes the existing release (Helm tries the least invasive upgrade) |
| Find revisions | `helm history REL -n NS` | Lists every revision with its status |
| Roll back | `helm rollback REL [REVISION]` | Returns to an earlier revision. No revision (or 0) means the previous one |
| Remove | `helm uninstall REL -n NS` | Deletes the resources AND the history, so the name can be reused |

Release states `helm status` can show: `deployed`, `superseded`, `failed`, `uninstalled`, `uninstalling`, `pending-install`, `pending-upgrade`, `pending-rollback`, `unknown`.

## Useful flags

| Flag | On | Meaning |
|---|---|---|
| `--keep-history` | `uninstall` | Deletes the resources but keeps the record, marked as uninstalled |
| `--revision N` | `status` | Status of an older revision |
| `--wait` | `install`, `upgrade`, `rollback` | Waits until resources are ready |
| `--cleanup-on-fail` | `rollback` | Deletes resources a failed rollback created |
| `--history-max` | `rollback` | Revisions kept per release (default 10) |
| `--install` | `upgrade` | Installs if the release does not exist yet |
| `--version` | `upgrade` | Move to a chart version |

Automatic rollback when an upgrade fails: Helm 4 uses `--rollback-on-failure`, Helm 3 uses `--atomic` (my knowledge for the version difference).

## The trap: upgrade can drop your earlier values

`helm upgrade web ./demo --set a=1` and later `helm upgrade web ./demo --set b=2` can lose `a=1`. An upgrade without `--reuse-values` starts again from the chart defaults plus only what you pass now (my knowledge, the upgrade page does not say what the default is).

- Keep all settings in one file and pass it every time: `-f values.yaml`.
- Or use `--reuse-values`, which keeps the last release's values and merges the new ones on top. `--reset-values` goes back to the chart defaults and wins if both are given.
- Check what a release really used: `helm get values REL -n NS`.

## When an upgrade goes wrong

1. `helm status REL -n NS`: failed or pending?
2. `kubectl get pods -n NS`: crashing or Pending pods?
3. `helm history REL -n NS`: find the last revision that worked.
4. `helm rollback REL N -n NS`: go back to it.
5. `helm get values REL -n NS` and `helm get manifest REL -n NS`: see what was applied.

## Exam wording

| Task says | Do |
|---|---|
| Upgrade release X to chart version 1.2.4 | `helm upgrade X repo/chart --version 1.2.4 -n NS` |
| Roll back to the previous version | `helm rollback X -n NS` |
| Roll back to revision 2 | `helm rollback X 2 -n NS` |
| Which revision is deployed? | `helm history X -n NS`, read the `deployed` row |
| Remove X but keep its history | `helm uninstall X -n NS --keep-history` |

## Practice questions

1. A release is at revision 4 and you run `helm rollback web 2`. What revision is it now?
2. What does `helm rollback web` with no revision do?
3. What does `helm uninstall` remove by default, and what does `--keep-history` change?
4. You upgraded with `--set` twice and the first value vanished. Name two fixes.

Answers: 1) Revision 5. Revision 4 becomes superseded. 2) Goes back to the previous revision. 3) The resources and the history. With `--keep-history` the record stays. 4) Pass a values file every time (`-f`), or use `--reuse-values`.

@@PART Part 10: Kustomize :: The problem Kustomize solves, kustomization.yaml and transformers, patches, overlays, and components (concept only). The curriculum line is "Use Helm and Kustomize to install cluster components" (Cluster Architecture). Checked against the Kubernetes docs and the Kustomize project examples. Items marked "my knowledge" are not from them.

# Kustomize: The Problem and the Idea {domain=Cluster Architecture}

## The problem

One app has to run in several places: dev, staging, production. The YAML is almost the same everywhere. Only a few things differ (replicas, namespace, image tag, limits).

| Option | What goes wrong |
|---|---|
| Copy the YAML for each environment and edit each copy | Copies drift apart. A fix in one is forgotten in the others |
| Turn the YAML into templates (Helm) | The files are no longer plain Kubernetes YAML. You must learn the template language |

## The idea

Kustomize lets you customize raw, template-free YAML files for multiple purposes, leaving the original YAML untouched and usable as is (README).

1. Keep one set of normal YAML files. Nobody edits them per environment.
2. In a separate small file, describe only the differences.
3. Kustomize reads the plain YAML, applies your changes and outputs the edited YAML. The originals stay clean.

The README's comparison: like `make` (what it does is declared in a file) and like `sed` (it emits edited text).

## Base and overlay

| Word | Meaning |
|---|---|
| Base | The common plain YAML plus a `kustomization.yaml` that lists it |
| Overlay | Another `kustomization.yaml` that points to the base and adds the changes for one environment |

The file is always named `kustomization.yaml`.

## It is built into kubectl

Since kubectl 1.14 you do not need to install anything.

```
kubectl kustomize DIRECTORY/
kubectl apply -k DIRECTORY/
```

- `kubectl kustomize DIR/` only SHOWS the final YAML. Nothing is applied.
- `kubectl apply -k DIR/` builds AND applies in one step. You do not need a separate build first.
- `kubectl version --client` shows the Kustomize version built into your kubectl.

## Build, check, then apply

> NOTE: To check the output before applying, run `kustomize build <directory>/`. It prints the final YAML and applies nothing. With kubectl only, `kubectl kustomize <directory>/` does the same. Then apply with `kubectl apply -k <directory>/`.

- `kustomize build` needs the separate `kustomize` program. The standalone form of applying is `kustomize build DIR/ | kubectl apply -f -` (shown in the README).
- To see what would change in a live cluster: `kubectl diff -k DIR/`. `get -k`, `describe -k` and `delete -k` also work.

> FORGET: `-k` takes a DIRECTORY that holds `kustomization.yaml`, not the file itself.

## Kustomize versus Helm

| | Helm | Kustomize |
|---|---|---|
| Approach | Templates plus values | Plain YAML plus patches |
| Original files | Templates, not valid YAML on their own | Normal valid YAML, untouched |
| Tracks installs, upgrade, rollback | Yes (releases and revisions) | No release tracking (my knowledge) |
| Separate tool needed | Yes | No, it is in kubectl |

## Practice questions

1. What is the main idea of Kustomize in one sentence?
2. What is the difference between a base and an overlay?
3. Which command shows the result without applying it?
4. Do you need to run a build before `kubectl apply -k`?

Answers: 1) Keep plain YAML and describe only the changes per environment in a separate file. 2) The base is the common YAML. An overlay points to the base and adds the changes for one environment. 3) `kubectl kustomize DIR/` or `kustomize build DIR/`. 4) No, `apply -k` builds and applies.

# kustomization.yaml and Transformers {domain=Cluster Architecture}

A transformer is a step that changes your plain YAML on the way out. You declare it as a field in `kustomization.yaml`. Your original files are never touched. (The Kubernetes page calls these "fields". The word "transformer" comes from the Kustomize project, my knowledge.)

## The transformers

| Kind | Field | What it changes |
|---|---|---|
| Common | `namespace` | Puts every resource in this namespace |
| Common | `namePrefix` and `nameSuffix` | Adds text to the front or end of every name |
| Common | `labels` | Adds labels to every resource (not to selectors unless `includeSelectors: true`) |
| Common | `commonLabels` | Adds labels to every resource AND to selectors |
| Common | `commonAnnotations` | Adds annotations to every resource |
| Image | `images` | Changes an image's name and or tag |
| Replicas | `replicas` | Sets the replica count of a named workload |
| Patch | `patches` | Changes any field (next chapter) |
| Generators | `configMapGenerator`, `secretGenerator` | Make a ConfigMap or Secret from files or literals |

> FORGET: `commonLabels` also changes selectors. A selector cannot be changed on a live Deployment (my knowledge), so changing it later can fail. `labels` leaves selectors alone.

## One example with all the simple transformers

`deployment.yaml` is a plain Deployment named `my-nginx` with `replicas: 2` and `image: nginx`.

```
resources:
- deployment.yaml
namespace: dev
namePrefix: dev-
nameSuffix: "-001"
labels:
- pairs:
    env: dev
commonAnnotations:
  owner: team-a
images:
- name: nginx
  newName: my.image.registry/nginx
  newTag: "1.4.0"
replicas:
- name: my-nginx
  count: 3
```

`kubectl kustomize ./` gives the same Deployment with:

| Part | Before | After |
|---|---|---|
| Name | `my-nginx` | `dev-my-nginx-001` |
| Namespace | none | `dev` |
| Replicas | 2 | 3 |
| Image | `nginx` | `my.image.registry/nginx:1.4.0` |
| Label | none | `env: dev` |
| Annotation | none | `owner: team-a` |

## Images and replicas

- `images`: `name` is the image as it appears in the YAML. `newName` is the replacement name (optional). `newTag` is the new tag. Quote the tag (`"1.4.0"`).
- The standalone tool can write the entry for you: `kustomize edit set image busybox=alpine:3.6`. With only kubectl, edit the file by hand.
- `replicas`: `name` is the workload's name, `count` is the number. Use the name from the base file, not the prefixed one (my knowledge).

## Practice questions

1. What does a transformer do, and does it edit your original files?
2. Which field sends every resource to one namespace?
3. How do you change an image tag without a patch?
4. What is the difference between `labels` and `commonLabels`?
5. You want 5 replicas of `my-nginx`. Which field?

Answers: 1) Changes the YAML on the way out. No, the originals are untouched. 2) `namespace`. 3) `images` with `name` and `newTag`. 4) `labels` leaves selectors alone. `commonLabels` adds them to selectors too. 5) `replicas` with `name: my-nginx` and `count: 5`.

# Kustomize Patches {domain=Cluster Architecture}

A patch changes any field of any resource. Use it when no ready-made transformer fits (a memory limit, an env var, a port).

## Two kinds

| Kind | What you write | Good for |
|---|---|---|
| Strategic merge | A small piece of normal YAML repeating only what you change | Everyday changes. Easiest to read |
| JSON 6902 | A list of operations: `op`, `path`, `value` | Precise changes in a list, or fields strategic merge cannot reach |

Both go in the `patches:` field. A patch can be a file or an inline string. Patches are applied in the order listed. Small patches that do one thing each are recommended.

## Strategic merge patch

Patch files:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
spec:
  replicas: 3
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-nginx
spec:
  template:
    spec:
      containers:
      - name: my-nginx
        resources:
          limits:
            memory: 512Mi
```

```
resources:
- deployment.yaml
patches:
  - path: increase_replicas.yaml
  - path: set_memory.yaml
```

- Kustomize finds the target using `group`, `version`, `kind` and `name` written in the patch file itself.
- Only the fields you write are merged. The rest is kept.
- Inside `containers`, the `name` tells Kustomize which container you mean. Always include it.

## JSON 6902 patch

```
- op: replace
  path: /spec/replicas
  value: 3
```

```
resources:
- deployment.yaml
patches:
- target:
    group: apps
    version: v1
    kind: Deployment
    name: my-nginx
  path: patch.yaml
```

| Part | Meaning |
|---|---|
| `op` | The action. The Kustomize examples use `replace` and `add`. `remove` is in the JSON patch standard (my knowledge) |
| `path` | Where in the object, with `/` between levels |
| `value` | The new value (not needed for `remove`) |

Lists are reached by position, counted from 0. For example `/spec/template/spec/containers/0/image` is the first container's image.

> FORGET: A JSON patch needs the `target:` block. Strategic merge finds its target from the patch file.

> FORGET: List positions start at 0. Reordering a list in the base can silently break a JSON patch path.

## Choosing the target

`target` can use `group`, `version`, `kind`, `name` (can be a regex like `foo.*`), `namespace`, `labelSelector` and `annotationSelector`. Several fields make the target more specific. One patch can then change many resources.

## Inline patch

The docs say `patches` may be an inline string. The usual form uses a `patch:` field (my knowledge of the exact name):

```
patches:
- target:
    kind: Deployment
    name: my-nginx
  patch: |-
    - op: replace
      path: /spec/replicas
      value: 3
```

## Which to use

| Situation | Use |
|---|---|
| Change a value, add a limit or an env var | Strategic merge |
| Insert at an exact place in a list, or remove a field | JSON 6902 |
| Image tag, replicas, namespace, prefix | A transformer field, not a patch |

## Practice questions

1. Name the two kinds of patch.
2. How does a strategic merge patch know which resource to change?
3. Which kind needs a `target`?
4. Why include a container `name` in a strategic merge patch?

Answers: 1) Strategic merge and JSON 6902. 2) By `group`, `version`, `kind` and `name` in the patch file. 3) JSON 6902. 4) It tells Kustomize which container in the list to change.

# Kustomize Overlays {domain=Cluster Architecture}

An overlay is a folder with its own `kustomization.yaml` that points to a base and adds the changes for one environment. The base knows nothing about its overlays. One base can be used by many overlays.

## Layout

```
someApp/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── memory.yaml
```

## Step by step

Step 1: the base.

```
resources:
- deployment.yaml
- service.yaml
```

The base works alone: `kubectl apply -k base/`.

Step 2: the dev overlay (`overlays/dev/kustomization.yaml`).

```
resources:
- ../../base
namespace: dev
namePrefix: dev-
replicas:
- name: my-nginx
  count: 1
```

Step 3: the prod overlay (`overlays/prod/kustomization.yaml`), with `memory.yaml` as a strategic merge patch that sets a 512Mi memory limit.

```
resources:
- ../../base
namespace: prod
namePrefix: prod-
replicas:
- name: my-nginx
  count: 5
images:
- name: nginx
  newTag: "1.27"
patches:
- path: memory.yaml
```

`../../base` is a relative path from the overlay's folder to the base. Use `resources:` for it. The older `bases:` field is listed in the docs, but the docs example uses `resources:` (my knowledge that `bases` is the older style).

Step 4: preview each overlay. Nothing is applied.

```
kustomize build overlays/dev/
kustomize build overlays/prod/
```

Step 5: create the namespaces. `namespace:` in a kustomization only sets it on resources. It does not create it (my knowledge).

```
kubectl create namespace dev
kubectl create namespace prod
```

Step 6: apply.

```
kubectl apply -k overlays/dev/
kubectl apply -k overlays/prod/
```

Both can run side by side because the prefix and the namespace keep them apart.

Step 7: check, and look before changing.

```
kubectl get -k overlays/prod/
kubectl diff -k overlays/prod/
```

## Mistakes to avoid

> FORGET: `kubectl apply -k` points to the OVERLAY folder (for example `overlays/prod/`), not to `base/`, if you want the environment changes.

> FORGET: A wrong relative path (`../base` instead of `../../base`) gives a not-found error. Count the folders up from the overlay.

> FORGET: Overlays change the OUTPUT only. Never edit the base for one environment. Change that environment's overlay.

> FORGET: In a patch or in `replicas`, use the name from the base (`my-nginx`), not the prefixed name (my knowledge).

## Practice questions

1. What does `resources: - ../../base` do in an overlay?
2. Does the base need to know which overlays use it?
3. Which command previews prod without applying it?
4. Does `namespace: prod` create the namespace?
5. How do you see what would change before applying?

Answers: 1) Pulls in everything from the base so the overlay can modify it. 2) No. 3) `kustomize build overlays/prod/` or `kubectl kustomize overlays/prod/`. 4) No, create it first. 5) `kubectl diff -k overlays/prod/`.

# Kustomize Components (Concept Only) {domain=Cluster Architecture}

Components are an advanced feature. For the exam, base, overlays, transformers and patches matter more (my judgement, not from the curriculum). Know the idea only.

## The problem and the idea

With overlays only, environments that share the same optional features copy the same patches into each overlay. With N features and M environments this does not scale (Kustomize project example).

A component is one optional feature packaged ONCE (patches, generators). An overlay lists the components it wants.

| Piece | What it is |
|---|---|
| Base | The common YAML (the app) |
| Component | One reusable optional feature (a switch you plug in) |
| Overlay | An environment: the base plus a chosen set of components |

## What it looks like

A component folder has a `kustomization.yaml` with a different header:

```
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
- path: memory.yaml
```

An overlay plugs it in with the `components:` field:

```
resources:
- ../../base
components:
- ../../components/high-memory
- ../../components/debug-logging
```

- Turn a feature off by removing or commenting out its line.
- A component goes under `components:`, not `resources:` (my knowledge).
- Paths are relative to the overlay's folder.
- The example needs Kustomize v3.7.0 or newer. The `v1alpha1` in the header means the API was alpha in that example.

## Practice questions

1. What problem do components solve?
2. Which `kind` does a component use?
3. Which field in an overlay plugs components in?

Answers: 1) The same optional features being copied as patches into many overlays. 2) `Component`. 3) `components:`.

@@PART Part 11: JSONPath :: Pulling one field out of kubectl output. Checked against the Kubernetes JSONPath page. Items marked "my knowledge" are not from it.

# JSONPath in kubectl {domain=Troubleshooting}

JSONPath is a way to point at one piece inside a JSON document, like a file path points at a file. `kubectl get ... -o json` prints a big JSON object. JSONPath lets you print only the part you want.

## Method

1. Run `kubectl get ... -o json` and read the structure. You cannot write a path for a shape you have not seen.
2. Write the path inside `{ }` and put the whole thing in single quotes.
3. Add `{"\n"}` or `range`/`end` if you need one item per line.

```
kubectl get pods -o jsonpath='{.items[0].metadata.name}'
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'
kubectl get pod web -o jsonpath='{.status.podIP}'
```

## The pieces

| Piece | Meaning | Example |
|---|---|---|
| `.name` | go into a field | `{.kind}` |
| `[0]` | one list item (starts at 0) | `{.users[0].name}` |
| `[*]` | all items in a list | `{.items[*].metadata.name}` |
| `..name` | find `name` anywhere below | `{..name}` |
| `[?(@.name=="e2e")]` | filter. `@` is the current item | `{.users[?(@.name=="e2e")].user.password}` |
| `[0:2]` | slice, start to end | first two items |
| `\.` | escape a dot inside a key | `{.metadata.labels.kubernetes\.io/hostname}` |

`$` at the start is optional in kubectl, because the path always starts at the top object.

## One item per line

```
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.startTime}{"\n"}{end}'
```

- `range` starts the loop and `end` closes it. Both are needed.
- `{"\t"}` is a tab and `{"\n"}` is a new line. Quote text with double quotes inside the template.
- Without them, results print on one line separated by spaces.

## Traps

> FORGET: A list command (`kubectl get pods`) has `.items`. A single object (`kubectl get pod web`) does NOT. Use `{.metadata.name}` for one pod.

> WARNING: Forgetting the `{ }` or the single quotes. The shell then changes the text before kubectl sees it.

> NOTE: JSONPath regular expressions are not supported. Use `jq` for that.

> NOTE: On Windows use double quotes around the template and single quotes inside it. Not needed on the exam (Linux).

> TIP: My knowledge, not from that page: `--sort-by=.metadata.name` and `-o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[0].image` use the same path style. Verify them on your cluster.

## Practice questions

1. Print all node names on one line.
2. Print the image of the first container of pod `web`.
3. Print each pod name on its own line.
4. Why does `.items[0].metadata.name` fail on `kubectl get pod web -o jsonpath=...`?

Answers: 1) `kubectl get nodes -o jsonpath='{.items[*].metadata.name}'`. 2) `kubectl get pod web -o jsonpath='{.spec.containers[0].image}'`. 3) `kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'`. 4) A single pod is not a list, so there is no `.items`. Use `{.metadata.name}`.

@@PART Revision Aids :: Things I forget the most, and the change log of this document.

# Red Flags: Things I Forget {domain=All topics}

These are the questions and commands I asked again and again. Read this chapter the night before the exam. Counts are my honest estimates from our chat.

@@REDTABLE
| # | Topic | Seen | Solution | How to remember |
|---|---|---|---|---|
| 1 | Node labels | x3 | `k get node node01 --show-labels` | The word is --show-labels, node name in the middle |
| 2 | Selector with many labels | x3 | `k get pods -l env=prod,bu=finance,tier=frontend` | Comma, NO spaces. A space ends the selector |
| 3 | Selector with no value | x2 | `--selector=env=dev` | `-l env` only checks that the key exists |
| 4 | Static pod path | x4 | `grep staticPodPath /var/lib/kubelet/config.yaml` | Never assume /etc/kubernetes/manifests |
| 5 | Edit or delete a static pod | x4 | Edit or `rm` the FILE on that node | kubectl cannot change it. SSH to the node |
| 6 | Create a DaemonSet | x3 | Generate a Deployment, change kind, delete replicas | `kubectl create daemonset` does not exist |
| 7 | Node affinity in a Deployment | x4 | Put it under `spec.template.spec` | Affinity belongs to the POD template |
| 8 | Operator Exists | x2 | Delete the `values:` section | Exists has no values |
| 9 | Change env, args, envFrom or resources of a running bare pod | x5 | `k replace --force -f pod.yaml` (or the saved /tmp file) | apply gives Forbidden. Only the image is editable live |
| 10 | Expose a pod as a service | x2 | `k expose pod p --port=80 --name=s` or `k run --port --expose` | expose copies the pod labels |
| 11 | Generated YAML does nothing | x2 | `> file.yaml` then `k apply -f file.yaml` | dry-run only prints |
| 12 | Which pod is in which namespace | x2 | `k get pods -A` | -A = all namespaces |
| 13 | explain and api-resources | x3 | `k explain pod.spec --recursive` | explain = fields, api-resources = kinds |
| 14 | Taint format | x2 | `key=value:effect`. Remove with `-` | Control-plane taint has NO value |
| 15 | Logs of one container in a multi-container pod | x1 | `k logs POD -c CONTAINER` | -c for the container. Names: `k describe pod POD` |
| 16 | Container name in `set image` | x2 | `k describe deploy X`, then `k set image deploy/X CONTAINER=IMG` | The name comes from THIS deployment, not another file |
| 17 | Args versus command in `k run` | x2 | Args: `k run P --image=I -- ARG`. Command: add `--command` | Only `--command` differs |
| 18 | Which name goes where in env | x3 | env var name, then object name, then key | First name is for the app, second is for Kubernetes |
| 19 | YAML indentation and list dashes | x3 | `k apply -f f.yaml --dry-run=client` before every apply | One space after a dash. Never two items on one line |
| 20 | Secret values in YAML | x1 | `k create secret generic S --from-literal=K=V` | data needs base64, stringData is plain, the command is easiest |
| 21 | Which pod has an init container | x2 | `k get pods -o custom-columns=POD:.metadata.name,INIT:.spec.initContainers[*].name` | Init wait time = ADD the sleeps |
| 22 | HPA shows unknown | x1 | Add `resources.requests.cpu` to the Deployment, check Metrics Server | HPA percent is percent of the request |
| 23 | Empty node and mark unschedulable | x1 | `k drain NODE --ignore-daemonsets` | Drain already cordons. Drain = empty + unschedulable |
| 24 | etcd restore: what to edit | x1 | Edit `hostPath` of `etcd-data` under volumes in etcd.yaml | Only the host folder changes, not --data-dir |
| 25 | `--etcd-cafile` points at the wrong CA | x2 | `--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt` | Anything etcd uses the ETCD CA, not ca.crt |
| 26 | CSR YAML field name | x1 | `request:` (base64, one line), not `requests` | Read the apply error: it names the bad field |
| 27 | `--kubeconfig=F use-context X` | x1 | It edits only file F. Use `export KUBECONFIG=F` to really switch | Flag = that file only, variable = for the shell |
| 28 | Make a kubeconfig the default | x1 | `echo 'export KUBECONFIG=/path' >> ~/.bashrc`, `source ~/.bashrc`, `echo $KUBECONFIG` | Append, source, check. Use `>>` never `>` |
| 29 | Counting objects | x1 | `k get clusterroles --no-headers`, then pipe to `wc -l` | No `--no-headers` = one too many. `-A` for namespaced |
| 30 | RBAC YAML dashes | x1 | `subjects:` has a dash, `roleRef:` has NO dash | subjects = list, roleRef = one item |
| 31 | Reply traffic in NetworkPolicy | x2 | No egress rule needed for replies | Egress is for connections the pod STARTS |
| 32 | NetworkPolicy AND versus OR | x1 | One dash = AND, two dashes = OR | Check with `k describe netpol` |
| 33 | NetworkPolicy egress to two pods | x1 | One egress item per destination, ports per item, plus own DNS item (53 TCP and UDP) | Shared `ports` apply to every `to` in the item |
| 34 | CRD name | x1 | `metadata.name` is `plural.group` | `k get crd` shows what exists |
| 35 | Where volumes and volumeMounts go | x1 | `volumes:` under pod spec, `volumeMounts:` inside the container | Names must match. Define at pod level, mount in the container |
| 36 | PVC with no class, PV with no class | x1 | `storageClassName: ""` on the PVC | Missing field = default class. Empty string = no class |
| 37 | `claimName` in the pod | x1 | The PVC name, not the PV name | Pod to PVC to PV |
| 38 | PVC Pending on WaitForFirstConsumer | x1 | Create the pod. It is not a fault | Binding waits for the first pod |
| 39 | StorageClass YAML layout | x1 | `provisioner`, `reclaimPolicy` are top-level. No `spec:` | SC has no spec block |
| 40 | Change the default StorageClass | x1 | `k patch` old to `"false"`, then new to `"true"` | Off, on, check with `k get sc` |
| 41 | Service IP range | x2 | `grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml` | API server flag. Not the pod range, not the node range |
| 42 | Interface for node-to-node traffic | x1 | INTERNAL-IP from `k get nodes -o wide`, then find that IP in `ip a` | Match the IP, do not guess from the name |
| 43 | Service name from another namespace | x1 | `web-svc.<namespace>` | Short name works only in the same namespace |
| 44 | Ingress does nothing | x1 | Check controller pods and `ingressClassName` | Ingress is only data. The controller does the work |
| 45 | App 404 through Ingress | x1 | `nginx.ingress.kubernetes.io/rewrite-target: /` | The app has no /watch page |
| 46 | HTTPRoute attaches to nothing | x1 | Add `parentRefs` with the Gateway name | Route needs a parent. Same namespace unless allowedRoutes |
| 47 | Gateway API weights | x1 | Proportion, default 1. `weight: 0` means no traffic | 3 and 1 gives 75 and 25 |
| 48 | TLS when moving Ingress to Gateway API | x1 | Secret goes on the Gateway listener. Write `port: 443` | TLS moves from Ingress to Gateway |
| 49 | Namespace in generated YAML | x1 | `-n` may not write `namespace:` into the file. Check with cat, add it or apply with `-n` | Do both (my knowledge) |
| 50 | Helm list shows nothing | x1 | `helm list -A` or `helm list -n NS` | It shows the current namespace only |
| 51 | Value name for `--set` | x1 | `helm show values CHART` first | Read the real key. Never guess it |
| 52 | Helm rollback revision number | x1 | Rollback makes a NEW revision that copies the old one | History only grows |
| 53 | Helm upgrade loses old `--set` values | x1 | Pass `-f values.yaml` every time, or `--reuse-values` | Keep all settings in one file (my knowledge) |
| 54 | Install into a new namespace | x1 | `-n NS --create-namespace` | The namespace must exist or be created |
| 55 | `-k` target | x1 | Point `-k` at the FOLDER that holds `kustomization.yaml` | `kubectl apply -k overlays/prod/` |
| 56 | Check before applying | x1 | `kustomize build DIR/` or `kubectl kustomize DIR/`, then `kubectl diff -k DIR/` | Build shows, apply applies. No separate build needed before `apply -k` |
| 57 | Kustomize JSON patch | x1 | The `target:` block is mandatory | Strategic merge finds its target from the patch file |
| 58 | `namespace:` in kustomization | x1 | It does not create the namespace. `k create ns` first | Sets it on resources only (my knowledge) |
| 59 | `labels` versus `commonLabels` | x1 | `commonLabels` also changes selectors. `labels` does not | Live Deployment selectors cannot change (my knowledge) |
| 60 | JSONPath template | x1 | `-o jsonpath='{.items[0].metadata.name}'` with braces and single quotes | Read `-o json` first, then write the path |
| 61 | One item per line | x1 | `{range .items[*]}{.metadata.name}{"\n"}{end}` | range ... end, newline in double quotes |
| 62 | `.items` on a single object | x1 | Single object has no `.items`: use `{.metadata.name}` | List has items, one thing does not |

> FORGET: Be honest. Most of these are "I know the idea but did not memorise the exact word". Type each command 3 times in a lab, not read it. Reading will not fix this.

# Update Log

- 2026-10-05: First version. Chapters created: setup, imperative commands, pods and nodes, ReplicaSets, create vs apply, services, docs search, mistakes.
- 2026-10-07: Major update. Added Exam Blueprint (domain weights verified 2026-10-06). Split into Part 1 (Core Concepts) and Part 2 (Scheduling). Added practice questions, explain and api-resources, namespaces. Scheduling: manual scheduling and Binding, labels and selectors, taints and tolerations, node selector and affinity (REVISE AGAIN), requests/limits and LimitRange, changing running pods, DaemonSets, static pods (REVISE AGAIN), multiple schedulers, admission controllers (concept only). Added Red Flags chapter.
- 2026-10-07 (later): Added Part 3 Logging and Monitoring: kubectl top (flags, Metrics API error) and kubectl logs (flags, multi-container -c, crash debug order). Red Flags item 15.
- 2026-10-08: Added Part 4 Application Lifecycle Management: rolling updates and rollbacks, commands and args (`--` vs `--command`), ConfigMaps and Secrets (REVISE AGAIN, one 5-step method), multi-container pods and init containers, autoscaling (HPA needs CPU requests; VPA modes verified against the VPA repository, Auto deprecated). Corrected the admission controller note (plug-in flags are not in the curriculum). Red Flags now 22 items.
- 2026-10-11: Added Part 5 Cluster Maintenance: OS upgrades (cordon, drain, uncordon, drain errors), cluster upgrade process (concepts only, no commands, docs link), backup and restore of etcd (verified against the Kubernetes docs source). Red Flags now 24 items.
- 2026-10-24: Added Part 6 Security: TLS basics and TLS in Kubernetes (with the etcd CA lab), Certificates API (CSR), KubeConfig (REVISE AGAIN, switching routine and making a file the default), Authorization and RBAC, ClusterRoles (cheat table, counting, storage-admin lab), ServiceAccounts, image security, security contexts, Network Policies (reply traffic, AND/OR, egress to two pods), CRDs with short context on controllers and operators. Trimmed chat extras. Red Flags now 34 items.
- 2026-10-26: Added Part 7 Storage: Volumes (emptyDir, hostPath, subPath), PersistentVolumes and Claims (binding rules, access modes, reclaim policy, the class trap), StorageClasses and dynamic provisioning (default class, WaitForFirstConsumer), CSI as a short concept box, and a StatefulSets primer with YAML (context only). Red Flags now 40 items.
- 2026-11-01: Added Part 8 Networking: ip commands and network namespaces (concept), DNS and CoreDNS, CNI with pod network and IPAM, Service networking (kube-proxy, service range, troubleshooting), Ingress (controller, pathType, TLS, rewrite-target), Gateway API (four kinds, routing, weights, redirect, rewrite, TLS) and a worked Ingress to Gateway API migration. Ingress and Gateway API checked against the docs source. DNS, CNI and ip chapters were rebuilt from my saved summary because the original lesson text was lost. Red Flags now 49 items.
- 2026-11-02: Added Part 9 Helm: what Helm is and its components, the main commands, and lifecycle management (upgrade, rollback, uninstall, the values trap). Kustomize was not covered yet. The kubeadm lab setup is deliberately not included. Red Flags now 54 items.
- 2026-11-03: Added Part 10 Kustomize: problem and idea (with the build-before-apply note), kustomization.yaml and transformers, patches, overlays step by step, components as a short concept chapter. Red Flags now 59 items.
- 2026-11-03: Added Part 11 JSONPath: what it is, the pieces, range/end, traps (no .items on one object, no regex). Red Flags now 62 items.
