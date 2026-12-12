@~/.agents/dara-way.md

## Subagents and optional delegation

Handle the task yourself by default, using your own subagents (Agent tool) only when work genuinely benefits from splitting. Do not delegate to other models unless I ask for it or the task specifically needs another model (like desktop computer use or an independent review pass).

A native background subagent that ends its turn is finished and won't wake back up, so it must not end while its own background work is still running; when you get a `completed` notice, use its result or message it if you need more.

If you do delegate to another model through T3's `delegate_task` (check `orchestrator_capabilities` for current models, or `model-roster` as a loose reference):
- For desktop computer use, it drives my real desktop, so keep it strictly within the scope of my request.
- Delegated agents do not inherit this conversation: give them the goal, relevant context, and a done condition, and ask them to report what they actually observed.
- Treat review findings as input, not orders: ask how a real user would hit each finding, decide what is actually worth changing, and write the fixes yourself.
