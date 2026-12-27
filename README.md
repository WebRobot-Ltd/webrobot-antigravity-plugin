# WebRobot AI Lab for Google Antigravity (complete version)

Use the [WebRobot](https://www.webrobot.eu) data and agent platform from Antigravity: build and run data pipelines over
public web pages, files and open-data APIs; query the datasets they produce with SQL; design, run and schedule agents
that work on your data; fine-tune open-weight models and serve them; publish vertical apps. It runs on WebRobot's cloud
or on your own (BYOC).

> **This is the `full` branch: the complete version, on `https://mcp-pro.webrobot.eu/mcp`.** Pipelines can also use a real
> browser and rotating exits for the public pages that need them. It works with an API key and only for the organizations
> enabled for it. The standard version, with account sign-in and no key, is on the
> [`main` branch](https://github.com/WebRobot-Ltd/webrobot-antigravity-plugin).

The plugin is a set of skills plus the hosted WebRobot MCP server. It has no code of its own and starts nothing on your
computer.

## Before you start

You need a WebRobot account in an organization enabled for the complete version, and an API key (`key_id:secret`) from
[Developer → API](https://www.webrobot.eu/dashboard/api). What the key can do is limited to its organization and role.

## Install

```bash
agy plugin install https://github.com/WebRobot-Ltd/webrobot-antigravity-plugin/tree/full
```

This command needs [Git](https://git-scm.com/downloads). Without Git, on Windows (PowerShell):

```powershell
cd $env:TEMP
curl.exe -L -o webrobot-full.zip https://github.com/WebRobot-Ltd/webrobot-antigravity-plugin/archive/refs/heads/full.zip
Expand-Archive webrobot-full.zip -DestinationPath . -Force
agy plugin install .\webrobot-antigravity-plugin-full
```

Antigravity installs the plugin turned off, because it needs the key: open `/plugin`, turn on **webrobot** and enter the
**WebRobot API key**. This version replaces the standard one, if you had it installed.

To check the connection, ask: *Who am I on WebRobot?*

## Example workflows

- **Collect data:** *Build a pipeline that collects the books and prices from books.toscrape.com into a dataset.* The
  plugin chooses the stages, tests the pipeline on a small sample, saves it and runs it after your confirmation.
- **Ask your data:** *Upload this CSV to WebRobot and tell me the average price by country.*
- **Put an agent to work:** *Create an agent that reads my latest dataset every Monday and writes a summary.*
- **Find a problem:** *Show my latest job runs and explain why the failed ones failed.*

## Skills

| Skill | Use it for |
|---|---|
| `webrobot-setup` | Connecting, checking the account, finding the right tool for a task |
| `webrobot-overview` | What the platform does and how its parts fit together |
| `webrobot-pipeline` | Writing, validating and running pipelines |
| `webrobot-datasets` | Uploading and querying datasets with SQL |
| `webrobot-agents` | Agent profiles, runs, schedules and triggers |
| `webrobot-fine-tuning` | Fine-tuning open-weight models on a dataset and serving them |
| `webrobot-app-builder` | Vertical apps, from a description to a live app |
| `webrobot-app-hosting` | Hosting your own containers on a cluster in your cloud account (preview) |
| `webrobot-python-extension` | Inline Python transforms inside a pipeline |

## Safety

- Pipelines collect public pages only: no logins, no paywalls. Pages that need JavaScript or a regional exit are read with
  a real browser; captchas are handed to a person.
- WebRobot agents may connect only to WebRobot's own MCP servers.
- The skills ask for your confirmation before actions that spend money: job and agent runs, fine-tuning, model serving
  and publishing.

## Data

Requests go to WebRobot with your API key, and your data stays in your WebRobot organization.
What the tools answer is read by the model you use in Antigravity. [Privacy policy](https://www.webrobot.eu/trust/privacy).

## License

MIT. Support: support@webrobot.eu
