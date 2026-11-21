← [Identity Resolution And Impersonation Detection](Help-Identity-Resolution-And-Impersonation-Detection) · [Help Manual](Help-Manual) · [Kill Chain And Deep Intel](Help-Kill-Chain-And-Deep-Intel) →

## Overview

Orion in-app chat, Profile AI, Nexus chat, report chat widgets, chat prompts, quick prompts, streamed responses, saved chat history, stream recovery, retry after interrupted streams, new conversations, cancel request controls, copy actions, edit-and-resend user messages, markdown responses, token limits, shared chat links, public read-only chat transcripts, AI visibility, and system-setting controlled chat access.

**Search terms:** AI workspace, Nexus chat, report chat, ask AI, chatbot, cancel chat, share response, shared chat, chat history, retry AI response.

## Navigation

`/dashboard/ai` (Profile > AI), `/chat-share/:shareId`, report chat panel, chat widget.

## Quick answer

Open Profile > AI or the visible report chat widget, type the question, send it, and wait for the streamed response. Use Share to create a tokenized read-only transcript when sharing is enabled.

## Steps

  1. Open Profile > AI or a report chat widget.
  2. Start a new chat if needed, or let saved history load.
  3. Type a prompt or choose a quick prompt.
  4. Send with Enter or the send button; use Shift+Enter for a new line.
  5. Wait for streaming response and status text.
  6. Cancel if needed.
  7. Copy responses, edit a user message, or retry from a recoverable error state.
  8. Select Share to create a tokenized read-only shared chat link.

## Troubleshooting

If AI is missing, check system setting, license, and deployment configuration. If a page reload leaves a user message without a Nexus answer, the workspace attempts recovery; retry only when the UI exposes retry context. Shared chat links show only the included transcript and do not grant dashboard access.

Full instructions are in [AI Workspace](DeepIntel#ai-workspace).

---

← [Identity Resolution And Impersonation Detection](Help-Identity-Resolution-And-Impersonation-Detection) · [Help Manual](Help-Manual) · [Kill Chain And Deep Intel](Help-Kill-Chain-And-Deep-Intel) →
