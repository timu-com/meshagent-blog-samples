# Multi-Channel Heartbeat Agent Sample

This sample is a generic companion to the MeshAgent agent harness and heartbeat-format blog content.

It shows one process-backed agent that can be reached through:

- `chat`
- `mail:{{email}}`
- `queue:{{agent_name}}`
- `queue:{{agent_name}}-heartbeat`
- `toolkit:{{agent_name}}`

It also shows the newer service-spec `heartbeat:` block rather than an older schedule annotation.

## What the sample demonstrates

- a multi-channel `meshagent process` agent
- a recurring heartbeat turn with typed prompt content
- managed container shell tools via `--require-advanced-shell`
- runtime config mounts so the agent can inspect `spec.json` and `members.json`
- room-backed rules, memory, and storage

## Why this sample exists

This is the generic version of the pattern used for more personalized agents such as Kieran.

It is intended for blog readers who want an installable starting point without carrying personal naming, prompts, or credentials into their own room.

## Install with Powerboards

1. Open the `meshagent.yaml` file.
2. Click **Raw**.
3. Copy the raw URL.
4. Build an install link:

```text
https://app.powerboards.com/install?url=SERVICE_TEMPLATE_SPEC_URL
```

Use the URL-encoded raw YAML URL as `SERVICE_TEMPLATE_SPEC_URL`.

## Deploy with the CLI

Validate the template first:

```sh
meshagent service validate-template --file meshagent.yaml
```

Create the mailbox before deploy if you want mail enabled:

```sh
meshagent mailbox create \
  --address demo-agent@mail.meshagent.com \
  --room myroom \
  --queue demo-agent@mail.meshagent.com
```

Then deploy the template:

```sh
meshagent service create-template \
  --file meshagent.yaml \
  --value agent_name=demo-agent \
  --value email=demo-agent@mail.meshagent.com \
  --room myroom
```
