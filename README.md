# sample_permguard — Rust sample for Permguard SDK

This is a minimal Rust example that uses the `permguard-sdk` to request an authorization decision from a running Permguard authorization service.

The sample shows two ways to build an authorization request:
- From a JSON file (`json/ok_onlyone.json`) — this is what `main` runs by default.
- Programmatically using the SDK builders (see the `first_test` function in `src/main.rs`, currently commented out in `main`).

## Repository layout

- `src/main.rs` — async binary that prepares an `AzRequest` and calls the Permguard service.
- `Cargo.toml` — crate configuration and dependencies.
- `json/ok_onlyone.json` — example JSON request that aligns with the example policies.
- `policies/policies.cedar` — example Cedar policies used by the service.
- `manifest.json` — example manifest describing policy runtime.

## Prerequisites

- Rust toolchain with edition 2024 support (install via rustup):
  - rustc, cargo
- A running Permguard authorization service accessible at `http://localhost:9094` (default assumed by the sample):
  - If your service runs on a different host/port or over HTTPS, update the endpoint in `src/main.rs`.
- Policies and entities matching what your request references must exist in your Permguard policy store. The included `policies/policies.cedar` and the JSON request are examples; adapt them to your environment.

## Build and run

```bash
# From the project root
cargo build

# Run (will load json/ok_onlyone.json and send it to the service)
cargo run
```

Expected output (varies with your policies and data):

```
✅ Authorization Permitted
```

If the decision is denied, the program prints admin/user reasons when provided by the service:

```
❌ Authorization Denied
-> Reason Admin: <admin message>
-> Reason User: <user message>
```

## How it works

Key parts of `src/main.rs`:
- Service endpoint is set to `http://localhost:9094`:
  ```rust
  let endpoint = AzEndpoint::new("http".to_string(), 9094, "localhost".to_string());
  let config = AzConfig::new().with_endpoint(Some(endpoint));
  let client = AzClient::new(config);
  ```
- The default path to the request JSON is resolved relative to the crate root:
  ```rust
  let mut file_path = PathBuf::from(env!("CARGO_MANIFEST_DIR"));
  file_path.push("./json/ok_onlyone.json");
  ```
- The JSON is parsed into `AzRequest` and sent to the service:
  ```rust
  let request: AzRequest = serde_json::from_str(&json_content.unwrap())?;
  let response = client.check_auth(Some(request)).await?;
  ```
- Responses print a top-level decision and, when present, evaluation-level contexts and reasons.

## Using the JSON request

The example `json/ok_onlyone.json` contains:
- `authorization_model` with a `zone_id`, a `policy_store` (kind and id), the `principal`, and optional `entities` block (Cedar schema and items).
- `subject`, `resource`, and `action` each with type/id and optional properties.
- `context` providing additional inputs for policy evaluation.

You should adapt the following to match your setup:
- `authorization_model.zone_id`
- `authorization_model.policy_store.id` and `kind`
- Principal/subject identifiers and types used in your policies
- Resource/action types and any properties your policies expect
- Context fields referenced in your policies

Tip: Ensure your Cedar policies and data model refer to the same namespaces/types used in the JSON (e.g., `MagicFarmacia::Platform::Subscription`).

## Example policies

The provided `policies/policies.cedar` defines several roles and permissions using Cedar. For example, a `platform-creator` is permitted to perform the `create` action on `Subscription` when the context and properties indicate everything is enabled:

```cedar
@id("platform-creator")
permit(
  principal == Permguard::IAM::RoleActor::"platform-creator",
  action == MagicFarmacia::Platform::Action::"create",
  resource is MagicFarmacia::Platform::Subscription
)
when {
  context.isSubscriptionActive == true && action.isEnabled == true && resource.isEnabled == true
}
unless {
  principal.isSuperUser == false
};
```

These are illustrative only; deploy matching policies to your Permguard service for meaningful evaluations.

## Programmatic request building (optional)

See the `first_test` function in `src/main.rs` for an example of using the SDK builders (`PrincipalBuilder`, `SubjectBuilder`, `ResourceBuilder`, `ActionBuilder`, `ContextBuilder`, and `EvaluationBuilder`) to construct an `AzRequest` in code instead of JSON.

To try it, swap `test_json().await` for `first_test().await` in `main` and adjust the builder inputs to your environment.

## Configuration

- Service endpoint: `src/main.rs`
  ```rust
  // protocol, port, host
  AzEndpoint::new("http".to_string(), 9094, "localhost".to_string());
  ```
- Request file path: `json/ok_onlyone.json` (feel free to add more samples under `json/` and change the path).
- Policies: `policies/policies.cedar`; ensure they are loaded into your Permguard service/policy store.
- Manifest: `manifest.json` provides an example runtime mapping; adapt for your deployment tooling if needed.

## Troubleshooting

- "Failed to load the JSON file": verify `json/ok_onlyone.json` exists and the working directory is the crate root.
- "Failed to parse JSON": validate your JSON against the expected `AzRequest` structure.
- "Failed to check auth": ensure the Permguard service is running and accessible at the configured endpoint; check host/port and protocol.
- Decision denied: inspect printed admin/user reasons (if any) and verify your policies, entities, and request fields align.

## License

This sample is provided as-is for demonstration purposes. Adapt and integrate into your project under your preferred license.
