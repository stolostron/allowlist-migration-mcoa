---
name: migrate-observability-allowlist
description: Convert an MCO custom allowlist YAML, metric list, selectors, or explicit recording rules into ScrapeConfig and PrometheusRule manifests for multicluster-observability-addon.
---

# Convert observability metrics

Generate addon configuration manifests directly using file tools. **Do not execute
commands or scripts**, including migration tools, validators, or cluster commands.
Return commands for the user to run; never apply resources or change a cluster.

## 1. Normalize the input

**Primary input: custom allowlist YAML**, supplied as a file or pasted text:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: observability-metrics-custom-allowlist
  namespace: open-cluster-management-observability
data:
  metrics_list.yaml: |
    names:
      - up
    matches:
      - __name__="container_memory_cache",container!=""
    recording_rules:
      - record: container_memory_rss:sum
        expr: sum(container_memory_rss) by (container, namespace)
```

Parse the ConfigMap, then its `data["metrics_list.yaml"]` string as YAML; use another
data key if requested. Also accept the inner allowlist YAML without a ConfigMap.
`names` and `matches` are string lists; `recording_rules` contains nonempty string
`record`/`expr` pairs. Optional `renames` is a map of nonempty source metric names
to nonempty destination metric names. Missing lists are empty; reject malformed
input, including invalid metric names in `renames`.

**Also accept informal input**: mixed metric names, selectors, and explicit rules.
For example, this describes the same collection and rule as the YAML above:

```text
Collect up
Collect {__name__="container_memory_cache",container!=""}
Record container_memory_rss:sum = sum(container_memory_rss) by (container, namespace)
```

- Bare metric names mean collect that metric. Full instant-vector selectors such
  as `http_requests_total{job="api"}` or `{job="api"}` mean collect matching series.
- A rule needs an explicit output name and PromQL expression, whether supplied as
  `record`/`expr`, `Record <name> = <expression>`, or clear prose.
- Separate entries only where boundaries are clear; do not split commas inside
  selectors or expressions. Ignore list bullets, not semantic removal prefixes.
- Ask about unclear intent, incomplete selectors, or unnamed expressions such as
  `sum(rate(requests_total[5m]))`. Never invent metric names, filters, or rules.
- Briefly show the normalized collection selectors and recording rules for
  informal input. Block unresolved entries rather than silently dropping them.

For either input, flag deprecated `rules`, dynamic `collect_rules`,
unknown fields, and MCO removal entries (`-metric` or `-matcher`). They are not
covered by this additive conversion; ask before producing a partial result.
In particular, a new scrape job cannot remove metrics from a default job.

## 2. Map to addon resources

| Input | Output |
| --- | --- |
| `names`: `up` | ScrapeConfig `spec.params["match[]"]`: `{__name__="up"}` |
| `matches`: `__name__="m",label!=""` | Same list: `{__name__="m",label!=""}` |
| Informal full selector: `m{label="v"}` | Same list: `m{label="v"}` unchanged |
| `recording_rules[].record` and `.expr` | PrometheusRule `spec.groups[0].rules[]`: copy each pair |
| Each rule's `record` | Also append `{__name__="<record>"}` to `match[]` |
| Explicit allowlist `renames`: `old_metric: new_metric` | ScrapeConfig `spec.metricRelabelings[]`: replace `__name__` after scraping, as described below |

Build selectors in names, matches, then rule order; skip blank collection entries.
Preserve decoded PromQL and regexes, escaping only for PromQL/YAML; never globally
unescape quotes. Selectors form a **union**. Require at least one selector.

Use `open-cluster-management-observability` on the hub for both resources. If the
source specifies another namespace, flag it and confirm the target before proceeding.
Use **`monitoring.rhobs/v1alpha1`** for ScrapeConfig and
**`monitoring.coreos.com/v1`** for PrometheusRule.
`monitoring.rhobs/v1` PrometheusRules are **not** auto-discovered by this path.

**Both resources are auto-discoverable** with metrics collection enabled for the
intended collector. The resource-creator watches resources with the expected
component label and either the MCOA opt-in label or an MCO controller owner reference.
For generated resources, use `app.kubernetes.io/part-of: multicluster-observability-addon`
and component `platform-metrics-collector` or `user-workload-metrics-collector`.

### Choosing placements

- Ask for collector type and exact Placement `namespace/name` references, e.g.
  "Platform metrics for `team-a/production,team-b/staging`." Never assume `global`.
  For generation-only requests, clearly marked placeholders are acceptable.
- Set `observability.open-cluster-management.io/placements` on **both** resources
  to those comma-separated references, without spaces. These identify Placement
  objects, not resource or managed-cluster namespaces.
- Before deployment, Placements must exist and be registered in
  `ClusterManagementAddOn/multicluster-observability-addon` (CMAO), under
  `spec.installStrategy.placements`. The annotation does not create them.
- The controller adds resource references to those placements; the addon framework
  propagates resources to their selected managed clusters. User-defined resources
  without the annotation get no placement references; MCO-owned resources instead
  go to all CMAO placements. Do not manually patch CMAO `configs`.

`custom-scrapeconfig.yaml` (selectors from the example):

```yaml
apiVersion: monitoring.rhobs/v1alpha1
kind: ScrapeConfig
metadata:
  name: custom-scrapeconfig
  namespace: open-cluster-management-observability
  annotations:
    observability.open-cluster-management.io/placements: "<placement-namespace>/<placement-name>"
  labels:
    app.kubernetes.io/component: platform-metrics-collector
    app.kubernetes.io/part-of: multicluster-observability-addon
    app.kubernetes.io/managed-by: multicluster-observability-operator
