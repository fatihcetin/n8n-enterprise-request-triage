# Enterprise Request Triage (n8n)

An n8n workflow that classifies incoming enterprise support requests with an LLM, returns the classification to the caller immediately, and routes each request by priority. High-priority requests notify on-call; everything else is logged. Failures are handled by a separate error workflow.

![Successful execution](docs/success_flow.png)

## Architecture

```
Receive request (Webhook, header auth)
  → Classify request (AI Agent + Microsoft Foundry gpt-4.1-mini + Structured Output Parser)
  → Return classification (Respond to Webhook)
  → Route by priority (Switch)
       ├─ High     → Notify on-call (Gmail)
       └─ Fallback → Log request (n8n Data Table)

Error Handler: Error Trigger → notification
```

The model returns a fixed schema:

```json
{ "category": "incident", "priority": "high", "summary": "Claims export failing, 300 claims blocked" }
```

`category`: `incident | question | feature_request` · `priority`: `high | medium | low`

## Design decisions

- **Structured output, not free text.** Routing and logging depend on a guaranteed schema rather than on parsing the model's prose. The system prompt defines what "high" means (production impact or a blocked business process), so classification stays consistent.
- **Respond first, process after.** The caller gets its classification as soon as the model answers; notification and logging continue afterwards. Trade-off: if a later step fails, the caller has already received a success response, which is why failures are caught by the error workflow.
- **A fallback route instead of an exhaustive one.** Anything that isn't `high`, including an unexpected value from the model, goes to the log. No request is dropped.
- **A separate, published error workflow.** It was tested end to end in production by deliberately breaking the model deployment and confirming the alert arrived.
- **An authenticated webhook.** The endpoint requires an `X-Api-Key` header. The secret lives in n8n's credential store, not in the workflow, so it is not part of this export.
- **Model choice.** `gpt-4.1-mini` on Microsoft Foundry (Global Standard) is reliable with structured output and cheap enough for high-volume triage. Latency was checked from both sides: per-node timing in n8n executions and request metrics in Azure.

## Run it yourself

1. Import both files from `workflows/` into n8n (**Import from File**).
2. Create credentials:
   - **Microsoft Foundry**: endpoint and API key of an Azure/Foundry resource with a chat model deployment; set the deployment name on the model node.
   - **Header Auth**: name `X-Api-Key`, value: a long random secret.
   - **Gmail** (or swap in Slack/Teams), and set the recipient in *Notify on-call* and the Error Handler.
   - Create a Data Table for *Log request*.
3. In *Enterprise Request Triage* → **Settings**, choose *Error Handler* as the error workflow. Publish both workflows.
4. Call it:

```bash
curl -X POST "https://<your-instance>/webhook/your-webhook-path" \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: <your-secret>" \
  -d '{"customer":"Acme Insurance","message":"Our claims export has failed since this morning, 300 claims are stuck."}'
```

Sample response:

```json
{ "category": "incident", "priority": "high", "summary": "Claims export failing since morning; 300 claims stuck." }
```

## Possible next steps

- Replace the AI Agent with a single-call **Information Extractor**: classification needs no agent loop, so this cuts latency and cost.
- Turn on **Retry On Fail** for the model call.
- Write a **custom n8n node** (TypeScript) for a domain system the workflow should create tickets in.
- Validate the webhook payload before sending it to the model, and add rate limiting in front of the endpoint.
