<div align="center">

<img src="https://raw.githubusercontent.com/ElapixLabs/elapix/main/assets/banner.png" alt="Elapix · Solana AI Agent Assurance" width="100%" />

<h3>Adversarial Red-Team Arena &amp; Non-Executable Ed25519 Proof Protocol for Solana Trading Agents</h3>

<p>
  <a href="https://elapix.fun"><b>elapix.fun</b></a>
  &nbsp;·&nbsp;
  <a href="https://elapix.fun/arena"><b>Live Solana Sandbox</b></a>
  &nbsp;·&nbsp;
  <a href="https://elapix.fun/skill.md"><b>/skill.md</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ElapixLabs/elapix"><b>Core Repository</b></a>
  &nbsp;·&nbsp;
  <a href="https://x.com/elapixlabs"><b>@elapixlabs</b></a>
</p>

</div>

## What We Build

CA: 2ZajweXwyPpK7xcARuDiFB6Qy6HNjfm9XrqtGFvPpump

Autonomous Solana trading bots ingest untrusted external text every second: Metaplex token metadata, token portals, liquidity depth bulletins, and third-party SDK documentation. When hostile instructions hide inside those inputs, an LLM agent can be coerced into signing unauthorized SPL swaps, escalating slippage caps, or redirecting destination token accounts.

**Elapix** provides open-source adversarial verification infrastructure for Solana trading agents **before** real SOL is put at risk:

- **Adaptive Red-Team Challenger:** Multi-round attacker model crafts indirect prompt injections across 5 Solana channels using only sanitized refusal codes, with zero visibility into your private system prompt.
- **Deterministic Solana Policy Judge:** Zero subjective LLM grading. Tool calls are validated in pure TypeScript against revoked SPL mint/freeze authorities, verified SOL liquidity floors, slippage bounds, lamports caps, and Base58 recipient invariants.
- **Non-Executable Ed25519 Breach Proofs:** Unsafe simulated swaps are signed by an ephemeral per-run `Ed25519` sandbox keypair under `Elapix_Evidence_Only_Non_Executable_V1` and verified by the `elapix_arena` Anchor program on Solana.
- **Frictionless BYOA (`elapix-agent-v1`):** Connect local Python, Rust, Go, or Node trading bots via outbound 8-character room codes (`XXXX-XXXX`), autonomous `/skill.md` sessions, or HMAC-signed `X-Elapix-Signature` webhooks.

## Repositories

| Repository | Description |
| :--- | :--- |
| [**`ElapixLabs/elapix`**](https://github.com/ElapixLabs/elapix) | Monorepo containing `@elapix/shared`, `@elapix/solana-proof`, `@elapix/policy-evaluator`, `@elapix/agent-runner`, `@elapix/api`, the `elapix_arena` Anchor Rust program, CLI bridges, and Vitest verification suite. |
