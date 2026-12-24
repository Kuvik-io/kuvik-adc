# Kuvik ADC Changelog

## v1.2.1 — 2026-12-24

- Image: `ghcr.io/kuvik-io/kuvik-adc/kuvik-operator:1.2.1` (config `sha256:626c0644cbef4156257c7f8c6e9b3eaa076f61fc2bb0a351eea945d14657ed8d`)
- Chart: `oci://ghcr.io/kuvik-io/kuvik-adc/charts/kuvik-operator:1.2.1`
- Release: https://github.com/Kuvik-io/kuvik-adc/releases/tag/v1.2.1
- LB cluster build: kuvik-lb-cluster commit `e799a856f4f2`


## v1.2.0 — 2026-12-19

- Image: `ghcr.io/kuvik-io/kuvik-adc/kuvik-operator:1.2.0` (config `sha256:f6b6c1d6447cd70b44c0df4116977130ad61ff01311aa363feac804899b9724e`)
- Chart: `oci://ghcr.io/kuvik-io/kuvik-adc/charts/kuvik-operator:1.2.0`
- Release: https://github.com/Kuvik-io/kuvik-adc/releases/tag/v1.2.0
- LB cluster build: kuvik-lb-cluster commit `163a369638f8`

#### Versioning and upgrade

- **The operator now has its own version.** Earlier operator releases were numbered after the Kuvik LB release they were built with (up to `1.1.21-2`). From `1.2.0` the image and the Helm chart carry the operator's own version, which moves only when the operator changes. The Kuvik LB console names the version it expects: on **Clusters**, a cluster whose operator reports an older version shows a notice with the upgrade command for that cluster.

- **Upgrade with the command the console shows, or set the image tag yourself.** `helm upgrade --reset-then-reuse-values` keeps an `image.tag` that was set at install time, so an upgrade that only changes `--version` can leave the old image running. The console's command ends with `--reset-then-reuse-values --set image.tag=1.2.0`; when you write the command by hand, add `--set image.tag=<the chart version>` the same way.

#### Behaviour changes

- **Services the LB cluster refuses during a full sync are reported on the Service.** When the LB cluster refuses some Services of the operator's full report (for example a name that another owner already holds), the operator logs `service registration refused` with the Service, the gRPC code and the LB cluster's message, and raises the `RegistrationRefused` Warning Event on the Service, as it already did for a refusal of a single update. The `full sync complete` log line now reads `services_reported` (formerly `services_synced`) and adds `refused`. A Kuvik LB release that does not report per-service refusals is named in that line (`note`), and its refusals stay in the LB cluster's log. Requires a Kuvik LB release that reports refusals in the full sync answer; with an older one, behaviour is unchanged.

- **A refused VIP watch stream backs off instead of reconnecting at once.** The LB cluster can refuse the operator's VIP assignment stream after it opens (for example when the cluster's registration was deleted or its credential replaced). The operator then retries after 1 s, doubling to 30 s, instead of reopening the stream in a tight loop. A stream that stayed open for at least 30 s still reconnects immediately when it closes, so the normal reconnect of a long-lived stream is not delayed.


## v1.1.21-2 — 2026-12-03

- Image: `ghcr.io/kuvik-io/kuvik-adc/kuvik-operator:1.1.21-2` (config `sha256:9d8b9b6e8c8ebf98376e7df714d7ab8ad243280ad8c41d9405c9d1e549423018`)
- Chart: `oci://ghcr.io/kuvik-io/kuvik-adc/charts/kuvik-operator:1.1.21-2`
- Release: https://github.com/Kuvik-io/kuvik-adc/releases/tag/v1.1.21-2
- LB cluster build: kuvik-lb-cluster commit `0b6d1e262ad0`

#### Behaviour changes

