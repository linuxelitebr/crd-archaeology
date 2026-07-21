# CRD Archaeology: How to Discover Hidden Operator Configuration

This repository accompanies the article:

**“[You Can Configure Almost Any Kubernetes Operator If You Can Read Its CRD](https://linuxelite.com.br/blog/configure-kubernetes-operators-by-reading-their-crd/)”**

The goal is not to teach a specific product.

The goal is to teach a **repeatable method** for discovering how any Kubernetes Operator can be configured, debugged, and safely modified through its Custom Resource Definition (CRD).

---

## Why this exists

Most Kubernetes troubleshooting guides stop at:

* `kubectl logs`
* `kubectl describe`
* checking Pods, Deployments, and Services

That works for ordinary workloads.

It often fails for **Operators**.

Operators generate Deployments, StatefulSets, Services, Secrets, and ConfigMaps from a **Custom Resource (CR)**. Editing those generated resources directly is usually temporary, because the Operator will reconcile them back to its desired state.

The CRD is the public contract of that desired state.

Learning to read it is one of the most powerful platform-engineering skills I know.

---

# The mindset shift

Stop asking:

> “Which Deployment should I edit?”

Start asking:

> “Which field in the CRD is the Operator willing to reconcile?”

That single question changes everything.

---

# The incident that motivated this guide

A real Ansible Automation Platform (AAP) environment was failing with:

* **Controller service unavailable (HTTP 401)**
* websocket **403**
* JWT validation errors

The logs showed:

```text
Failed to connect to http://aap/api/gateway/v1/jwt_key/
HTTPConnectionPool(host='proxyexterno.corp', port=8080)
```

The application was trying to reach an **internal cluster service** through an **external corporate proxy**.

The fix was eventually applied through the `AutomationController` custom resource, not through the OpenShift cluster proxy.

The important part was not the product.

The important part was the **excavation process**.

---

# The CRD excavation workflow

Think of this as archaeology.

You start with a symptom and gradually uncover the hidden structure beneath it.

## Layer 1: The symptom

Example:

```text
UI returns 401
Websocket returns 403
```

Do not stop here.

UIs are usually the least useful source of truth.

---

## Layer 2: The first meaningful log

Look for a log that reveals a **decision**.

Example:

```text
requests.get('http://aap/api/gateway/v1/jwt_key/')
→ using proxyexterno:8080
→ ProxyError
```

This tells us:

* the destination
* the protocol
* the dependency
* the mechanism that failed

That is enough to form a hypothesis.

---

# Step 1: Identify the owning CRD

Find the custom resource type:

```bash
oc api-resources | grep -i aap
```

Typical output:

```text
aaps                     aap.ansible.com/v1alpha1
automationcontrollers    automationcontroller.ansible.com/v1beta1
```

Now identify the actual instance:

```bash
oc get aap -A
oc get automationcontroller -A
```

This tells you **which CR is generating the workload**.

---

# Step 2: Ask the schema, not the documentation

The documentation may be incomplete.

The CRD schema is authoritative.

## Start broad

```bash
oc explain aap.spec
```

Then go recursive:

```bash
oc explain aap.spec --recursive | less
```

Inside `less`, search interactively:

```text
/env
/proxy
/extra
/web
/task
```

This is often faster than searching vendor documentation.

---

# Step 3: Follow the ownership chain

A common pattern is:

```text
AAP CR
  └── AutomationController CR
        └── Deployment
              └── Pod
```

The pod is generated from the Deployment.

The Deployment is generated from the `AutomationController`.

Therefore, the **real configuration surface** is the `AutomationController` CRD.

---

# Step 4: Find the field that sounds impossible

In our case, we discovered:

```bash
oc explain automationcontroller.spec.web_extra_env
```

Output:

```text
FIELD: web_extra_env <string>
```

This is where many engineers stop.

They expect a YAML list and become confused by `<string>`.

This is the moment where CRD reading becomes a superpower.

---

# Interpreting weird schema types

## If a field is `<string>`

Do not assume it is a simple scalar.

Many Operators accept **serialized YAML** inside a string block.

Example:

```yaml
web_extra_env: |
  - name: NO_PROXY
    value: localhost,127.0.0.1
```

The `|` creates a multi-line string that the Operator later parses into environment variables.

This pattern appears in several Operators, not just AAP.

---

# Step 5: Validate your interpretation

Never trust a patch until you verify that the Operator accepted it.

## Edit the CR

```bash
oc edit automationcontroller aap-controller -n aap
```

## Save and reopen

```bash
oc get automationcontroller aap-controller -n aap -o yaml
```

If the field remains present, the schema accepted it.

If it disappears, the Operator likely rejected or normalized it.

---

# Step 6: Watch reconciliation happen

The Operator should recreate only the managed pods.

```bash
oc get pods -n aap -w
```

This is the safest possible outcome:

* no cluster-wide rollout
* no control-plane changes
* only application-level reconciliation

---

# Step 7: Validate from inside the runtime

This is the most important part.

Do not validate from your laptop.

Validate from the same runtime the application uses.

## Generic connectivity

```bash
oc rsh -n aap deployment/aap-controller-web \\
  curl -s -o /dev/null -w '%{http_code}\\n' \\
  http://aap/api/gateway/v1/jwt_key/
```

## Runtime-equivalent validation

Because the application used Python `requests`, we tested with Python:

```bash
oc rsh -n aap deployment/aap-controller-web \\
  python3 -c "import requests; print(requests.get('http://aap/api/gateway/v1/jwt_key/', timeout=5).status_code)"
```

Result:

```text
200
```

That proved that:

* DNS worked
* the Service was reachable
* the Gateway responded
* `requests` respected `NO_PROXY`
* the proxy was bypassed correctly

---

# The Operator archeology checklist

I keep this as a mental runbook.

## 1. Symptom

What is failing?

## 2. Component

Which pod emits the failure?

## 3. Decision log

What did the application try to do?

## 4. Hypothesis

What specific mechanism could explain that behavior?

## 5. Owning CR

Which custom resource generates this workload?

## 6. Schema excavation

```bash
oc explain <resource>.spec --recursive
```

## 7. Candidate field

Find the field that can express the desired change.

## 8. Patch the CR

Never patch generated resources first.

## 9. Observe reconciliation

Watch pods restart.

## 10. Validate in-runtime

Use the same client library the application uses.

---

# A practical excavation session

Here is the exact sequence from the AAP incident.

## Discover the schema

```bash
oc explain automationcontroller.spec.web_extra_env
oc explain automationcontroller.spec.task_extra_env
```

## Apply explicit proxy configuration

```yaml
web_extra_env: |
  - name: HTTP_PROXY
    value: http://proxyexterno:8080
  - name: HTTPS_PROXY
    value: http://proxyexterno:8080
  - name: NO_PROXY
    value: localhost,127.0.0.1,aap,.svc,.cluster.local,kubernetes.default.svc
```

## Verify inside the pod

```bash
python3 -c "import requests; print(requests.get('http://aap/api/gateway/v1/jwt_key/', timeout=5).status_code)"
```

## Expected output

```text
200
```

That single number was the proof that the outage was resolved.

---

# Patterns that usually indicate CRD-level configuration

If you see any of these, stop editing Deployments and inspect the CRD:

* `*-operator`
* `reconcile`
* `owned by`
* `managedFields`
* `generated deployment`
* `controller-runtime`
* `custom resource`
* resources disappearing after manual edits

These are strong signals that the Operator is the true source of state.

---

# The three commands I use on every Operator

## Discover resources

```bash
oc api-resources
```

## Discover schema

```bash
oc explain <resource>.spec --recursive
```

## Discover the live desired state

```bash
oc get <resource> <name> -o yaml
```

Those three commands have solved an absurd number of “undocumented” production issues for me.

---

# The liberating realization

At some point during this incident, I realized something that changed how I troubleshoot Kubernetes:

> The CRD is not documentation.
>
> It is the Operator’s API.

Documentation can be outdated.

Blog posts can be wrong.

Generated Deployments can be overwritten.

But the CRD schema tells you exactly what the reconciler is willing to accept.

Once you learn to excavate that schema systematically, many Operator problems stop being mysterious and become ordinary engineering problems with discoverable answers.

That is the skill this repository is trying to teach.

---

## Related article

Read the full incident write-up:

**You Can Configure Almost Any Kubernetes Operator If You Can Read Its CRD**

---

If this method helps you solve an Operator issue that documentation did not explain, open an issue in this repository. I collect real-world CRD excavation stories because they tend to teach more than happy-path examples ever will.
