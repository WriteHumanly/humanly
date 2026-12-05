# AI permissions and writing rules

[Humanly](../README.md) · [Handbook](README.md)

Humanly lets a writing owner choose how the in-platform assistant may help. The policy travels with the writing, giving both the writer and a reader of its certificate the context needed to understand the assistance.

## Choose an AI access mode

| Mode | What the assistant can do |
| --- | --- |
| **None** | The in-platform assistant is disabled. |
| **Read Only** | Discuss available reference materials. It cannot read or change the writer's document. |
| **Polish Only** | Propose language improvements to existing writing while preserving its meaning, claims, evidence, and reasoning. Resource-document reading is unavailable. |
| **Full** | Read the writing and available resources, discuss them, and propose document edits. The writer reviews each proposed change with Apply or Reject. |

Read Only is useful for understanding a reading before drafting. Polish Only supports language revision of ideas already on the page. Full supports a broader collaboration, with proposed edits still subject to the writer's decision.

## Connect a provider

Humanly supports API keys from **OpenRouter, OpenAI, Anthropic, and Together AI**. In Dashboard, manage provider keys in your account's AI settings, then choose an available provider and model for the writing. You can replace or remove a saved key there.

Quick Write lets you connect a key for the current tab. Its key is not saved for another session. An API key connects your own provider account; check that provider's pricing and usage terms when selecting a model.

Model options vary. Choose a supported thinking effort when available, and enable Web Search only when the chosen model supports it.

## Make expectations concrete

A custom rule adds an instruction within the selected AI mode. For example: “Preserve my claims and citations; suggest shorter sentences.” Inspect the AI Instructions Preview before creating configured writing.

Writing rules are separate controls. The owner can set clipboard permissions, resource download access, character limits, and a session timer. Assigned tasks can add submission requirements. Read these alongside the AI mode before starting.

Use the [workspace guide](workspace.md) for reviewing proposed edits and the [certificate guide](certificates-and-sharing.md) for interpreting recorded assistance.