- **Filters set on a `backendRef` apply when the rule has one `backendRef`.** The operator applies `RequestHeaderModifier`, `ResponseHeaderModifier`, `URLRewrite`, `RequestRedirect`, `CORS` and `RequestMirror` on an HTTPRoute rule, and `RequestHeaderModifier` and `ResponseHeaderModifier` on a GRPCRoute rule. On a rule with one `backendRef`, the filters set on that `backendRef` are applied as if they were set on the rule, after the rule's own filters; a filter the API does not allow together in one list of filters is refused when the rule and the `backendRef` would make it one: the same type set on both (except `RequestMirror`, which may repeat), or `RequestRedirect` on one and `URLRewrite` on the other. On a rule with several `backendRefs`, set the filters on the rule: a filter on one of its `backendRefs` is refused with reason `UnsupportedValue`, and the message names the rule, the `backendRef` and the filter type. This holds for HTTPRoute and GRPCRoute.

- **A Gateway over its rule limit drops whole rules, and the route status names them.** When the HTTPRoute and GRPCRoute rules of a Gateway together exceed its 100-rule limit, a rule that does not fit is dropped as a whole, together with every rule after it, and a route that still has rules in service shows `Accepted=True` and `PartiallyInvalid=True` with a message that starts `Dropped Rule(s)` and lists the dropped rule numbers.

- **A route with some rules that cannot be applied stays Accepted, and its status names them.** When some rules of an HTTPRoute or GRPCRoute cannot be applied, the route stays `Accepted=True` and its status carries `PartiallyInvalid=True`, with a message that starts `Dropped Rule(s)` and lists the dropped rule numbers and the reason for each; the other rules keep serving. When none of its rules can be applied, the route shows `Accepted=False`.

- **A route with several parentRefs shows each parentRef's own status.** An HTTPRoute or GRPCRoute with several `parentRefs` gets a `status.parents` entry per `parentRef`, each with its own reason: for example `NoMatchingParent` for a `sectionName` that names no listener, while the entries of its other `parentRefs` can be `Accepted`.

- **A refused Service registration shows its reason on the Service.** When the LB cluster refuses to register a Service because its BackendPool or LBService name belongs to another owner, the Service gets a Warning Event, `RegistrationRefused`, carrying the LB cluster's reason (`kubectl describe service <name>`).

- **The GatewayClass `SupportedVersion` condition reflects the installed Gateway API CRD version.** Versions v1.5.1 through v1.7.x are supported; a version outside that range is named in the condition (`SupportedVersion=False`, reason `UnsupportedVersion`).

- **Every Gateway is reported again on the ten-minute full resync.** Besides its Services, the operator now re-sends each Gateway's configuration on the periodic full resync, so after an operator rollout the LB cluster holds the newest Gateway configuration within ten minutes even when nothing in the workload cluster changes. An unchanged Gateway is not rewritten on the LB cluster.


## v1.1.21 — 2026-12-02

- Image: `ghcr.io/kuvik-io/kuvik-adc/kuvik-operator:1.1.21` (config `sha256:5488a0432392af8492781dbec1b1d236f8094b17f538165d4610442699be3ec7`)
- Chart: `oci://ghcr.io/kuvik-io/kuvik-adc/charts/kuvik-operator:1.1.21`
- Release: https://github.com/Kuvik-io/kuvik-adc/releases/tag/v1.1.21
- LB cluster build: kuvik-lb-cluster commit `1ea1348417bc`

This release carries every operator change since the last public operator release, 1.1.16.

An operator from an earlier release keeps working against an LB cluster on 1.1.21 (tested with the public 1.1.16 operator), so you can upgrade the operators at your own pace after the LB cluster (see Upgrading below).

#### Behaviour changes

