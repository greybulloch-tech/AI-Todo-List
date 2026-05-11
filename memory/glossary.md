# Glossary

Personal language: AI concepts, Bitcoin terms, libraries, project codenames.

## AI / Agent Terms
| Term | Meaning | Notes |
|------|---------|-------|
| Agent | An LLM that takes actions in a loop | Reads, decides, acts, observes, repeats |
| Tool use | Letting the LLM call functions | The mechanism that turns a chatbot into an agent |
| System prompt | Instructions that frame an LLM's behavior | The "character" of the agent |
| Few-shot | Showing examples in the prompt | Cheap way to steer behavior without fine-tuning |
| Chain of thought | Asking the model to reason step-by-step | Often improves accuracy on complex tasks |
| Context window | How much text fits in one call | Claude has a long one — useful for agents |
| Token | The unit LLMs see (roughly ~4 chars) | What pricing is based on |

## Prompt Engineering Terms
| Term | Meaning |
|------|---------|
| Prompt template | Reusable prompt with variables |
| Role prompting | "You are a senior X" framing |
| Constrained output | Forcing JSON / specific format |
| Self-critique | Asking the model to review its own output |

## Bitcoin / Crypto Terms
| Term | Meaning | Notes |
|------|---------|-------|
| LN | Lightning Network | Bitcoin layer-2 for fast cheap payments |
| Channel | Two-party Lightning payment route | The basic LN building block |
| HTLC | Hashed Time-Locked Contract | How LN payments stay trustless |
| Invoice | LN payment request | A `lnbc...` string |
| Node | A computer running Bitcoin / Lightning software | A full node validates the chain |
| Sats | Satoshis (1/100,000,000 BTC) | Standard unit on Lightning |

## Stack / Tools
| Name | What | Used in |
|------|------|---------|
| TypeScript | Typed JavaScript | agent-todo (core logic) |
| HTML / CSS | Dashboard UI | agent-todo |
| Anthropic API | Claude access | likely choice for agent-todo |

## Project Codenames
| Codename | Project |
|----------|---------|
| **agent-todo** | The AI command center Grey is planning |
