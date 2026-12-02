# Kuvik ADC Changelog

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
