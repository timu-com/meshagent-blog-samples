# Multi-Channel Heartbeat Agent Sample

This sample is a companion to the MeshAgent agent harness blog content.

It shows one process-backed agent that can be reached through:

- `chat`
- optional `mail:{{email}}`
- `queue:{{agent_name}}`
- `queue:{{agent_name}}-heartbeat`
- `toolkit:{{agent_name}}`

## What the sample demonstrates

- a multi-channel `meshagent process` agent
- a recurring heartbeat turn with typed prompt content
- managed container shell tools via `--require-advanced-shell`
- runtime config mounts so the agent can inspect `spec.json` and `members.json`
- how to treat `meshagent/cli:default` as the main agent runtime and `meshagent/shell-terminal:default` as the SDK inspection environment
- room-backed rules, memory, and storage

## Installation Options
### Install with Powerboards

1. Open the `meshagent.yaml` file.
2. Click **Raw**.
3. Copy the raw URL.
4. Build an install link:

```text
https://app.powerboards.com/install?url=SERVICE_TEMPLATE_SPEC_URL
```

Use the URL-encoded raw YAML URL as `SERVICE_TEMPLATE_SPEC_URL`. You will be prompted to select a Project and Room to deploy the agent to. Then you'll be able to select a name and email for the agent. 

### Deploy with the CLI

Validate the template first:

```sh
meshagent service validate-template --file meshagent.yaml
```

Create the mailbox before deploy if you want mail enabled:

```sh
meshagent mailbox create \
  --address my-agent@mail.meshagent.com \
  --room myroom \
  --queue my-agent@mail.meshagent.com
```

Then deploy the template:

```sh
meshagent service create-template \
  --file meshagent.yaml \
  --value agent_name=demo-agent \
  --room myroom
```

If you want email enabled, pass the mailbox too. Be sure to update the email value to the email you created:

```sh
meshagent service create-template \
  --file meshagent.yaml \
  --value agent_name=my-agent \
  --value email=my-agent@mail.meshagent.com \
  --room myroom
```
