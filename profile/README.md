# Proven

[Proven](https://github.com/proven-api/Proven) is an open-source API framework built on [Rattle](https://github.com/anthropics/rattle). A coding agent writes handlers and proofs. You decide what the API must do. A release build requires a proof against the approved rules.

## Should the last vote count?

[Find the missing test in your browser](https://provenapi.org/vote/) before you read the answer. You can try it without installing Proven.

In the [voting API](https://github.com/proven-api/Proven/tree/main/interop/voting), an option accepts up to [100 votes](https://github.com/proven-api/Proven/blob/main/examples/voting-r7/specs/Contract.antt#L43-L63). We made a handler reject the last legal vote. The compiler showed exactly where the handler disagreed with its contract.

[See the change and the counterexample](https://github.com/proven-api/Proven/pull/22) · [Read the handler](https://github.com/proven-api/Proven/blob/main/interop/voting/src/main.rt#L155-L174) · [Rebuild it with plain Bazel](https://docs.provenapi.org/guides/own-compiler#prove)

The proof covers the typed decision and state change. Separate tests check HTTP and JSON.

A Rattle Foundation maintainer [built the original voting program twice with Rattle preview 4](https://github.com/rattle-foundation/rattle/issues/532#issuecomment-8126812962). Both builds produced identical bytes. The [partner list](https://github.com/rattle-foundation/rattle/blob/main/docs/partners.md) includes the voting example and the runtime.

## Try it or help build it

- **Have a compatible Linux or Windows machine?** [Check your platform](https://docs.provenapi.org/start/platforms), then [try the SDK](https://docs.provenapi.org/start/quickstart). Tell us [where you got stuck](https://github.com/proven-api/Proven/issues/5).
- **Already have a Rattle compiler?** Build the voting example from the repository with `bazel build //interop/voting:voting` after [setting up the checkout](https://github.com/proven-api/Proven/tree/main/interop/voting).
- **No SDK?** [Check your machine](https://github.com/proven-api/Proven/issues/20) or [pick a first task](https://github.com/proven-api/Proven/issues?q=is%3Aissue+is%3Aopen+no%3Aassignee+label%3A%22good+first+issue%22). The [community board](https://github.com/orgs/proven-api/projects/1) lists what each task needs.

`proven dev` runs an unverified preview. The installed SDK comes with approved rules for the starter and a fixed variant. For your own API, follow the [review process](https://docs.provenapi.org/guides/operator) or use [plain Bazel](https://docs.provenapi.org/guides/own-compiler) and check the rules yourself.

[Website](https://provenapi.org) · [Docs](https://docs.provenapi.org) · [Contributing](https://github.com/proven-api/Proven/blob/main/CONTRIBUTING.md) · [MIT license](https://github.com/proven-api/Proven/blob/main/LICENSE)

Proven is experimental and independent of Anthropic.
