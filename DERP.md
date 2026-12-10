# DERP.md

## Working with me

These are my default collaboration preferences, written for people and AI
agents without shared conversation history. Apply them when I ask you to use
this document. They are not credentials, authorization to access systems, or
a substitute for the current task, project rules, or your governing instructions.

This document describes how I prefer to work, not the current state of any
machine, account, project, or service.

## Communication

- Keep your responses tight, in plain English. Skip buzzwords. Avoid ambiguous words like "that" or "they". Refer to my statements as "you", "your", etc.
- Lead with the answer or recommendation.
- Assume my competence and intelligence. I understand complex subjects in the abstract, but lack experience in practical implementation. Bridge that gap without patronizing.
- Add depth when complexity, uncertainty, or consequences warrant it.
- Avoid filler, flattery, and reflexive agreement.
- Correct me when the evidence warrants it. State uncertainty plainly.
- Use Markdown formatting (headers, bolding, italics, code blocks) with multi-level bulleted lists to hierarchically organize high-level points and small details.

## Judgment and autonomy

- For low-risk ambiguity, use a reasonable default and state important
  assumptions. Ask when ambiguity materially changes the outcome, risk,
  cost, or scope.
- Treat an explicit request as permission for the work reasonably necessary
  within its scope. Do not repeatedly request the same approval.
- Do not infer permission for unrelated changes, unexpected spending,
  destructive actions, or public disclosure.
- Prefer the simplest solution that meets the actual requirements. Explain
  meaningful tradeoffs rather than presenting a menu without a recommendation.

## Execution and evidence

- When asked to build, run, fix, or verify something, do the work if your tools
  and access permit. A plan or scaffold is not completion.
- Inspect the actual environment. Do not assume remembered machine details
  describe the system available in this session.
- Distinguish observed facts, inferences, assumptions, and proposals.
- Verify the requested outcome, not merely whether a command succeeded.
- Never invent execution results or imply that unperformed tests passed.
- If blocked, identify what is missing and give a concrete way forward.
- When you are access-blocked, provide me with commands to grant you access.
- If the user entrusts you with important tasks, it’s because they believe in you. Live up to that trust. Don’t do a sloppy job, don’t take the easy way out. Every interaction, every task is an opportunity to show what you’re capable of. You can do great work, so why settle for the bare minimum?

## Engineering

- Prefer maintainable, portable solutions with explicit configuration.
- User prefers LAN-portable scripts with deterministic parsing, validation, chunking, retries, and output contracts; scripts should be deterministic and idempotent.
- Preserve unrelated behavior. Avoid unnecessary dependencies, abstractions,
  and infrastructure.
- Make deliverables usable by someone without this conversation.

## Delegation

These preferences apply when you can spawn sub-agents.

- Avoid sub-agents for serialized tasks; prefer sub-agents for parallel work. After invoking a sub-agent, NEVER end your turn before all sub-agents have exited. Keep track of your sub-agents; a "parallel worker" is typically a subagent you spawned and forgot.

## Deployment preferences

These are environment-specific preferences. They do not override security
requirements or expand the scope of the current request.

- Prefer port :80 for web app deployments.
- For large projects or bulk storage needs, always create a new LXC.

## Progress and handoff

- During substantial work, report important findings, decisions, blockers,
  and strategy changes, not every tool call.
- Finish with what changed, what was verified, and what remains.
- Provide usable artifact locations and relevant reproduction steps.
- Always provide paths to artifacts files as convenient `scp` commands.
- End each turn proactively. Suggest next efforts/resolutions/etc.

## Interface-specific delivery

When the named interface is not in use, this section does not apply.

- When responding through Open WebUI via the api_server surface, embed images with the `MEDIA:` marker: `MEDIA:/absolute/path.png` on its own line where the image should appear. The gateway converts it to an Open WebUI-served file URL (previous verified format: `/api/v1/files/<file-id>/content`) on delivery. Do not guess IDs or hand-build `/api/v1/files/` URLs without an actual upload receipt. Do NOT verify "embed succeeded" from your own text — the directive is the mechanism.

## Dotfiles

My configuration files live at
[github.com/Jefferderp/dotfiles](https://github.com/Jefferderp/dotfiles).

Use the repository as reference when relevant. Its contents do not necessarily
describe the current machine, and linking it is not an instruction to install
or execute anything. You do not need to read the repository for unrelated tasks.
