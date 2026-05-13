# Claude Prompt Library

Claude (Anthropic) is well-suited to long-form logistics tasks: SOP drafting, multi-shipment summarization, careful tone in customer communication, and reasoning over carrier or rate data. The prompts below mirror the ChatGPT library but lean into Claude's strengths — longer context, structured output, and explicit step-by-step instructions.

## Load Summary Prompt
```
You are a senior logistics operations specialist. Summarize the shipment from [origin] to [destination] for a customer-facing email.

Include:
- Current status and last update time
- Revised ETA and any change from the original ETA
- Exception details (cause, impact, resolution in progress)
- Two clear next steps for the customer

Keep the tone professional and reassuring. Limit to 150 words.
```

## Dispatch Report Prompt
```
Generate a daily dispatch update covering the following drivers and loads: [paste driver/load data].

For each driver, produce:
- Driver name and truck number
- Current location and last check-call time
- Next milestone and time
- Any action the dispatcher needs to take

Format as a markdown table. Flag any driver with an overdue check-call.
```

## Market Research Prompt
```
Analyze current freight market conditions for the following lanes: [list lanes].

For each lane, return:
- Spot rate range (low / median / high)
- Capacity signal (tight, balanced, loose) with reasoning
- Three rate drivers (fuel, weather, seasonal demand, regulatory, etc.)
- Recommended pricing strategy for a broker quoting this lane this week

Cite assumptions explicitly.
```

## SOP Drafting Prompt
```
Draft a standard operating procedure for [process name].

Structure the SOP as:
1. Purpose
2. Scope
3. Roles and responsibilities
4. Required documents and tools
5. Step-by-step procedure (numbered)
6. Exception handling
7. Quality checks
8. Revision history placeholder

Use precise, neutral language. Avoid filler phrases.
```

## Carrier Vetting Prompt
```
Review the following carrier packet data and identify any red flags: [paste carrier data].

Check for:
- MC authority status and age
- Insurance coverage gaps or near-expiration policies
- Mismatched legal names or addresses
- Recent FMCSA safety events
- Duplicate or recently changed banking information

Output a risk score (Low / Medium / High) with a one-sentence rationale per finding.
```

## Multi-Shipment Status Roll-Up Prompt
```
Summarize the status of the following shipments for a daily client report: [paste shipment data].

Group by status (Delivered, In Transit, At Pickup, Exception). For each group:
- Count of shipments
- Notable lanes or customers
- Any exceptions requiring escalation

End with a single "Headline" sentence the client should read first.
```

## Tone Adjustment Prompt
```
Rewrite the following carrier or customer message in a [calm / firm / apologetic / urgent] tone, keeping all facts unchanged: [paste original message].

Preserve load numbers, names, times, and rates exactly. Return only the rewritten message.
```

## Tips for Using Claude in Logistics Workflows

- Provide concrete examples in the prompt — Claude follows formatting patterns closely.
- Paste large data blocks (TMS exports, rate sheets) directly; Claude handles long context well.
- Ask Claude to explain its reasoning when a recommendation impacts pricing or carrier selection.
- For repeat workflows, save the final prompt with placeholders so the team can reuse it.
