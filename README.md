# Chat Project Router

Chat Project Router is an Agent Skill for keeping ongoing AI conversations in useful projects. Once the first few exchanges show what the user is working on, it can suggest an existing project or propose a new one. As work changes, it can also suggest a clearer organization or a short handoff between related conversations. The user chooses what to do.

The skill uses the current conversation and available project metadata. It avoids reading complete histories or project files just to choose a destination. An authorized move uses the host's supported project tools; creating a project requires a supported tool or interface. Moves can change the project instructions, files and memory available in later turns.

Suggestions follow the user's requested language or the assistant's configured language; when neither is available, they follow the conversation.

## Use

Install the skill for supported local agents, for example Codex, Claude Code and Gemini CLI, with:

```bash
npx skills add claudio-nuzzo/chat-project-router -g -a codex claude-code gemini-cli -s chat-project-router
```

Alternatively, copy `skills/chat-project-router` to the skill directory supported by the host. Ask the assistant to use `chat-project-router` to organize the current chat; in Codex use `$chat-project-router`, and in Claude Code use `/chat-project-router`.

For early suggestions without naming the skill every time, add this instruction to the host's persistent instructions, if supported and desired:

> After the first few exchanges, when an ongoing task becomes clear, consider using `chat-project-router` to suggest an existing project or a new one. As work evolves, suggest concrete improvements when useful. Do not interrupt trivial or urgent work, and respect a refusal.

Skill discovery and invocation depend on the host. Claude Code and Gemini CLI use local skills; Claude web and desktop may require a separate skill upload. Other assistants need support for the Agent Skills format or an equivalent instruction mechanism. Project listing, creation, and moving chats depend on each service's available tools and permissions. The skill cannot run before a model receives a message, monitor every conversation in the background, merge histories or guarantee automatic project creation. It may need the user to finish a step in the interface when tools, permissions or source-folder access are unavailable.

## Why

Community requests describe the same difficulty: [automatic suggestions and bulk organization](https://community.openai.com/t/ai-powered-automatic-chat-organisation-into-projects-premium-feature/1390797), [routing across projects and conversations](https://community.openai.com/t/intelligent-cross-project-conversation-routing-in-chatgpt/1407924), and [limitations moving Codex chats](https://community.openai.com/t/support-moving-codex-chats-into-projects-in-web-and-desktop-versions/1421609). These are individual reports, not a measure of demand.

The existing [codex-chat-organizer](https://github.com/lirantal/skills/tree/main/skills/codex-chat-organizer) addresses a different problem: it uses a helper to move local Codex threads by modifying local state after closing Codex. This project focuses on early suggestions and supported app capabilities. It does not include that helper.

## Review and testing

See [evaluation scenarios](tests/scenarios.md) for behavioral checks and [the project brief](PROMPT.md) for the design constraints. The skill is instructional; runtime behavior depends on the assistant and the tools provided by its host.

## License

MIT. See [LICENSE](LICENSE).
