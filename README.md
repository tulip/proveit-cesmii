# Tulip ProveIt 2026 -- SM Profile Definitions

CESMII Smart Manufacturing Profile definitions for Tulip's AI agent and andon alert data published to the Enterprise B Unified Namespace at [ProveIt 2026](https://www.proveitconference.com/).

These profiles provide an **information contract** between Tulip's AI agents (publishers) and any system consuming this data from the UNS. Each schema defines the guaranteed structure and semantics of a payload, enabling consumers to build against the contract without needing to coordinate directly with Tulip.

For background on CESMII SM Profiles and the ProveIt requirement, see:

- [CESMII SM Profiles Overview](https://www.cesmii.org/technology/sm-profiles/)
- [ProveIt SM Profiles Guide](https://github.com/cesmii/ProveIt-SMProfiles)
- [CESMII Profile Designer](https://profiledesigner.cesmii.net/)

---

## Agents

Tulip deploys three AI agents to Enterprise B Site 1. Each agent subscribes to real-time UNS data, reasons about manufacturing conditions, and publishes structured results back to the UNS.

| Agent | Purpose |
|-------|---------|
| **Andon Troubleshooting** | Analyzes andon events in real time and publishes AI-generated corrective actions based on historical patterns and current process state. |
| **Production Analyst** | Monitors shift-level production metrics, identifies performance gaps and bottlenecks, and publishes analytical insights. |
| **Liquid Process Optimizer** | Optimizes liquid processing operations by analyzing vat states, storage tank availability, and filling line demand to recommend batch scheduling and transfers. |

---

## MQTT Topic Map

All topics are published under the `Enterprise B/tulip/` namespace on the ProveIt MQTT broker (`virtualfactory.proveit.services:1883`).

### Agent Status

Published as a **retained message** so new subscribers immediately receive the current state.

| Topic | Schema | Description |
|-------|--------|-------------|
| `Enterprise B/tulip/Site1/Agents/Andon Troubleshooting/Status` | [AgentStatusV1](agent-status/AgentStatusV1.schema.json) | Current state of the Andon Troubleshooting agent |
| `Enterprise B/tulip/Site1/Agents/Production Analyst/Status` | [AgentStatusV1](agent-status/AgentStatusV1.schema.json) | Current state of the Production Analyst agent |
| `Enterprise B/tulip/Site1/Agents/Liquid Process Optimizer/Status` | [AgentStatusV1](agent-status/AgentStatusV1.schema.json) | Current state of the Liquid Process Optimizer agent |

**Wildcard**: `Enterprise B/tulip/Site1/Agents/+/Status` to subscribe to all agent statuses.

### Agent Thoughts

Published sequentially as the agent reasons. Thoughts sharing the same `sessionId` belong to a single reasoning cycle and are ordered by `sequenceNumber`.

| Topic | Schema | Description |
|-------|--------|-------------|
| `Enterprise B/tulip/Site1/Agents/Andon Troubleshooting/Thoughts` | [AgentThoughtV1](agent-thought/AgentThoughtV1.schema.json) | Reasoning steps from the Andon Troubleshooting agent |
| `Enterprise B/tulip/Site1/Agents/Production Analyst/Thoughts` | [AgentThoughtV1](agent-thought/AgentThoughtV1.schema.json) | Reasoning steps from the Production Analyst agent |
| `Enterprise B/tulip/Site1/Agents/Liquid Process Optimizer/Thoughts` | [AgentThoughtV1](agent-thought/AgentThoughtV1.schema.json) | Reasoning steps from the Liquid Process Optimizer agent |

**Wildcard**: `Enterprise B/tulip/Site1/Agents/+/Thoughts` to subscribe to all agent thoughts.

### Andon Alerts

Published when an andon event occurs and republished on status transitions (Active, Acknowledged, Resolved). The `alertId` remains constant across updates.

| Topic | Schema | Description |
|-------|--------|-------------|
| `Enterprise B/tulip/Site1/Alerts/Andon` | [AndonAlertV1](andon-alert/AndonAlertV1.schema.json) | Andon events enriched with AI corrective actions |

---

## Profile Definitions

Each data type is defined by three artifacts:

| Artifact | Purpose | Format |
|----------|---------|--------|
| `*.schema.json` | **Structural validation** -- defines required fields, data types, enums, and constraints. Consumers can validate incoming payloads programmatically. | [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/schema) |
| `*.jsonld` | **Semantic interoperability** -- maps field names to OPC UA data types and establishes namespace URIs. Enables systems to understand field semantics without prior coordination. | [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) |
| `examples.json` | **Reference payloads** -- realistic examples showing the expected data shape for each topic. | JSON |

### Directory Structure

```
proveit-cesmii/
  README.md
  LICENSE
  agent-status/
    AgentStatusV1.schema.json       -- JSON Schema for agent operational status
    AgentStatusV1.jsonld             -- JSON-LD semantic profile
    examples.json                    -- Example payloads
  agent-thought/
    AgentThoughtV1.schema.json      -- JSON Schema for agent reasoning steps
    AgentThoughtV1.jsonld            -- JSON-LD semantic profile
    examples.json                    -- Example payloads (multi-step chains)
  andon-alert/
    AndonAlertV1.schema.json        -- JSON Schema for andon alerts
    AndonAlertV1.jsonld              -- JSON-LD semantic profile
    examples.json                    -- Example payloads (full lifecycle)
```

---

## Payload Examples

### Agent Status

Published to `Enterprise B/tulip/Site1/Agents/Liquid Process Optimizer/Status`:

```json
{
  "$namespace": "https://github.com/tulip/proveit-cesmii/blob/main/agent-status/AgentStatusV1.schema.json",
  "agentName": "Liquid Process Optimizer",
  "status": "Thinking",
  "timestamp": "2026-02-18T14:50:02.000Z",
  "lastTransitionTime": "2026-02-18T14:50:00.000Z"
}
```

### Agent Thought

Published to `Enterprise B/tulip/Site1/Agents/Liquid Process Optimizer/Thoughts`:

```json
{
  "$namespace": "https://github.com/tulip/proveit-cesmii/blob/main/agent-thought/AgentThoughtV1.schema.json",
  "agentName": "Liquid Process Optimizer",
  "thoughtId": "b1a2c3d4-1111-4000-a000-000000000004",
  "sessionId": "e7f8a9b0-2222-4000-b000-000000000001",
  "sequenceNumber": 4,
  "content": "Recommending immediate transfer of Vat04 batch to Tank03. Confidence: 0.95. This eliminates the blocked state and avoids a 45+ minute wait for Tank01 CIP completion.",
  "category": "Recommendation",
  "relatedAssets": [
    "Enterprise B/Site1/liquidprocessing/mixroom01/vat04",
    "Enterprise B/Site1/liquidprocessing/tankstorage01/tank03"
  ],
  "timestamp": "2026-02-18T14:50:06.000Z"
}
```

### Andon Alert

Published to `Enterprise B/tulip/Site1/Alerts/Andon`:

```json
{
  "$namespace": "https://github.com/tulip/proveit-cesmii/blob/main/andon-alert/AndonAlertV1.schema.json",
  "alertId": "a1b2c3d4-7777-4000-a000-000000000001",
  "status": "Active",
  "reason": "Bottle jam at labeler infeed",
  "correctiveAction": "Clear the jam and inspect the labeler infeed guide for wear or misalignment. This is the third occurrence in 4 hours -- if the guide shows visible wear, replace it before restarting the line.",
  "comments": "",
  "startTime": "2026-02-18T14:31:55.000Z",
  "reportedBy": "Operator - Maria Garcia",
  "station": "Site1/packaging/labelerline02/labeler",
  "timestamp": "2026-02-18T14:32:08.000Z"
}
```

---

## Validating Payloads

### Python

```bash
pip install jsonschema
```

```python
import json
from jsonschema import validate, ValidationError

with open("agent-status/AgentStatusV1.schema.json") as f:
    schema = json.load(f)

payload = {
    "$namespace": "https://github.com/tulip/proveit-cesmii/blob/main/agent-status/AgentStatusV1.schema.json",
    "agentName": "Production Analyst",
    "status": "Thinking",
    "timestamp": "2026-02-18T15:00:00.000Z"
}

try:
    validate(instance=payload, schema=schema)
    print("PASS: Payload conforms to AgentStatusV1")
except ValidationError as e:
    print(f"FAIL: {e.message}")
```

### Node.js

```bash
npm install ajv ajv-formats
```

```javascript
const Ajv = require("ajv");
const addFormats = require("ajv-formats");
const schema = require("./agent-status/AgentStatusV1.schema.json");

const ajv = new Ajv({ strict: false });
addFormats(ajv);

const validate = ajv.compile(schema);
const valid = validate(payload);

if (valid) {
  console.log("PASS: Payload conforms to AgentStatusV1");
} else {
  console.log("FAIL:", validate.errors);
}
```

---

## OPC UA Type Reference

The JSON-LD profiles map each field to a standard OPC UA data type. This table documents the mappings used:

| OPC UA Type | Node ID | Usage in These Profiles |
|-------------|---------|------------------------|
| Boolean | `i=1` | -- |
| Int32 | `i=6` | `sequenceNumber` |
| String | `i=12` | `agentName`, `status`, `thoughtId`, `sessionId`, `content`, `category`, `alertId`, `reason`, `correctiveAction`, `comments`, `reportedBy`, `station` |
| DateTime | `i=13` | -- |
| UtcTime | `i=294` | `timestamp`, `lastTransitionTime`, `startTime` |

Reference: [OPC UA Part 5 -- Information Model](https://reference.opcfoundation.org/v105/Core/docs/Part5/)

---

## How This Meets the CESMII SM Profile Requirement

Per the [ProveIt SM Profiles Guide](https://github.com/cesmii/ProveIt-SMProfiles), vendors can meet the requirement by:

> **Define your own Profile for the data you re-publish, and share that Profile independent of the movement of that data (outside the Broker).**

This repository satisfies that requirement:

1. **Profiles are defined** -- Three data types with full JSON Schema and JSON-LD definitions
2. **Profiles are shared independently** -- Hosted on GitHub, separate from the MQTT broker
3. **Payloads reference their profile** -- Every payload includes a `$namespace` field pointing to the governing schema URI
4. **Consumers can validate** -- The JSON Schemas enable programmatic validation of incoming payloads

---

## License

[MIT](LICENSE)
