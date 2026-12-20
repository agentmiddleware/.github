# Agent Middleware

Agent Middleware (AMW) is a Preview product. I am the solo maintainer.

AMW sits in front of tools an agent calls. A scoped permit authorizes a call.

After a governed call succeeds, an authorized retry of the same request with the same key returns the stored result and original `receipt_id`. If you get `idempotency_in_progress` while the original call is running, retry later with the same key. If a local crash leaves the record held, stop retrying and request operator review. Reusing the key for a different payload can return `idempotency_key_reused` without a new dispatch or charge. See [the replay contract](https://github.com/agentmiddleware/agent-middleware/blob/main/gateway/docs/failure-semantics.md#the-replay-contract) for details and [when a refusal can be retried](https://github.com/agentmiddleware/agent-middleware/blob/main/gateway/docs/failure-semantics.md#opt-in-retries-after-an-effect-free-refusal).

The gateway source is public under a Fair Source license (FSL-1.1-ALv2). It is source available. The spec, verifier, SDKs, integrations and examples are Apache 2.0.

A receipt records the gateway’s decision. If a charged call fails before dispatch, check its [refund status](https://github.com/agentmiddleware/agent-middleware/blob/main/gateway/docs/failure-semantics.md#refunds-are-written-at-most-once). A `failed_refunded` receipt confirms the credit was returned. A `failed_unrefunded` result requires reconciliation. If delivery is uncertain, check the original operation before trying again. A local tool crash can leave a charge that needs manual review before a receipt exists.

Start here: [agent-middleware](https://github.com/agentmiddleware/agent-middleware)

Try it: [amw-demo](https://github.com/agentmiddleware/amw-demo)

Docs and site: [agentmiddleware.dev](https://agentmiddleware.dev)

Found a security issue? Please report it privately through GitHub security advisories on the affected repo.

## Examples

* [amw-demo](https://github.com/agentmiddleware/amw-demo)
* [amw-paypal-agent-demo](https://github.com/agentmiddleware/amw-paypal-agent-demo)