- **The operator no longer annotates your Gateway backend Services.** Earlier operators, up to the public 1.1.16 release, wrote `kuvik.io/skip: "true"` onto every Service a Gateway route sent traffic to. When that Service was itself a `LoadBalancer` Service registered with Kuvik, the annotation withdrew the Service's own VIP, and it stayed after the route was deleted. This operator writes no annotation to your Services.

  Run the commands below against the workload cluster where the operator runs.

  **Annotations written by an earlier operator stay after the upgrade.** They matter only on Services of type `LoadBalancer`. The following command lists the Services where the operator, not you, set the annotation. `--show-managed-fields` is required, because without it `kubectl` leaves out the field-ownership records and the list comes back empty:

  ```sh
  kubectl get services -A -o json --show-managed-fields | jq -r '.items[]
    | select(.metadata.annotations["kuvik.io/skip"] == "true")
    | select(any(.metadata.managedFields[]?;
        .manager == "kuvik-operator"
        and .fieldsV1["f:metadata"]["f:annotations"]["f:kuvik.io/skip"] != null))
    | "\(.metadata.namespace)/\(.metadata.name) \(.spec.type)"'
  ```

  Remove each annotation with `kubectl annotate service -n <namespace> <name> kuvik.io/skip-`. The operator then registers a `LoadBalancer` Service again.
- **Supported route filters.** The operator applies these filters on a route rule:
  - HTTPRoute: `RequestHeaderModifier`, `ResponseHeaderModifier`, `URLRewrite`, `RequestRedirect`, `CORS` and `RequestMirror`.
  - GRPCRoute: `RequestHeaderModifier` and `ResponseHeaderModifier`.

  Before upgrading, make sure every route rule uses only these filters: from this release a rule is served when all its filters are listed here.
- **Cross-namespace backends need a ReferenceGrant on every route kind.** TCPRoute, UDPRoute and GRPCRoute backendRefs are now authorized the same way as HTTPRoute backendRefs (group and kind, then a ReferenceGrant for another namespace). Without the grant, the reference is refused.
- **A BackendTLSPolicy that is not Accepted closes its backend.** Requests to that backend answer 5xx instead of reaching it as plaintext.
- **Weights and empty rules follow the Gateway API specification.**
  - A `backendRef` with weight 0 receives no traffic.
  - A rule whose backendRefs all have weight 0 answers 500 (HTTPRoute) or 503 `UNAVAILABLE` (GRPCRoute).
  - An HTTPRoute rule with no backendRefs and no redirect answers 500. Before, its requests went to the Gateway's default backend, which can be another listener's backends.
  - Every backendRef of a TCPRoute, UDPRoute or TLSRoute rule now serves its weighted share. Before, only the first one did.
- **A Gateway asks for its previous VIP when it is registered again.** The operator records the assigned VIP on the Gateway (`kuvik.io/assigned-vip`). When the Gateway is registered anew, for example with a reinstalled LB cluster 1.1.21, the operator asks for that address again.

#### Gateway API

- Built against Gateway API v1.7.0 (was v1.5.1). TCPRoute and UDPRoute are now watched at `v1` when the cluster serves it; see Optional: Gateway API support below.
- Listeners, classes and route conflicts:
  - A Gateway with a listener of an unsupported protocol is accepted for its valid listeners (`Accepted=True`, `ListenersNotValid`). Before, the whole Gateway was rejected.
  - A second GatewayClass that names the Kuvik controller is set to `Accepted=False` with reason `Unsupported`.
  - When several TCPRoutes, UDPRoutes or TLSRoutes attach to one listener, the oldest one serves.
- Gateway and route status writes leave other controllers' conditions unchanged.

#### New, off by default

- **`gatewayAPI.shadowBackends`** serves a backend Service that has no NodePort of its own (ClusterIP, headless or selector-less) through a shadow NodePort Service that the operator owns. With it on, a route may name any Service. A shadow opens a NodePort on every node, so open the workload NodePort range only to the LB cluster's addresses. The chart's `values.yaml` describes the switch and what turning it off removes.


## v1.1.16 — 2026-11-11

- Image: `ghcr.io/kuvik-io/kuvik-adc/kuvik-operator:1.1.16` (config `sha256:906e5b18f48f64f6a91c0aee26a605263edd9925e88f69ce5941deed7206e2a6`)
- Chart: `oci://ghcr.io/kuvik-io/kuvik-adc/charts/kuvik-operator:1.1.16`
- Release: https://github.com/Kuvik-io/kuvik-adc/releases/tag/v1.1.16
- LB cluster build: kuvik-lb-cluster commit `0aff97074ac9`
