# Allowlist Migration MCOA
Converts an allowlist ConfigMap (used by the multicluster-observability-operator) into equivalent ScrapeConfig and PrometheusRule resources (used by the multicluster-observability-addon).

## Agent skill

The portable OpenCode skill is in
[`.opencode/skills/migrate-observability-allowlist/SKILL.md`](.opencode/skills/migrate-observability-allowlist/SKILL.md).
It accepts allowlist YAML or informal metric lists, selectors, and explicit
recording rules, flags unsupported features, and generates annotated manifests
without running commands or applying resources to a cluster.

```text
Use @migrate-observability-allowlist to convert ./allowlist.yaml into ./output/.
```

## Build from source
To build `allowlist-migration` and output to `bin/`:
```
make build
```
To build binaries for all OS/architectures and output to `build_output/`:
```
make build-all
```

## Using the migration tool
### Prerequisites
ScrapeConfig and PrometheusRule CRDs must be installed on the hub cluster. CRDs can be found in the [multicluster-observability-addon](https://github.com/stolostron/multicluster-observability-addon) repo and installed with `make install-crds`.

Both **ScrapeConfig and PrometheusRule are auto-discoverable**. MCOA must have
metrics collection enabled for the intended collector, and both resources must
be in the hub's `open-cluster-management-observability` namespace.

| Resource | API version for automatic discovery |
| --- | --- |
| ScrapeConfig | `monitoring.rhobs/v1alpha1` |
| PrometheusRule | `monitoring.coreos.com/v1` |

`monitoring.rhobs/v1` PrometheusRules are **not** auto-discovered by this path.
The resource-creator watches changes and considers resources with the expected
collector component label and either the MCOA opt-in label
(`app.kubernetes.io/part-of: multicluster-observability-addon`) or an MCO controller
owner reference. For user-defined resources, use the opt-in label; do not add an
MCO owner reference.

User-defined resources also need a placement annotation. The controller adds
their references to the corresponding ClusterManagementAddOn (CMAO) placements;
the addon framework propagates them to the managed clusters those placements
select. Without the annotation, user-defined resources get no placement references.
MCO-owned resources are handled differently and included in all CMAO placements.

### Instructions
1. Build or download the binary and ensure it is executable.

2. Select your hub cluster as the current kubectl context. Set the output directory
   and namespace, then convert the allowlist:
    ```sh
    export OUTPUT_DIR='./output'
    export NAMESPACE='open-cluster-management-observability'

    allowlist-migration <path/to/allowlist.yaml> "$OUTPUT_DIR" [targets.yaml]
    ```
    - The optional third argument specifies which key in the ConfigMap contains the metrics list (defaults to `metrics_list.yaml`).
    - Output files are named `custom-scrapeconfig.yaml` and `custom-prometheusrule.yaml`.

3. Inspect the existing placement references:
    ```sh
    kubectl get clustermanagementaddon multicluster-observability-addon -o yaml
    ```

    **Before applying, edit both generated manifests** to add the placement
    annotation and ensure the discovery labels are present. The current migration
    binary sets the labels but does not generate the annotation:

    ```yaml
    metadata:
      namespace: open-cluster-management-observability
      labels:
        app.kubernetes.io/component: platform-metrics-collector
        app.kubernetes.io/part-of: multicluster-observability-addon
      annotations:
        observability.open-cluster-management.io/placements: "<placement-namespace>/<placement-name>"
    ```

    Merge this metadata with the existing metadata; keep the generated names and
    other labels. Replace the placement placeholder with a confirmed reference,
    for example `open-cluster-management-global-set/global` **only if that is the
    intended registered Placement**. Multiple references use comma-separated
    `namespace/name` values without spaces, for example `team-a/production,team-b/staging`.
    These are Placement namespaces and names, not resource or managed-cluster
    namespaces. Each Placement must already exist and be registered in CMAO's
    `spec.installStrategy.placements`; the annotation does not create or register it.

    Both resources must be in `open-cluster-management-observability` on the hub,
    matching `$NAMESPACE`. For user-workload metrics, use the component label
    `user-workload-metrics-collector` instead.
    Review names and `spec.jobName` for conflicts, and confirm the addon supplies
    federation targets, authentication/TLS, and `honorLabels: true`. Resolve missing
    connection settings before applying; do not invent endpoints or credentials.
    Recording rules must be selected and evaluated by the source Prometheus,
    not PrometheusAgent.

4. Validate and apply the annotated manifests on the hub:
    ```sh
    kubectl apply --dry-run=server -f "$OUTPUT_DIR/custom-scrapeconfig.yaml" -n "$NAMESPACE"
    kubectl apply --dry-run=server -f "$OUTPUT_DIR/custom-prometheusrule.yaml" -n "$NAMESPACE"
    kubectl apply -f "$OUTPUT_DIR/custom-prometheusrule.yaml" -n "$NAMESPACE"
    kubectl apply -f "$OUTPUT_DIR/custom-scrapeconfig.yaml" -n "$NAMESPACE"
    ```

    **Do not manually patch CMAO `configs`.** The controller discovers the labeled,
    annotated resources and adds their references to the selected placements.
    If the skill omitted PrometheusRule because there are no recording rules,
    skip its commands.

5. After reconciliation, verify the hub resources and automatically added references:
    ```sh
    kubectl get scrapeconfigs.monitoring.rhobs custom-scrapeconfig -n "$NAMESPACE"
    kubectl get prometheusrules.monitoring.coreos.com custom-prometheusrule -n "$NAMESPACE"
    kubectl get clustermanagementaddon multicluster-observability-addon -o yaml
    ```

    Check the selected placement's `configs` for the correct API group, resource,
    name, and namespace. On managed clusters, verify propagated resources, scrape
    target health, and source Prometheus rule evaluation. Query the collected
    metrics, recording-rule outputs, and any renamed metrics in Grafana or Perses;
    resource existence alone does not prove collection. Leave legacy collection
    unchanged until a separate cutover is planned to avoid gaps or duplicates.