spec:
  jobName: custom-job
  metricsPath: /federate
  params:
    match[]:
      - '{__name__="up"}'
      - '{__name__="container_memory_cache",container!=""}'
      - '{__name__="container_memory_rss:sum"}'
```

### Metric renames: only when present in the input allowlist

- Generate rename relabelings **only** from the selected input allowlist's
  explicit `renames` map. If absent or empty, omit rename relabelings entirely.
  Never infer renames from similar names, examples, or another ConfigMap data key.
- For each source/destination pair, add a `replace` rule under
  `spec.metricRelabelings` (not target `relabelings`). Match the exact source name:
  Prometheus relabel regexes are anchored; escape any regex metacharacters in the
  source and any literal `$` in the replacement. For example, **only if** the
  input contains `renames: {old_metric: new_metric}`, add:

  ```yaml
  metricRelabelings:
    - action: replace
      sourceLabels: [__name__]
      regex: old_metric
      targetLabel: __name__
      replacement: new_metric
  ```

- Preserve the collection selectors, including both source and destination names
  when both are listed. A rename changes the scraped sample name; it does not add
  collection selectors, create a second copy, or rewrite source recording rules.
- Apply each mapping to the **original** metric name, matching the legacy
  collector's single map lookup. If destinations are also sources (chains or
  cycles), snapshot `__name__` into a collision-free `__tmp_` label, match all
  rename rules against that snapshot, then `labeldrop` that exact temporary label.
  Do not let sequential relabel rules cascade a sample through multiple renames.
- Report possible collisions if source and destination metrics both exist with
  otherwise identical labels. This risk also exists in the original allowlist;
  do not silently drop either metric or claim identical duplicate-sample handling
  between the legacy collector and PrometheusAgent.

`custom-prometheusrule.yaml` (omit when no recording rules were requested):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-prometheusrule
  namespace: open-cluster-management-observability
  annotations:
    observability.open-cluster-management.io/placements: "<placement-namespace>/<placement-name>"
  labels:
    app.kubernetes.io/component: platform-metrics-collector
    app.kubernetes.io/part-of: multicluster-observability-addon
    app.kubernetes.io/managed-by: multicluster-observability-operator
spec:
  groups:
    - name: custom-prometheusrule.rules
      rules:
        - record: container_memory_rss:sum
          expr: sum(container_memory_rss) by (container, namespace)
```

Do not copy server metadata or ownerReferences, or invent targets, credentials,
TLS settings, or alert rules. Never disable TLS verification.

## 3. Check and return

- Review selectors, rules, renames, and discovery metadata against the input.
- Return YAML inline unless an output directory is requested. Get approval before
  overwriting existing files; never modify the source allowlist.
- Report selector/rule/rename counts, unsupported entries, and unresolved values.
  State that YAML/PromQL and cluster validation were not executed.
- For manifest-only requests, stop here; no cluster access is needed. Otherwise,
  include brief optional deployment instructions below, adapted to the generated
  resources. Omit PrometheusRule commands when no rule manifest was generated.

## 4. Optional deployment instructions (user-run only)

Before deployment, the user must resolve placeholders, confirm the discovery
requirements in step 2, confirm matching CRDs are installed, and check resource/job names for
conflicts. Confirm the addon supplies federation targets, authentication/TLS, and
`honorLabels: true`; identify any missing connection settings. Recording rules must
be selected and evaluated by the source Prometheus, not PrometheusAgent.

Select the hub kubectl context and save the generated manifests in `OUTPUT_DIR`.
To find registered placements, inspect CMAO; no manual config edits are needed.

```sh
export OUTPUT_DIR='./output'
export NAMESPACE='open-cluster-management-observability'

kubectl config current-context
kubectl get clustermanagementaddon multicluster-observability-addon -o yaml
```

Adapt filenames below to the output. Stop on dry-run errors before applying;
API acceptance alone does not prove collection or rule evaluation.

```sh
kubectl apply --dry-run=server -f "$OUTPUT_DIR/custom-scrapeconfig.yaml" -n "$NAMESPACE"
kubectl apply --dry-run=server -f "$OUTPUT_DIR/custom-prometheusrule.yaml" -n "$NAMESPACE"
kubectl apply -f "$OUTPUT_DIR/custom-prometheusrule.yaml" -n "$NAMESPACE"
kubectl apply -f "$OUTPUT_DIR/custom-scrapeconfig.yaml" -n "$NAMESPACE"
```

### Verify

```sh
kubectl get scrapeconfigs.monitoring.rhobs custom-scrapeconfig -n "$NAMESPACE"
kubectl get prometheusrules.monitoring.coreos.com custom-prometheusrule -n "$NAMESPACE"
kubectl get clustermanagementaddon multicluster-observability-addon -o yaml
```

Validate that each annotated CMAO placement has the expected resource references
(group, resource, name, namespace), and query generated metric outputs on the hub.
Leave legacy collection unchanged until a separate cutover is planned.

## Upstream references

- [Allowlist format](https://github.com/stolostron/multicluster-observability-operator/blob/main/operators/pkg/config/types.go)
  and [removal semantics](https://github.com/stolostron/multicluster-observability-operator/blob/main/operators/pkg/util/allowlist.go).
- [Legacy metric rename semantics](https://github.com/stolostron/multicluster-observability-operator/blob/main/collectors/metrics/pkg/metricfamily/rename.go).
- [Addon configuration](https://github.com/stolostron/multicluster-observability-addon#default-configurations-references)
  and [resource API](https://prometheus-operator.dev/docs/api-reference/api/).
- [Federation](https://prometheus.io/docs/prometheus/latest/federation/)
  and [recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

Prefer references matching the target release over `main`/`latest`.
