# [Blog 03] Architecting Cost-Aware, Fault-Tolerant GenAI Agents on Amazon Bedrock (Sydney)

> **Published Channel**: [AWS Study Group — First Cloud AI Journey](https://www.facebook.com/groups/awsstudygroupfcj)  
> **Facebook Post URL**: `<Insert published AWS Study Group post link here>`

---

## 1. Three Production Pitfalls of Naive LLM Integrations

Routing every user prompt directly to a frontier LLM introduces three immediate engineering issues:
1. **12x–15x Overspending on Tokens**: Simple FAQ lookups or single-field form drafts do not require frontier reasoning models.
2. **Redundant Re-computation**: Re-invoking an LLM every time a team member views an unchanged post-event survey dashboard burns tokens unnecessarily.
3. **Single-Provider Fragility**: Regional throttling (`ThrottlingException`) or unconfigured Cross-Region Inference Profiles can break user workflows with `500` errors.

---

## 2. Three-Layer GenAI Architecture in Project F

### 2.1. Complexity-Based Model Routing (`AiModelRouter`) on Bedrock Sydney (`ap-southeast-2`)
Before invoking **Amazon Bedrock** in **`ap-southeast-2` (Sydney)**, `AiModelRouter` evaluates context volume and analytical intent to select the optimal **APAC Cross-Region Inference Profile**:
- **`FAST` Tier (`apac.anthropic.claude-3-haiku-20240307-v1:0`)**: Handles ~90% of requests (5-Whys incident drafting, FAQ brainstorming, factual RAG lookups) in ~1 second at `$0.25 / 1M input tokens`.
- **`DEEP` Tier (`apac.anthropic.claude-3-5-sonnet-20241022-v2:0`)**: Triggered selectively for large feedback datasets (`>= 25` survey submissions or `> 3,000` free-text characters) and multi-season strategic comparisons.

> **Sydney Deployment Tip**: Invoking `apac.*` Cross-Region Inference Profiles from ECS Fargate requires granting `bedrock:InvokeModel` in your IAM Task Role on **both** `arn:aws:bedrock:*::foundation-model/*` and `arn:aws:bedrock:*:<account-id>:inference-profile/*`.

### 2.2. Eliminating Redundant Calls with PostgreSQL Snapshot Watermarking
Every generated Feedback Executive Report is persisted in Amazon RDS PostgreSQL alongside `feedback_count_snapshot` and `latest_feedback_at_snapshot`. Subsequent page loads compare these watermarks against `COUNT(*)` and `MAX(submitted_at)`: if no new surveys arrived, the cached report returns in `< 20ms` at **\$0 AI cost**; if new surveys exist, a non-blocking staleness badge lets admins trigger regeneration on demand.

### 2.3. Resilient Three-Tier Failover (`Multi-Provider Fallback`)
`LlmGateway` wraps invocations in an automatic resilience chain:
`Amazon Bedrock (Sydney) -> Google Gemini API (injected via SSM SecureString) -> LocalHeuristicAiEngine`.  
If regional quotas or transient network errors occur, requests fail over transparently while preserving strict JSON schema guarantees for the React frontend.
