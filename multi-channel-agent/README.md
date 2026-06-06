# Multi-Channel Agent Sample

This sample deploys one MeshAgent `process` agent that can be reached through multiple channels:

- `chat`
- `mail:{{email}}`
- `queue:{{agent_name}}`
- `toolkit:{{agent_name}}`

The goal is to show one agent runtime handling multiple ingress paths while keeping the same identity, rules, tools, and thread model.

## What the sample enables

The container starts `meshagent process join` with:

- `--model=gpt-5.5` so the sample uses the current default model explicitly
- `--channel=chat` so the agent appears in normal room chat
- `--channel=mail:{{email}}` so the same agent can receive and send email through a mailbox
- `--channel=queue:{{agent_name}}` so the agent can receive queued work
- `--channel=toolkit:{{agent_name}}` so the agent is callable by other agents or applications as a toolkit

## Tools enabled by default

This sample enables several built-in capabilities:

- `--require-shell`
- `--require-web-search`
- `--require-storage`
- `--use-memory=agents/{{agent_name}}/memories`
- `--skill-dir=/data/skills`

Those flags give the agent:

- shell access for room-local execution
- web search for current external information
- storage tools for room-scoped files
- memory tools backed by the agent memory namespace
- skills discovered from `/data/skills`

## How storage and shell work

The service mounts room storage at `/data`:

- rules are seeded under `/data/agents/{{agent_name}}/rules.md`
- skills are discovered from `/data/skills`
- shell work can read and write the same room-backed files through `/data`

The shell is configured with:

- `--shell-image=meshagent/shell-terminal:default`
- `--shell-room-mount=/:/data`
- `--delegate-shell-token`
- `--shell-copy-env=MESHAGENT_ROOM`
- `--shell-copy-env=MESHAGENT_PROJECT_ID`

That gives shell sessions a configured execution environment plus the room context they need for many `meshagent` CLI workflows.

## Rules and identity

The startup script seeds a room-editable rules file on first boot and then loads it with:

- `--room-rules="agents/{{agent_name}}/rules.md"`

The service also injects a scoped `MESHAGENT_TOKEN` into the container environment. That token is what allows the runtime to use MeshAgent APIs for storage, messaging, memory, agent registration, and other room-native capabilities. When `--delegate-shell-token` is enabled, shell sessions also receive that token.


## Install with Powerboards

To make this sample installable from Powerboards: 

1. Click on the `meshagent.yaml file`
2. Click **Raw** on the YAML file.
3. Copy the raw file URL from the browser address bar.
4. Build an install link with that URL:

```text
https://app.powerboards.com/install?url=SERVICE_TEMPLATE_SPEC_URL
```

Use the URL-encoded raw YAML URL as `SERVICE_TEMPLATE_SPEC_URL`.

When someone opens the install link, Powerboards prompts for the template variables such as `agent_name` and `email`, then deploys the service into the selected room. Powerboards will also provision the mailbox during that install flow.


## Deploy with the CLI

Validate the template before deploying:

```sh
meshagent service validate-template --file meshagent.yaml
```

Create the mailbox first. Replace the sample values with the agent name, mailbox address, and room you want to use:

```sh
meshagent mailbox create \
  --address testagent@mail.meshagent.com \
  --room myroom \
  --queue testagent@mail.meshagent.com
```

Then deploy the `ServiceTemplate`:

```sh
meshagent service create-template \
  --file meshagent.yaml \
  --value agent_name=testagent \
  --value email=testagent@mail.meshagent.com \
  --room myroom \
  --replace
```

## Important deployment notes

- The mailbox is not provisioned by `--channel=mail:{{email}}` alone. If you are deploying from the CLI, create the mailbox first with `meshagent mailbox create`. Powerboards install links can provision it during the install flow.
- Use `--replace` when redeploying the same `agent_name`; otherwise an existing service may keep running with the previous template/token.
- `--require-storage` enables storage tools. It does not automatically add first-class database tools.
- If you want explicit database tools, add the relevant table flags such as `--require-table-read=...` and `--require-table-write=...`.
- Skills are guidance, not callable tools. They tell the agent how to use the tools you have enabled.
